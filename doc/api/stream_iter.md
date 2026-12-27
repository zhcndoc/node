# 可迭代流

<!--introduced_in=v24.20.0-->

> 稳定性：1 - 实验性 – 使用 [`--experimental-stream-iter`][] CLI 标志启用此 API。

<!-- source_link=lib/stream/iter.js -->

`node:stream/iter` 模块提供了一个基于可迭代对象（iterables）构建的流式 API，
而不是基于事件驱动的 `Readable`/`Writable`/`Transform` 类层次结构，
或 Web Streams 的 `ReadableStream`/`WritableStream`/`TransformStream` 接口。

流以 {AsyncIterable}（异步）或 {Iterable}（同步）的形式表示。没有可供扩展的基类——任何
实现了可迭代协议的对象都可以参与其中。转换器是普通函数，或带有 `transform` 方法的对象。

数据以**批次**（每次迭代一个 {Uint8Array\[]}）的形式流动，以分摊异步操作的开销。

此模块实现了 WinterTC 的[可迭代流 API][Iterable Streams API]草案。传统流互操作函数（[`fromReadable()`][]、[`fromWritable()`][]、[`toReadable()`][]、[`toReadableSync()`][] 和 [`toWritable()`][]）、[`Broadcast.from()`][]、[`Share.from()`][]、[`SyncShare.fromSync()`][] 以及 `Stream` 导出的协议符号属于 Node.js 扩展，未纳入该草案。

```mjs
import { from, pull, text } from 'node:stream/iter';
import { compressGzip, decompressGzip } from 'node:zlib/iter';

// 压缩和解压缩字符串
const compressed = pull(from('Hello, world!'), compressGzip());
const result = await text(pull(compressed, decompressGzip()));
console.log(result); // 'Hello, world!'
```

```cjs
const { from, pull, text } = require('node:stream/iter');
const { compressGzip, decompressGzip } = require('node:zlib/iter');

async function run() {
  // 压缩和解压缩字符串
  const compressed = pull(from('Hello, world!'), compressGzip());
  const result = await text(pull(compressed, decompressGzip()));
  console.log(result); // 'Hello, world!'
}

run().catch(console.error);
```

```mjs
import { open } from 'node:fs/promises';
import { text, pipeTo } from 'node:stream/iter';
import { compressGzip, decompressGzip } from 'node:zlib/iter';

// 读取文件，压缩，写入另一个文件
const src = await open('input.txt', 'r');
const dst = await open('output.gz', 'w');
await pipeTo(src.pull(), compressGzip(), dst.writer({ autoClose: true }));
await src.close();

// 读回
const gz = await open('output.gz', 'r');
console.log(await text(gz.pull(decompressGzip(), { autoClose: true })));
```

```cjs
const { open } = require('node:fs/promises');
const { text, pipeTo } = require('node:stream/iter');
const { compressGzip, decompressGzip } = require('node:zlib/iter');

async function run() {
  // 读取文件，压缩，写入另一个文件
  const src = await open('input.txt', 'r');
  const dst = await open('output.gz', 'w');
  await pipeTo(src.pull(), compressGzip(), dst.writer({ autoClose: true }));
  await src.close();

  // 读回
  const gz = await open('output.gz', 'r');
  console.log(await text(gz.pull(decompressGzip(), { autoClose: true })));
}

run().catch(console.error);
```

## 概念

<a id="byte-streams"></a>

### 字节流

此 API 中的所有数据都表示为 {Uint8Array} 字节。传递给 `from()`、`push()` 或
`pipeTo()` 时，字符串会自动进行 UTF-8 编码。这消除了编码方面的歧义，并支持在流与
原生代码之间进行零拷贝传输。

与处理字符串的 [`Buffer.from()`][] 一样，短字符串被编码到共享池中。所得 {Uint8Array} 是较大 {ArrayBuffer} 的视图，无法转移。

{ArrayBuffer} 和 {ArrayBufferView} 的值无需复制。生成的 {Uint8Array} 是同一块内存的视图，之后改动内存也会改动流中的数据。可能由其他线程或缓冲区所有者修改或调整大小的内存会在接收时复制，包括 {SharedArrayBuffer}、可调整大小的 {ArrayBuffer} 和它们的各种视图（包括长度跟踪视图）。所得新 {ArrayBuffer} 长度固定，保存该值在接收时覆盖的字节。接收发生在将字节传给 `from()` 或 `fromSync()`、规范化来源或变换产出的值，以及调用写入器时。尝试从已分离的 {ArrayBuffer} 接收字节会抛出 {TypeError}。

### 批处理

每次迭代都会产生一个**批次**——由 {Uint8Array} 块组成的 {Array}
（{Uint8Array\[]}）。批处理将 `await` 和 {Promise} 创建的开销分摊到多个块上。
一次处理一个块的消费者只需迭代内部数组：

```mjs
for await (const batch of source) {
  for (const chunk of batch) {
    handle(chunk);
  }
}
```

```cjs
async function run() {
  for await (const batch of source) {
    for (const chunk of batch) {
      handle(chunk);
    }
  }
}
```

此模块的某些迭代器返回的迭代结果（`{ done, value }` 对象）不继承自 `Object.prototype`。与 `for await...of` 一样，代码只应依赖其 `done` 和 `value` 属性。

### 转换器

转换器有两种形式：

* **无状态**。函数 `(chunks, options) => result` 每批调用一次，接收 `Uint8Array[]`（刷新时为 `null`）和 `options` 对象。返回 `null` 表示无输出，也可返回 [`from()`][] 接受的值，例如 `Uint8Array[]` 批次、{Uint8Array} 或字符串。在异步管道中，还可返回兑现为这些值的 {Promise}。

* **有状态**。对象 `{ transform(source, options) }` 中的 `transform` 是同步或异步生成器，接收整个上游可迭代对象和 `options`，并产出结果。适用于压缩、加密和需要跨批次缓冲的变换。每个产出的值按无状态变换的返回值来处理，跳过 `null`。

异步管道根据 [`from()`][] 规则把变换输出规范化为批次，同步管道则使用 [`fromSync()`][] 规则（[`pullSync()`][] 和 [`pipeToSync()`][]）。数组和可迭代对象会展平，字符串按 UTF-8 编码，共享内存和可调整大小的内存会复制，参见[字节流][Byte streams]。实现 `Symbol.for('Stream.toAsyncStreamable')` 或 `Symbol.for('Stream.toStreamable')` 的对象按对应协议转换，最多进行连续 100 次转换。异步管道会等待嵌套的 Promise，例如 `[Promise.resolve('a')]`，并读取嵌套的异步可迭代对象。同步管道会以 {TypeError} 拒绝 Promise、异步可迭代对象和仅实现 `toAsyncStreamable` 的对象。若输出不包含数据块，则不会生成批次。数据块如何划分批次由实现决定。

两种形式都接收一个带有以下属性的 `options` 参数：

* `options.signal` {AbortSignal} 当管道被取消、遇到错误或消费者停止读取时触发的 AbortSignal。转换器可以检查 `signal.aborted` 或监听 `'abort'` 事件以执行早期清理。

无状态变换作为普通函数调用，`this` 为 undefined。有状态变换的 `transform` 作为对象方法调用。

流水线中的每个转换都会收到自己的 `options` 对象，无状态转换的每次调用都收到同一个对象，因此转换可以修改自己的 `options` 而不影响其他转换。该对象不继承自 `Object.prototype`。信号在首次读取 `options.signal` 时创建，因此，如果转换从未读取它，流水线也不会创建信号。在信号创建之前，`signal` 是访问器属性。流水线的所有转换共享同一个信号。传给 [`pullSync()`][] 的转换不会收到 `options`。

来源结束后，会发送刷新信号 `null`，让变换有机会输出尾部数据（例如压缩尾部）。若无理由取消 [`broadcast()`][] 或 [`share()`][] 的消费者，不会向其变换发送刷新信号，消费者的行为就像其迭代器的 `return()` 被调用。

```js
// 无状态：大写转换
const upper = (chunks) => {
  if (chunks === null) return null; // 刷新
  return chunks.map((c) => new TextEncoder().encode(
    new TextDecoder().decode(c).toUpperCase(),
  ));
};

// 有状态：行分割器
const lines = {
  transform: async function*(source) {
    let partial = '';
    for await (const chunks of source) {
      if (chunks === null) {
        if (partial) yield [new TextEncoder().encode(partial)];
        continue;
      }
      for (const chunk of chunks) {
        const str = partial + new TextDecoder().decode(chunk);
        const parts = str.split('\n');
        partial = parts.pop();
        for (const line of parts) {
          yield [new TextEncoder().encode(`${line}\n`)];
        }
      }
    }
  },
};
```

### 拉取 vs 推送

API 支持两种模型：

* **拉取** -- 数据按需流动。`pull()` 和 `pullSync()` 创建惰性管道，仅当消费者迭代时才从源读取。

* **推送** -- 数据被显式写入。`push()` 创建一个具有背压的写入器/可读取对象对。写入器将数据推入；可读取对象作为异步可迭代对象被消费。

### 背压

拉取流具有自然的背压——消费者驱动处理速度，因此源读取数据的速度不会超过消费者的处理能力。推送流需要显式背压，因为生产者和消费者彼此独立运行。`push()`、`broadcast()` 和 `share()` 上的 `budget` 与 `backpressure` 选项控制其工作方式。

#### 双缓冲模型

推送流使用由两部分组成的缓冲系统。可以将其想象成一个通过软管（待处理写入）注水的桶（缓冲区），并配有一个在桶装满时关闭的浮阀：

```text
                          budget (e.g., 16384)
                                 |
    Producer                     v
       |                    +---------+
       v                    |         |
  [ write() ] ----+    +--->| buffer  |---> Consumer pulls
  [ write() ]     |    |    | (bucket)|     for await (...)
  [ write() ]     v    |    +---------+
              +--------+         ^
              | pending|         |
              | writes |    float valve
              | (hose) |    (backpressure)
              +--------+
                   ^
                   |
          'strict' mode limits this too!
```

* **缓冲区（桶）** -- 为消费者准备的数据，容量上限为
  `budget` 字节。当消费者拉取数据时，所有已缓冲数据会一次性排入单个批次。

* **待处理写入（软管）** -- 等待缓冲区空间的写入。消费者排空缓冲区后，待处理写入会被提升到现在为空的缓冲区中，其 Promise 随后完成。

每种策略如何使用这些缓冲区：

| 策略            | 缓冲区限制 | 待处理写入限制 |
| --------------- | ---------- | -------------- |
| `'strict'`      | `budget`   | 1              |
| `'unbounded'`   | `budget`   | 无限制         |
| `'drop-oldest'` | `budget`   | 不适用（从不等待） |
| `'drop-newest'` | `budget`   | 不适用（从不等待） |

#### 严格模式（默认）

严格模式会捕获生产者调用 `write()` 但不等待的“即发即弃”模式，这种模式会导致内存无限增长。它将缓冲区限制为 `budget` 字节，并将待处理写入队列限制为单个条目。

如果你正确地等待每个写入，你一次只能有一个待处理写入（你自己的），所以你永远不会达到待处理写入限制。未等待的写入会在待处理队列中积累，一旦溢出就会抛出错误：

```mjs
import { push, text } from 'node:stream/iter';

const { writer, readable } = push({ budget: 16384 });

// 消费者必须并发运行 -- 如果没有它，第一个填满缓冲区的写入将永远阻塞生产者。
const consuming = text(readable);

// 良好：等待写入。当缓冲区满时，生产者等待消费者腾出空间。
for (const item of dataset) {
  await writer.write(item);
}
await writer.end();
console.log(await consuming);
```

```cjs
const { push, text } = require('node:stream/iter');

async function run() {
  const { writer, readable } = push({ budget: 16384 });

  // 消费者必须并发运行 -- 如果没有它，第一个填满缓冲区的写入将永远阻塞生产者。
  const consuming = text(readable);

  // 良好：等待写入。当缓冲区满时，生产者等待消费者腾出空间。
  for (const item of dataset) {
    await writer.write(item);
  }
  await writer.end();
  console.log(await consuming);
}

run().catch(console.error);
```

忘记 `await` 最终会抛出错误：

```js
// 不良：即发即弃。一旦两个缓冲区都填满，严格模式将抛出错误。
for (const item of dataset) {
  writer.write(item); // 未等待 -- 无限排队
}
// --> 抛出 "Backpressure violation: too many pending writes"
```

#### 无界模式

无界模式将缓冲字节数限制在 `budget`，但不限制待处理写入队列。等待的写入会阻塞，直到消费者腾出空间，与严格模式相同。区别在于，未等待的写入会静默地无限排队，而不是抛出错误——如果生产者忘记 `await`，可能导致内存泄漏。

这是现有 Node.js 经典流和 Web Streams 默认使用的模式。当你控制生产者并知道它会正确等待时，或者从这些 API 迁移代码时，可以使用它。

```mjs
import { push, text } from 'node:stream/iter';

const { writer, readable } = push({
  budget: 16384,
  backpressure: 'unbounded',
});

const consuming = text(readable);

// 安全 -- 等待写入会阻塞，直到消费者读取。
for (const item of dataset) {
  await writer.write(item);
}
await writer.end();
console.log(await consuming);
```

```cjs
const { push, text } = require('node:stream/iter');

async function run() {
  const { writer, readable } = push({
    budget: 16384,
    backpressure: 'unbounded',
  });

  const consuming = text(readable);

  // 安全 -- 等待写入会阻塞，直到消费者读取。
  for (const item of dataset) {
    await writer.write(item);
  }
  await writer.end();
  console.log(await consuming);
}

run().catch(console.error);
```

#### 丢弃最旧

写入从不等待。当槽位缓冲区满时，最旧的缓冲块会被驱逐，为传入的写入腾出空间。消费者始终看到最新数据。适用于实时馈送、遥测或任何陈旧数据不如当前数据有价值的场景。

```mjs
import { push } from 'node:stream/iter';

// 仅保留最近约 16 KB 的读数
const { writer, readable } = push({
  budget: 16384,
  backpressure: 'drop-oldest',
});
```

```cjs
const { push } = require('node:stream/iter');

// 仅保留最近约 16 KB 的读数
const { writer, readable } = push({
  budget: 16384,
  backpressure: 'drop-oldest',
});
```

#### 丢弃最新

写入从不等待。当槽位缓冲区已满时，传入的写入会被静默丢弃。消费者处理已缓冲的内容，而不会被新数据淹没。适用于速率限制或在压力下卸载负载。

```mjs
import { push } from 'node:stream/iter';

// 接受最多 16 KB 的缓冲数据；丢弃超出部分
const { writer, readable } = push({
  budget: 16384,
  backpressure: 'drop-newest',
});
```

```cjs
const { push } = require('node:stream/iter');

// 接受最多 16 KB 的缓冲数据；丢弃超出部分
const { writer, readable } = push({
  budget: 16384,
  backpressure: 'drop-newest',
});
```

### Writer 接口

writer 是任何符合 Writer 接口的对象。只需要 `write()`；所有其他方法都是可选的。

写入器参数采用 Web IDL 转换语义。数据块为字符串时进行 UTF-8 编码，为 {ArrayBuffer}、{SharedArrayBuffer} 或 {ArrayBufferView}（如 {Buffer}、{DataView} 或类型化数组）时直接写入其字节，参见[字节流][Byte streams]。其他值先转为 `USVString`，再以 UTF-8 编码。`writev()` 和 `writevSync()` 可接收元素能转换成数据块的任意可迭代对象。写入器选项字典把 `null` 当作空字典，并忽略未知成员。

参数在写入开始前转换。如果转换运行了向同一写入器写入的用户代码，例如 `toString()` 方法或 `writev()` 参数的迭代器，这些写入会排在参数正被转换的写入之前，并计入同一背压限制。

调用 `end()` 或 `endSync()` 后，直到所有缓冲数据被消费，写入器都处于_关闭中_。关闭期间，`canWrite` 为 `null`，`write()` 和 `writev()` 以 `TypeError` 拒绝，`writeSync()` 和 `writevSync()` 返回 `false`，`endSync()` 返回 `-1`，再次调用 `end()` 会返回首次调用时的同一 Promise。

每个异步方法都有一个同步的 `*Sync` 对应方法，专为尝试后回退模式而设计：先尝试快速同步路径，仅当同步调用表明无法完成时，才回退到异步版本：

```mjs
if (!writer.writeSync(chunk)) await writer.write(chunk);
if (!writer.writevSync(chunks)) await writer.writev(chunks);
if (writer.endSync() < 0) await writer.end();
writer.fail(err);  // 始终同步，不需要回退
```

#### `writer.canWrite`

* {boolean|null}

如果槽位缓冲区有实际容量（已缓冲数据低于配置的字节预算），则返回 `true`；如果预算已耗尽，则返回 `false`；如果 writer 已关闭或消费者已断开连接，则返回 `null`。

此属性独立于背压策略报告实际容量。使用
`'drop-oldest'` 或 `'drop-newest'` 时，即使此值为 `false`，写入仍会完成，分别通过驱逐已缓冲数据或丢弃传入数据实现。

这只是提示，并非保证：检查与写入之间状态可能发生变化。应使用 [`ondrain()`][] 等待容量，而不是轮询。

<a id="writerendoptions"></a>

#### 写入全部数据

* `options` {Object}
  * `signal` {AbortSignal} 仅取消此操作。该信号只会取消挂起的 `end()` 调用；不会使 writer 自身失败。
* 返回：{Promise} 完成时返回已写入的总字节数。

表示不会再写入新数据。已经等待缓冲空间的写入仍排在流结束之前，之后的写入会失败。若仍有数据未读取，只有消费者读取最后一批并读到 `done: true`，或在读完最后一批后停止读取（例如退出 `for await` 循环），返回的 Promise 才会兑现。消费者在读完数据前停止时，该 Promise 会拒绝。如果没有缓冲中或待处理数据，写入器会立即关闭。

#### 获取已写入字节数

* 返回：{number} 已写入的总字节数；如果无法同步完成，则为 `-1`。

`writer.end()` 的同步版本。返回值为 `-1` 仅表示操作无法同步完成；不能据此判断关闭是否已开始，或无法完成的原因。使用尝试后回退模式等待完成：

```cjs
const result = writer.endSync();
if (result < 0) {
  writer.end();
}
```

#### `writer.fail([reason])`

* `reason` {any}

将写入器置于终止错误状态。已关闭或已失败时无任何效果。与 `write()` 和 `end()` 不同，`fail()` 只切换状态，不执行异步工作，因此始终同步。错误原因会原样保存并传播。由 [`push()`][]、[`broadcast()`][]、[`duplex()`][]、[`fromWritable()`][]、[`filehandle.writer()`][] 创建的写入器及 QUIC 的 [`stream.writer`][] 在省略 `reason` 或传入 `undefined` 时，将 `AbortError` {DOMException} 用作原因。后续写入、`end()`、消费者和 `writer.signal` 都会收到这一错误。`null` 等其他假值按原样保留。

#### `writer.signal`

<!-- YAML
added: REPLACEME
-->

* {AbortSignal}

在写入器以 `end()` 或 `endSync()` 之外的原因停止接收数据时，中止的 {AbortSignal}。即使生产者当前没有写入，它也可据此停止。该属性是可选的，此模块之外创建的写入器可能没有此属性。

由 [`push()`][]、[`broadcast()`][] 和 [`duplex()`][] 创建的写入器均有此属性。其信号会在以下情况下中止：

* 消费者停止读取时，例如退出 `for await` 循环，或调用迭代器的 `return()` 或 `throw()`。原因与后续写入拒绝时相同。如果消费者通过 `return()` 或 `throw()` 停止，原因是带 `ERR_INVALID_STATE` 的 `TypeError`；如果某个变换抛出，则使用它抛出的错误。
* 调用 `writer.fail()` 时，包括 `push()`、`broadcast()` 或 `duplex()` 的 `signal` 选项中止导致调用的情形。原因来自 `fail()`。如果 `fail()` 没有传参，则用来使写入器失败的 `AbortError` {DOMException} 就是该原因。
* 处于打开或正在关闭状态的 `broadcast()` 写入器调用 [`broadcast.cancel()`][] 时。原因是取消理由，未指定理由时为带 `ERR_INVALID_STATE` 的 `TypeError`，与等待中的写入收到的拒绝原因相同。

先更新写入器状态、等待中的写入、`end()` Promise 和等待排空的调用，再中止信号。中止监听器因此会看到已停止的写入器。正常关闭的写入器从不会中止其信号。

每次访问都返回同一个 {AbortSignal}。首次访问才会创建信号，因此从未读取 `signal` 的写入器不会创建信号。在首次读取 `signal` 时若写入器已经停止，会直接创建已中止的信号，并使用相同的中止原因。

```mjs
import { push } from 'node:stream/iter';

const { writer, readable } = push();

// Stop producing when the writer stops, e.g. because the consumer did.
const timer = setInterval(() => writer.writeSync('tick'), 100);
writer.signal.addEventListener('abort', () => clearInterval(timer));

for await (const batch of readable) {
  break; // Aborts writer.signal, which clears the interval.
}
```

```cjs
const { push } = require('node:stream/iter');

async function run() {
  const { writer, readable } = push();

  // Stop producing when the writer stops, e.g. because the consumer did.
  const timer = setInterval(() => writer.writeSync('tick'), 100);
  writer.signal.addEventListener('abort', () => clearInterval(timer));

  for await (const batch of readable) {
    break; // Aborts writer.signal, which clears the interval.
  }
}

run().catch(console.error);
```

#### `writer[Symbol.asyncDispose]()`

如果 writer 处于打开状态，则调用 `writer.fail()`。如果 writer 在 `end()` 或 `endSync()` 后正在关闭，则等待缓冲数据排空。如果 writer 已关闭或已出错，则立即兑现。

#### `writer.write(chunk[, options])`

* `chunk` {string|ArrayBuffer|SharedArrayBuffer|ArrayBufferView}
* `options` {Object}
  * `signal` {AbortSignal} 仅取消此写入操作。该信号只会取消挂起的 `write()` 调用；不会使 writer 自身失败。
* 返回：{Promise} 当缓冲区空间可用时完成，返回 `undefined`。

写入一个块。

#### `writer.writeSync(chunk)`

* `chunk` {string|ArrayBuffer|SharedArrayBuffer|ArrayBufferView}
* 返回：{boolean} 如果写入被接受则为 `true`，如果缓冲区已满则为 `false`。

同步写入。不阻塞；如果背压处于活动状态则返回 `false`。

#### `writer.writev(chunks[, options])`

* `chunks` {Iterable}，元素为 {string|ArrayBuffer|SharedArrayBuffer|ArrayBufferView}
* `options` {Object}
  * `signal` {AbortSignal} 仅取消此写入操作。该信号只会取消挂起的 `writev()` 调用；不会使 writer 自身失败。
* 返回：{Promise}

将多个块作为单个批次写入。

#### `writer.writevSync(chunks)`

* `chunks` {Iterable}，元素为 {string|ArrayBuffer|SharedArrayBuffer|ArrayBufferView}
* 返回：{boolean} 如果写入被接受则为 `true`，如果缓冲区已满则为 `false`。

同步批次写入。

## `stream/iter` 模块

大多数函数既可作为命名导出使用，也可作为 `Stream` 命名空间对象的属性使用。经典流适配器（`fromReadable()`、
`fromWritable()`、`toReadable()`、`toReadableSync()` 和 `toWritable()`）以及静态辅助对象（`Broadcast`、`Share` 和 `SyncShare`）仅作为命名导出提供。

```mjs
// 命名导出
import { from, pull, bytes, Stream } from 'node:stream/iter';

// 命名空间访问
Stream.from('hello');
```

Iterable Streams API 定义的选项字典使用 Web IDL 转换语义。`null` 会被视为空字典，未知成员会被忽略，已知成员会在操作运行前转换为其声明的类型。转换失败时会使用 Node.js 错误代码，例如
`ERR_INVALID_ARG_TYPE`、`ERR_INVALID_ARG_VALUE` 和 `ERR_OUT_OF_RANGE`。

```cjs
// 命名导出
const { from, pull, bytes, Stream } = require('node:stream/iter');

// 命名空间访问
Stream.from('hello');
```

模块说明符中包含 `node:` 前缀是可选的。

## 源

### `from(input)`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `input` {string|ArrayBuffer|ArrayBufferView|Iterable|AsyncIterable|Object}
  不能是 `null` 或 `undefined`。
* 返回：{AsyncIterable}，其块以 {Uint8Array\[]} 履行。

从输入创建异步字节流。字符串按 UTF-8 编码。`ArrayBuffer` 和 `ArrayBufferView` 会包装为 `Uint8Array`，共享或可调整大小时则复制，参见[字节流][Byte streams]。`input` 中的数组和可迭代对象会递归展平和规范化。展平后的值可能按实现所定义的上限分配到多个批次中。

实现 `Symbol.for('Stream.toAsyncStreamable')` 或 `Symbol.for('Stream.toStreamable')` 的对象通过对应协议转换。`toAsyncStreamable` 优先于 `toStreamable`，两者都优先于迭代协议（`Symbol.asyncIterator`、`Symbol.iterator`）。如果某个值需连续转换超过 100 次，例如转换方法始终返回对象自身，则以带 `ERR_INVALID_ARG_VALUE` 代码的 `RangeError` 拒绝。

无转换的 [`push()`][] 流的可读端、[`fromReadable()`][] 返回的可迭代对象和 `from()` 自身的结果都已产出标准化批次，因此 `from()` 会原样返回它们。

按顺序处理迭代器的 `next()` 和 `throw()` 调用。如果前一个调用仍等待结果，例如在等待 `input` 中的 Promise，后一个调用会等待。`return()` 不等待。所有尚未兑现的 `next()` 立即以 `{ done: true, value: undefined }` 兑现，仍在等待的 `throw()` 以各自参数拒绝，`return()` 立即兑现。关闭 `input` 及仍在读取的任一嵌套可迭代对象的迭代器时，会调用它们的 `return()`，也不等待结果。之后到达的结果会被丢弃，后续 `next()` 以 `{ done: true, value: undefined }` 兑现。

`throw(error)` 会等待先前发出的 `next()` 调用完成。这些调用的兑现值或拒绝原因维持原样，不受 `error` 影响。然后它按 `return()` 的方式关闭 `input` 的迭代器，忽略关闭时的错误，并以 `error` 拒绝。如果此前的 `next()` 一直未完成，例如 `input` 没有再产出值，`throw()` 也不会完成。要立即停止读取，请调用 `return()`。

```mjs
import { Buffer } from 'node:buffer';
import { from, text } from 'node:stream/iter';

console.log(await text(from('hello')));       // 'hello'
console.log(await text(from(Buffer.from('hello')))); // 'hello'
```

```cjs
const { Buffer } = require('node:buffer');
const { from, text } = require('node:stream/iter');

async function run() {
  console.log(await text(from('hello')));       // 'hello'
  console.log(await text(from(Buffer.from('hello')))); // 'hello'
}

run().catch(console.error);
```

### `fromSync(input)`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `input` {string|ArrayBuffer|ArrayBufferView|Iterable|Object}
  不能是 `null` 或 `undefined`。
* 返回：{Iterable}，其块返回 {Uint8Array\[]}

[`from()`][] 的同步版本。返回同步可迭代对象，不接受异步可迭代对象或 Promise。实现 `Symbol.for('Stream.toStreamable')` 的对象通过该协议转换，优先于 `Symbol.iterator`。同步版本不使用 `toAsyncStreamable` 协议，只实现 `Symbol.for('Stream.toAsyncStreamable')` 的对象会以 `TypeError` 拒绝。如果同时实现 `Symbol.for('Stream.toStreamable')` 或 `Symbol.iterator`，则通过这些协议转换。

```mjs
import { fromSync, textSync } from 'node:stream/iter';

console.log(textSync(fromSync('hello'))); // 'hello'
```

```cjs
const { fromSync, textSync } = require('node:stream/iter');

console.log(textSync(fromSync('hello'))); // 'hello'
```

## 管道

### `pipeTo(source[, ...transforms], writer[, options])`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `source` {AsyncIterable|Iterable} 数据源。
* `...transforms` {Function|Object} 零个或多个要应用的转换。
* `writer` {Object} 具有 `write(chunk)` 方法的目标。
* `options` {Object}
  * `signal` {AbortSignal} 中止流水线。除非 `preventFail` 为 `true`，否则中止会令目标写入器失败。信号通过选项对象传给写入器的 `write()`、`writev()` 和 `end()`，每次调用收到同一个对象。
  * `preventClose` {boolean} 如果为 `true`，则源结束时不调用 `writer.end()`。**默认值：** `false`。
  * `preventFail` {boolean} 如果为 `true`，则发生错误时不调用 `writer.fail()`。**默认值：** `false`。
* 返回：{Promise} 成功时兑现为已写入的总字节数。

将源通过转换管道传输到写入器。如果写入器具有
`writev(chunks)` 方法，则整个批次会在单次调用中传递（启用
分散/聚集 I/O）。

如果写入器实现了可选的 `*Sync` 方法（`writeSync`、`writevSync`、
`endSync`），`pipeTo()` 将尝试首先使用同步方法
作为快速路径，仅当同步方法表明它们无法完成时（例如，背压或等待
下一个事件循环刻度）才回退到异步版本。`fail()` 总是同步调用。

管道失败时，仅当写入器仍打开才会以该错误调用 `writer.fail()`，除非 `preventFail` 为 `true`。若写入器因为关闭中（例如另一生产者调用了 `writer.end()`）、已关闭或已失败而使 `canWrite` 为 `null`，则不干预，以便正在关闭的写入器继续投递数据。无论哪种情况，返回的 Promise 都会以该错误拒绝。如果 `pipeTo()` 在写入器打开时调用了 `endSync()` 或 `end()`，则写入器因管道而关闭，之后发生的错误仍会使其失败，例如等待 `end()` 时 `signal` 中止。

```mjs
import { from, pipeTo } from 'node:stream/iter';
import { compressGzip } from 'node:zlib/iter';
import { open } from 'node:fs/promises';

const fh = await open('output.gz', 'w');
const totalBytes = await pipeTo(
  from('Hello, world!'),
  compressGzip(),
  fh.writer({ autoClose: true }),
);
```

```cjs
const { from, pipeTo } = require('node:stream/iter');
const { compressGzip } = require('node:zlib/iter');
const { open } = require('node:fs/promises');

async function run() {
  const fh = await open('output.gz', 'w');
  const totalBytes = await pipeTo(
    from('Hello, world!'),
    compressGzip(),
    fh.writer({ autoClose: true }),
  );
}

run().catch(console.error);
```

### `pipeToSync(source[, ...transforms], writer[, options])`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `source` {Iterable} 同步数据源。
* `...transforms` {Function|Object} 零个或多个同步转换。
* `writer` {Object} 具有 `writeSync(chunk)` 方法的目标。
* `options` {Object}
  * `failOnIncompleteClose` {boolean} 如果为 `true`，且 `writer.endSync()` 无法同步关闭写入器，则调用 `writer.fail()`。`preventFail` 为 `true` 时忽略此选项。此选项是 Node.js 扩展。
    **默认值：** `false`。
  * `preventClose` {boolean} **默认值：** `false`。
  * `preventFail` {boolean} **默认值：** `false`。
* 返回：{number} 写入的总字节数。

[`pipeTo()`][] 的同步版本。`source`、所有转换和
`writer` 必须是同步的。不能接受异步可迭代对象或 Promise。

`writer` 必须具有 `writeSync()` 方法。其他方法可选：存在 `writevSync()` 时，它用于含多个数据块的批次。调用 `endSync()` 关闭写入器（`preventClose` 为 `true` 时除外），管道失败时调用 `fail()`（`preventFail` 为 `true` 时除外）。没有 `endSync()` 的写入器不会被关闭。

`pipeToSync()` 从不回退到异步写入器方法。如果 `writer.endSync()` 因为写入器无法同步关闭而返回 `-1`，例如 [`push()`][] 写入器中的数据尚未被使用方读完，则 `pipeToSync()` 抛出 `ERR_INVALID_STATE`。此时已经接受了所有数据，默认不会令写入器失败，仍可通过 `await writer.end()` 等方式将其关闭。如果无法通过其他方式关闭写入器（例如它没有 `end()` 方法），或调用方不会将其关闭，请设置 `failOnIncompleteClose`，以便使用抛出的错误令写入器失败。

如果 `writeSync()` 或 `writevSync()` 返回 `false`，则 `pipeToSync()` 会抛出带 `ERR_OUT_OF_RANGE` 的 `RangeError`，因为写入器已耗尽可用容量。如果写入器停止（例如已失败或消费者停止读取），因此拒绝写入或 `endSync()` 返回 `-1`，则 `pipeToSync()` 会抛出停止原因。如果 [`writer.signal`][] 是已中止的 {AbortSignal}，会抛出它的 `reason`，不再抛出 `RangeError` 或 `TypeError`。仅在上述情形读取 `writer.signal`，因此正常完成的管道不会使延迟创建的信号被创建。

若写入器尚未停止，但已经关闭或正在关闭，所以 `canWrite` 为 `null` 并拒绝写入，则 `pipeToSync()` 会抛出带 `ERR_INVALID_STATE` 的 `TypeError`，指出写入器已关闭，而非抛出 `RangeError`。只有写入被拒时才读取 `canWrite`。

与 [`pipeTo()`][] 一致，管道失败时只会终止仍开着的写入器。正在关闭、已经关闭或处于失败状态的写入器原样保留，`pipeToSync()` 会抛出该错误。`failOnIncompleteClose` 是显式请求，因此即使 `endSync()` 让写入器处于关闭中，也会使其失败。

### `pull(source[, ...transforms][, options])`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `source` {AsyncIterable|Iterable} 数据源。
* `...transforms` {Function|Object} 零个或多个要应用的转换。
* `options` {Object}
  * `signal` {AbortSignal} 中止管道。
* 返回：{AsyncIterable}，其数据块以 {Uint8Array\[]} 的形式完成

创建惰性异步流水线。调用 `pull()` 时执行源转换和可流化协议分派，直到消费返回的可迭代对象时才从 `source` 读取数据。各转换按顺序执行。

`signal` 中止时，正在等待的读取（或下一次读取）及之后所有读取都会以 `signal.reason` 拒绝。如果 `signal` 已经中止，`pull()` 仍会返回一个可迭代对象，从中读取会以 `signal.reason` 拒绝，不会读取 `source`。一旦迭代器的 `return()` 已调用，或 `throw()` 已运行（见下文），后面的读取会以 `{ done: true, value: undefined }` 兑现。[`broadcast.push()`][] 和 [`share.pull()`][] 在 `signal` 已中止时创建的消费者也遵循相同行为。

在读取等待期间调用迭代器的 `return()`，变换的 `signal` 会中止。等待的读取、之后排队的读取及 `return()` 均立即以 `{ done: true, value: undefined }` 兑现。接着按从最外层开始的顺序调用有状态变换迭代器的 `return()`，再关闭来源迭代器，不等待这些操作完成。如果读取等待时 `signal` 中止，也使用相同顺序。随后传回的结果会丢弃，后续读取以 `{ done: true, value: undefined }` 兑现。在调用 `null` 之后，即使来源结束，变换也不会收到刷新信号（`return()`）。

迭代器的 `throw(error)` 和 `next()` 会按顺序处理，行为与 [`from()`][] 相同。它先等之前发起的读取按原本结果兑现或拒绝，`error` 不会替换此前的结果。随后像此时执行 `return()` 一样停止管道。变换的 `signal` 会以 `AbortError` {DOMException} 中止，变换和来源都会关闭，关闭错误被忽略。最后 `error` 会用于拒绝调用。后续读取以 `{ done: true, value: undefined }` 兑现。若 `throw()` 等待期间调用 `return()`，管道会立即停止，等待中的读取以 `{ done: true, value: undefined }` 兑现，`throw()` 则以它自身的参数拒绝。

```mjs
import { from, pull, text } from 'node:stream/iter';

const asciiUpper = (chunks) => {
  if (chunks === null) return null;
  return chunks.map((c) => {
    for (let i = 0; i < c.length; i++) {
      c[i] -= (c[i] >= 97 && c[i] <= 122) * 32;
    }
    return c;
  });
};

const result = pull(from('hello'), asciiUpper);
console.log(await text(result)); // 'HELLO'
```

```cjs
const { from, pull, text } = require('node:stream/iter');

const asciiUpper = (chunks) => {
  if (chunks === null) return null;
  return chunks.map((c) => {
    for (let i = 0; i < c.length; i++) {
      c[i] -= (c[i] >= 97 && c[i] <= 122) * 32;
    }
    return c;
  });
};

async function run() {
  const result = pull(from('hello'), asciiUpper);
  console.log(await text(result)); // 'HELLO'
}

run().catch(console.error);
```

使用 `AbortSignal`：

```mjs
import { pull } from 'node:stream/iter';

const ac = new AbortController();
const result = pull(source, transform, { signal: ac.signal });
ac.abort(); // 管道在下一次迭代时抛出 AbortError
```

```cjs
const { pull } = require('node:stream/iter');

const ac = new AbortController();
const result = pull(source, transform, { signal: ac.signal });
ac.abort(); // 管道在下一次迭代时抛出 AbortError
```

### `pullSync(source[, ...transforms])`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `source` {Iterable} 同步数据源。
* `...transforms` {Function|Object} 零个或多个同步转换。
* 返回：{Iterable}，其数据块返回 {Uint8Array\[]}

[`pull()`][] 的同步版本。源转换和 streamable 协议分派会在调用 `pullSync()` 时进行。所有转换都必须是同步的。

## 推送流

### `push([...transforms][, options])`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `...transforms` {Function|Object} 应用于可读侧的可选转换。
* `options` {Object}
  * `budget` {number} 施加背压前可缓冲的最大字节数。必须为正整数。
    **默认值：** `16384`。
  * `backpressure` {string} 背压策略：`'strict'`、`'unbounded'`、
    `'drop-oldest'` 或 `'drop-newest'`。**默认值：** `'strict'`。
  * `signal` {AbortSignal} 中止流。在 `writer.end()` 后缓冲数据排空期间，信号仍保持有效；此时中止会使写入器失败，并拒绝尚未完成的 `end()` Promise。
* 返回：{Object}
  * `writer` {Writable} 写入器侧。
  * `readable` {AsyncIterable}，其数据块兑现为 {Uint8Array\[]}

创建具有背压的推送流。写入器推入数据；
可读侧作为异步可迭代对象被消费。

```mjs
import { push, text } from 'node:stream/iter';

const { writer, readable } = push();

// 生产者和消费者必须并发运行。使用严格背压
// （默认）时，待处理的写入会阻塞直到消费者读取。
const producing = (async () => {
  await writer.write('hello');
  await writer.write(' world');
  await writer.end();
})();

console.log(await text(readable)); // 'hello world'
await producing;
```

```cjs
const { push, text } = require('node:stream/iter');

async function run() {
  const { writer, readable } = push();

  // 生产者和消费者必须并发运行。使用严格背压
  // （默认）时，待处理的写入会阻塞直到消费者读取。
  const producing = (async () => {
    await writer.write('hello');
    await writer.write(' world');
    await writer.end();
  })();

  console.log(await text(readable)); // 'hello world'
  await producing;
}

run().catch(console.error);
```

`push()` 返回的写入器符合 \[Writer 接口]\[]。

接受零长度数据块，但不将其缓冲。它们不会交付给使用方，即使已施加背压，`writeSync()` 和 `write()` 也会报告成功。

在可读流的迭代器上调用 `throw(error)`，会等此前读取按原本结果兑现，可能得到已写入的数据、结束信号或写入器的错误。之后像 `return()` 一样停止消费者，并以 `error` 拒绝。对写入器来说，此停止等同于 `return()`，`error` 不会传给写入器。等待中的和后续写入都会以带 `ERR_INVALID_STATE` 的 `TypeError` 拒绝，`writer.signal` 以该错误中止，等待排空的调用返回 `false`。后续读取以 `{ done: true, value: undefined }` 兑现。没有等待读取时，`throw()` 立即执行。如果在等待期间调用 `return()`，等待的读取以 `{ done: true, value: undefined }` 兑现，`throw()` 随后以 `error` 拒绝。

`readable` 存在变换时，迭代器的 `return()` 会像 [`pull()`][] 的 `return()` 一样停止变换。变换的 `signal` 会中止，等待的读取立即以 `{ done: true, value: undefined }` 兑现，后续读取报告结束，所有变换都不会收到刷新信号（`null`）。接着写入器会被取消，与不带变换的消费者停止读取时相同。

## 双工通道

### `duplex([options])`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `options` {Object}
  * `budget` {number} 两个方向的缓冲区大小，以字节为单位。即使 `a` 与 `b` 都覆盖该选项，也必须是正整数。**默认值：** `16384`。
  * `backpressure` {string} 两个方向的策略。
    **默认值：** `'strict'`。
  * `signal` {AbortSignal} 两个通道的取消信号。
  * `a` {Object} A 到 B 方向的专用选项。会覆盖
    共享选项。
    * `budget` {number}
    * `backpressure` {string}
  * `b` {Object} B 到 A 方向的专用选项。会覆盖共享选项。
    * `budget` {number}
    * `backpressure` {string}
* 返回：{Array} 一对双工通道 `[channelA, channelB]`。

创建一对连接的双工通道用于双向通信，
类似于 `socketpair()`。写入一个通道写入器的数据会出现在
另一个通道的可读侧。

每个通道具有：

* `writer` — 一个用于向对端发送数据的 \[写入器接口]\[] 对象。
* `readable` — 一个用于从对端读取数据的 {AsyncIterable}。
* `close()` 正常关闭通道的此端，操作具有幂等性。等对端读完写给 `writer` 的数据后，返回的 Promise 会兑现。如果 `writer` 已失败则拒绝。
* `abort([reason])` 立即以错误关闭通道的此端，无需等待对端。参见 [`channel.abort()`][]。
* `[Symbol.asyncDispose]()` 支持 `await using` 的异步资源释放。调用 `close()`。

```mjs
import { duplex, text } from 'node:stream/iter';

const [client, server] = duplex();

// 服务器回显
const serving = (async () => {
  for await (const chunks of server.readable) {
    await server.writer.writev(chunks);
  }
  await server.writer.end();
})();

await client.writer.write('hello');
await client.writer.end();

console.log(await text(client.readable)); // 'hello'
await serving;
```

```cjs
const { duplex, text } = require('node:stream/iter');

async function run() {
  const [client, server] = duplex();

  // 服务器回显
  const serving = (async () => {
    for await (const chunks of server.readable) {
      await server.writer.writev(chunks);
    }
    await server.writer.end();
  })();

  await client.writer.write('hello');
  await client.writer.end();

  console.log(await text(client.readable)); // 'hello'
  await serving;
}

run().catch(console.error);
```

#### `channel.abort([reason])`

<!-- YAML
added: REPLACEME
-->

* `reason` {any} **默认值：** 新的 `AbortError` {DOMException}。
* 返回：{Promise} 兑现值为 `undefined`。

立即以错误关闭双向通道的此端。`abort()` 会以 `reason` 使此端的 `writer` 失败，并停止此端的 `readable`，使其不再产出数据。对端写入器也会以 `reason` 失败，对端等待中的写入、后续写入及 [`ondrain()`][] 等待器都会以 `reason` 拒绝。已关闭的写入器不受影响。如果对端写入器正在关闭，且此端已读取它的全部数据，则对端写入器会正常关闭，如同读完最后一批后停止读取（参见 [`writer.end()`][]）。已经写入此端 `writer` 的数据仍会在对端收到 `reason` 前送达，与 `writer.fail()` 的行为相同。

`abort()` 不等待对端，返回已经兑现的 Promise。再次调用 `abort()` 不会产生影响。等待中的 `close()` Promise 会以 `reason` 拒绝，写入器已经关闭时则兑现。`abort()` 之后调用 `close()` 会返回同一个 Promise。若在 `abort()` 前未调用 `close()`，此后 `close()` 会返回以 `undefined` 兑现的 Promise，因此用 `await using` 释放已经中止的通道时不会抛出异常。

```mjs
import { duplex } from 'node:stream/iter';

const [client, server] = duplex();
await using channel = client;

await channel.writer.write('request');
// Give up without waiting for the server to read.
await channel.abort(new Error('timed out'));

try {
  for await (const batch of server.readable);
} catch (err) {
  console.log(err.message); // 'timed out'
}
```

```cjs
const { duplex } = require('node:stream/iter');

async function run() {
  const [client, server] = duplex();
  await using channel = client;

  await channel.writer.write('request');
  // Give up without waiting for the server to read.
  await channel.abort(new Error('timed out'));

  try {
    for await (const batch of server.readable);
  } catch (err) {
    console.log(err.message); // 'timed out'
  }
}

run().catch(console.error);
```

## 消费者

### `array(source[, options])`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `source` {AsyncIterable|Iterable}，其块必须为 {Uint8Array\[]}
* `options` {Object}
  * `signal` {AbortSignal}
  * `limit` {number} 要收集的最大字节数。如果收集到的总字节数超过限制，将抛出 `ERR_OUT_OF_RANGE` 错误
* 返回：{Promise} 完成时返回一个 `Uint8Array` 对象数组。

将所有块收集为 `Uint8Array` 值的数组（不进行连接）。

### `arrayBuffer(source[, options])`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `source` {AsyncIterable|Iterable}，其块必须为 {Uint8Array\[]}
* `options` {Object}
  * `signal` {AbortSignal}
  * `limit` {number} 要收集的最大字节数。如果收集到的总字节数超过限制，将抛出 `ERR_OUT_OF_RANGE` 错误
* 返回：{Promise} 完成时返回一个 `ArrayBuffer` 对象。

将所有字节收集到一个 `ArrayBuffer` 中。

### `arrayBufferSync(source[, options])`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `source` {Iterable}，其块必须为 {Uint8Array\[]}
* `options` {Object}
  * `limit` {number} 要收集的最大字节数。如果收集到的总字节数超过限制，将抛出 `ERR_OUT_OF_RANGE` 错误
* 返回：{ArrayBuffer}

[`arrayBuffer()`][] 的同步版本。

### `arraySync(source[, options])`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `source` {Iterable}，其块必须为 {Uint8Array\[]}
* `options` {Object}
  * `limit` {number} 要收集的最大字节数。如果收集到的总字节数超过限制，将抛出 `ERR_OUT_OF_RANGE` 错误
* 返回：{Uint8Array\[]}

[`array()`][] 的同步版本。

### `bytes(source[, options])`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `source` {AsyncIterable|Iterable}，其块必须为 {Uint8Array\[]}
* `options` {Object}
  * `signal` {AbortSignal}
  * `limit` {number} 要收集的最大字节数。如果收集到的总字节数超过限制，将抛出 `ERR_OUT_OF_RANGE` 错误
* 返回：{Promise} 完成时返回一个 `Uint8Array` 对象。

将流中的所有字节收集到单个 `Uint8Array` 中。

```mjs
import { from, bytes } from 'node:stream/iter';

const data = await bytes(from('hello'));
console.log(data); // Uint8Array(5) [ 104, 101, 108, 108, 111 ]
```

```cjs
const { from, bytes } = require('node:stream/iter');

async function run() {
  const data = await bytes(from('hello'));
  console.log(data); // Uint8Array(5) [ 104, 101, 108, 108, 111 ]
}

run().catch(console.error);
```

### `bytesSync(source[, options])`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `source` {Iterable}，其块必须为 {Uint8Array\[]}
* `options` {Object}
  * `limit` {number} 要消耗的最大字节数。如果收集的总字节数超过限制，将抛出 `ERR_OUT_OF_RANGE` 错误
* 返回：{Uint8Array}

[`bytes()`][] 的同步版本。

### `dump(source[, options])`

<!-- YAML
added: v26.12.0
-->

* `source` {AsyncIterable|Iterable} 其数据块必须为 {Uint8Array\[]}
* `options` {Object}
  * `signal` {AbortSignal}
  * `limit` {number} 消费的最大字节数。如果读取的总字节数超过此限制，则抛出 `ERR_OUT_OF_RANGE` 错误
* 返回：{Promise} 兑现值为 `undefined`。

读完一个源，并丢弃每个数据块。`dump()` 不保留数据，有别于其他使用方。无论源产出多少数据，内存中最多保留一个批次。

在无需流内容时，可以用此方法消费该流。例如，QUIC 流只在消费数据时才向对端归还流量控制额度，因此即使接收方不需要载荷，也必须读到结束。

如果源中途出错，返回的 Promise 将以该错误拒绝。

`limit` 没有默认值。未指定限制时，`dump()` 会读取直到源耗尽。配置了限制且源超出限制时，Promise 会拒绝，源会被取消。只丢弃部分数据时不会报告成功。

```mjs
import { dump, from, pull, tap } from 'node:stream/iter';

// Count the bytes flowing through a stream without retaining any of them.
let bytesSeen = 0;
const counter = tap((chunks) => {
  for (const chunk of chunks) bytesSeen += chunk.byteLength;
});

await dump(pull(from('hello world'), counter));
console.log(bytesSeen); // 11
```

```cjs
const { dump, from, pull, tap } = require('node:stream/iter');

async function run() {
  // Count the bytes flowing through a stream without retaining any of them.
  let bytesSeen = 0;
  const counter = tap((chunks) => {
    for (const chunk of chunks) bytesSeen += chunk.byteLength;
  });

  await dump(pull(from('hello world'), counter));
  console.log(bytesSeen); // 11
}

run().catch(console.error);
```

### `dumpSync(source[, options])`

<!-- YAML
added: v26.12.0
-->

* `source` {Iterable} 其数据块必须为 {Uint8Array\[]}
* `options` {Object}
  * `limit` {number} 消费的最大字节数。如果读取的总字节数超过此限制，则抛出 `ERR_OUT_OF_RANGE` 错误
* 返回：{undefined}

[`dump()`][] 的同步版本。如果 `source` 不可同步迭代，则抛出 `ERR_INVALID_ARG_TYPE`。

### `text(source[, options])`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `source` {AsyncIterable|Iterable}，其块必须为 {Uint8Array\[]}
* `options` {Object}
  * `encoding` {string} 文本编码。**默认：** `'utf-8'`。
  * `signal` {AbortSignal}
  * `limit` {number} 要消耗的最大字节数。如果收集的总字节数超过限制，将抛出 `ERR_OUT_OF_RANGE` 错误
* 返回：{Promise} 完成时返回一个 `string`。

收集所有字节并解码为文本。

```mjs
import { from, text } from 'node:stream/iter';

console.log(await text(from('hello'))); // 'hello'
```

```cjs
const { from, text } = require('node:stream/iter');

async function run() {
  console.log(await text(from('hello'))); // 'hello'
}

run().catch(console.error);
```

### `textSync(source[, options])`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `source` {Iterable}，其块必须为 {Uint8Array\[]}
* `options` {Object}
  * `encoding` {string} **默认：** `'utf-8'`。
  * `limit` {number} 要消耗的最大字节数。如果收集的总字节数超过限制，将抛出 `ERR_OUT_OF_RANGE` 错误
* 返回：{string}

[`text()`][] 的同步版本。

## 工具

### `ondrain(drainable)`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `drainable` {Object|Function} 实现可等待排空协议的对象或函数。
* 返回：{Promise|null}

等待 drainable 写入器恢复物理缓冲区容量。如果对象未实现 drainable 协议，则返回 `null`；否则返回一个 Promise，当缓冲数据低于字节预算时，该 Promise 会兑现为 `true`。

对于使用 `'drop-oldest'` 或 `'drop-newest'` 的写入器，即使写入不会阻塞，此方法也会等待物理容量恢复。这样，生产者就可以在写入前等待，以避免数据丢失。

```mjs
import { push, ondrain, text } from 'node:stream/iter';

const { writer, readable } = push({ budget: 16384 });
const chunk = new Uint8Array(8192);  // 8 KB
writer.writeSync(chunk);
writer.writeSync(chunk);  // 总计 16 KB -- 缓冲区已满

// 开始消费，以便缓冲区实际排空
const consuming = text(readable);

// 缓冲区已满 -- 等待排空
const canWrite = await ondrain(writer);
if (canWrite) {
  await writer.write('c');
}
await writer.end();
await consuming;
```

```cjs
const { push, ondrain, text } = require('node:stream/iter');

async function run() {
  const { writer, readable } = push({ budget: 16384 });
  const chunk = new Uint8Array(8192);  // 8 KB
  writer.writeSync(chunk);
  writer.writeSync(chunk);  // 总计 16 KB -- 缓冲区已满

  // 开始消费，以便缓冲区实际排空
  const consuming = text(readable);

  // 缓冲区已满 -- 等待排空
  const canWrite = await ondrain(writer);
  if (canWrite) {
    await writer.write('c');
  }
  await writer.end();
  await consuming;
}

run().catch(console.error);
```

### `merge(...sources[, options])`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `...sources` {AsyncIterable|Iterable} 其块必须是 {Uint8Array\[]}
* `options` {Object}
  * `signal` {AbortSignal}
* 返回：{AsyncIterable} 其块兑现为 {Uint8Array\[]}

通过按时间顺序产出批次来合并多个异步可迭代对象，先产出数据的源先交付。所有源都会并发消费，每个源最多有一个待处理的 `next()` 调用。

如果调用 `merge()` 时 `signal` 已中止，则不会转换或读取来源。因此即使来源无效，`merge()` 也不会抛出异常。对返回的可迭代对象调用 `next()` 会以 `signal.reason` 拒绝，直到调用迭代器的 `return()` 或 `throw()`，与 [`pull()`][] 相同。

如果某个源失败，返回的可迭代对象会以该源的错误拒绝。`merge()` 会对其他源调用 `return()`，但不会等其结束。暂停在 `await` 上的异步生成器源只会在该 `await` 完成后运行清理代码。

如果等待 `next()` 时调用迭代器的 `return()`，等待中的调用会立即以 `{ done: true, value: undefined }` 兑现，`merge()` 会调用各来源的 `return()`，并且不等待它们完成。

迭代器的 `throw(error)` 会等待先前发出的 `next()` 按原来的结果完成，`error` 不会影响这些读取。之后，它像在此时调用 `return()` 一样停止合并，再以 `error` 拒绝。后续 `next()` 以 `{ done: true, value: undefined }` 兑现。若等待 `throw()` 时调用 `return()`，会立即停止合并，`throw()` 随后以自身参数拒绝。

`next()` 调用按次序完成。除非合并已结束，等待 `next()` 时若 `signal` 中止，所有等待和后续的调用均会以 `signal.reason` 拒绝。

```mjs
import { from, merge, text } from 'node:stream/iter';

const merged = merge(from('hello '), from('world'));
console.log(await text(merged)); // 顺序取决于时机
```

```cjs
const { from, merge, text } = require('node:stream/iter');

async function run() {
  const merged = merge(from('hello '), from('world'));
  console.log(await text(merged)); // 顺序取决于时机
}

run().catch(console.error);
```

### `tap(callback)`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `callback` {Function} `(chunks, options) => void` 每个批次都会调用，源结束时以 `null` 调用。`options.signal` 是流水线的 {AbortSignal}。
* 返回：{Function} 无状态转换。

创建一个直通转换，用于观察批次而不修改它们。适用于日志记录、指标或调试。

```mjs
import { from, pull, text, tap } from 'node:stream/iter';

const result = pull(
  from('hello'),
  tap((chunks) => {
    if (chunks !== null) console.log('Batch size:', chunks.length);
  }),
);
console.log(await text(result));
```

```cjs
const { from, pull, text, tap } = require('node:stream/iter');

async function run() {
  const result = pull(
    from('hello'),
    tap((chunks) => {
      if (chunks !== null) console.log('Batch size:', chunks.length);
    }),
  );
  console.log(await text(result));
}

run().catch(console.error);
```

`tap()` 故意不阻止 tapping 回调对块的就地修改；但返回值会被忽略。

### `tapSync(callback)`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `callback` {Function}
* 返回：{Function}

[`tap()`][] 的同步版本。

## 多消费者

### `broadcast([options])`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `options` {Object}
  * `budget` {number} 缓冲区大小，以字节为单位。必须为正整数。
    **默认值：** `65536`。
  * `backpressure` {string} `'strict'`、`'unbounded'`、`'drop-oldest'` 或
    `'drop-newest'`。**默认值：** `'strict'`。
  * `signal` {AbortSignal}
* 返回：{Object}
  * `writer` {Writable}
  * `broadcast` {BroadcastChannel}

创建一个推模型多消费者广播通道。单个写入器将数据推送到多个消费者。每个消费者都有一个指向共享缓冲区的独立游标。

调用 `writer.fail()` 后，每个消费者，包括之后加入的消费者，仍会读完为其缓冲的数据，再以 `fail()` 的原因拒绝。

没有消费者且没有等待中的写入时，`writer.end()` 会立即完成。之后加入的消费者可先读取缓冲数据，然后读到流结束。如果存在等待中的写入，写入器开始关闭。`end()` 会等所有写入都完成，而且关闭期间注册的每个消费者都已经读到结束或脱离，包括在 `end()` 调用后加入的消费者。在有消费者加入前，`end()` 和等待中的写入都会持续等待。

`signal` 中止时，先用中止原因使写入器失败，再以它取消广播。正在等待和此后的写入、等待中的 `writer.end()` 及所有消费者都会以同一原因拒绝。`writeSync()` 与 `writevSync()` 返回 `false`。

```mjs
import { broadcast, text } from 'node:stream/iter';

const { writer, broadcast: bc } = broadcast();

// 在写入前创建消费者
const c1 = bc.push();  // 消费者 1
const c2 = bc.push();  // 消费者 2

// 生产者和消费者必须并发运行。当缓冲区填满时，待处理的写入会阻塞，直到消费者读取。
const producing = (async () => {
  await writer.write('hello');
  await writer.end();
})();

const [r1, r2] = await Promise.all([text(c1), text(c2)]);
console.log(r1); // 'hello'
console.log(r2); // 'hello'
await producing;
```

```cjs
const { broadcast, text } = require('node:stream/iter');

async function run() {
  const { writer, broadcast: bc } = broadcast();

  // 在写入前创建消费者
  const c1 = bc.push();  // 消费者 1
  const c2 = bc.push();  // 消费者 2

  // 生产者和消费者必须并发运行。当缓冲区填满时，待处理的写入会阻塞，直到消费者读取。
  const producing = (async () => {
    await writer.write('hello');
    await writer.end();
  })();

  const [r1, r2] = await Promise.all([text(c1), text(c2)]);
  console.log(r1); // 'hello'
  console.log(r2); // 'hello'
  await producing;
}

run().catch(console.error);
```

#### `broadcast.cancel([reason])`

* `reason` {any}

取消广播。如果提供了非 `undefined` 的 `reason`，所有消费者都会以该原因拒绝。带变换的消费者会像其 `signal` 中止时那样停止。变换的 `signal` 会以 `reason` 中止，有状态变换的迭代器会关闭，等待和后续的读取以 `reason` 拒绝。若省略理由或传入 `undefined`，则消费者正常结束，如同其迭代器的 `return()` 被调用。正在等待的读取会以 `{ done: true, value: undefined }` 兑现，变换均不会收到刷新信号（`null`）。

取消时也会关闭配对的写入器，此后其 `canWrite` 为 `null`，从而让 [`Broadcast.from()`][] 创建的泵停止拉取来源。等待写入的数据不会被写入，而会以 `reason` 拒绝。如果未提供原因，使用带 `ERR_INVALID_STATE` 的 `TypeError`，该对象同时是 [`writer.signal`][] 的 `reason`。之后的 `write()`、`writev()` 和 `end()` 会以相同值拒绝，`endSync()` 返回 `-1`。因此写向已取消写入器的 [`pipeTo()`][] 和 [`pipeToSync()`][] 均会报告该错误。

缓冲数据会被丢弃。取消后通过 `broadcast.push()` 创建的消费者不会注册，也不会读到这些数据。如果传入 `reason`，首次读取会以该原因拒绝。下述错误情形下，会以对应错误拒绝。其余情况下，以 `{ done: true }` 完成。

如果已调用 `writer.end()`，但写入的数据尚未送达所有消费者，则这些数据会丢弃，`end()` 返回的 Promise 会以等待写入所收到的同一个值拒绝。如果数据已全部送达，则 Promise 以已写入的字节数兑现。

如果调用 `cancel()` 时写入器已失败，且没有提供原因（包括通过 `broadcast[Symbol.dispose]()` 调用的情形），会保留原来的错误。各消费者仍会先读完为自己缓冲的数据，再以 `fail()` 的原因拒绝。之后创建的消费者也以此拒绝。此类消费者在脱离前仍计入 `consumerCount`。

#### `broadcast.consumerCount`

* {number}

活动消费者的数量。

#### `broadcast.push([...transforms][, options])`

* `...transforms` {Function|Object}
* `options` {Object}
  * `signal` {AbortSignal}
* 返回：{AsyncIterable}，其块以 {Uint8Array\[]} 兑现

创建一个新消费者。可选的转换会应用于该消费者所见的数据。

调用消费者迭代器的 `return()` 会立即使消费者脱离，即使还有读取在等待。它不再计入 `consumerCount` 或背压限额，等待及在其之后排队的读取都会立即以 `{ done: true, value: undefined }` 兑现。若有变换，管道会像经由 [`pull()`][] 的 `return()` 停止一样处理，任何变换都不会收到刷新信号（`null`）。

在消费者迭代器上调用 `throw(error)`，会等此前读取完成，并按原本的结果返回数据、流的终点或其自身的错误。之后会像调用 `return()` 一样停止消费者，再以 `error` 拒绝。后续读取以 `{ done: true, value: undefined }` 兑现。若没有读取等待，`throw()` 立即执行。在它等待时调用 `return()` 会立即使消费者脱离，随后 `throw()` 以 `error` 拒绝。

#### `broadcast[Symbol.dispose]()`

`broadcast.cancel()` 的别名。

### `Broadcast.from(input[, options])`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `input` {AsyncIterable|Iterable|BroadcastChannel}
* `options` {Object} 与 `broadcast()` 相同。
* 返回：{BroadcastChannel|Object} `broadcastProtocol` 输入会直接返回其
  {BroadcastChannel}。其他输入会返回 `{ writer, broadcast }`。

从现有源创建一个 {BroadcastChannel}。源会被自动消费，并推送给所有订阅者。

### `broadcastFrom(input[, options])`

<!-- YAML
added: REPLACEME
-->

* `input` {AsyncIterable|Iterable|BroadcastChannel|string|ArrayBuffer|ArrayBufferView|Object}
* `options` {Object} 与 `broadcast()` 相同。
* 返回：{BroadcastChannel}

创建并返回一个由 `input` 提供数据的 {BroadcastChannel}。与 [`Broadcast.from()`][] 不同，此方法不返回写入器，数据直接来自 `input`。

如果 `input` 实现 `Symbol.for('Stream.broadcastProtocol')`，则用 `options` 调用该方法并返回其结果，结果须为对象。否则，用 [`from()`][] 规范化 `input`，然后写入用 `options` 新建的 [`broadcast()`][] 通道。消费者释放缓冲空间后再从来源读取。取消广播（包括中止 `options.signal`）会停止读取并关闭来源。读取来源失败时，消费者会以该错误拒绝。

在规范化 `input` 前会先转换 `options`。如果 `options.signal` 已中止，返回的广播会以 `signal.reason` 取消，`input` 不会规范化。因此即使 `input` 无效也不抛出异常，每个消费者都会以 `signal.reason` 拒绝。[`Broadcast.from()`][] 使用相同规则，其写入器此时已处于失败状态。

```mjs
import { broadcastFrom, text } from 'node:stream/iter';

const bc = broadcastFrom(['hello', ' ', 'world']);
const [a, b] = await Promise.all([text(bc.push()), text(bc.push())]);
console.log(a); // 'hello world'
console.log(b); // 'hello world'
```

```cjs
const { broadcastFrom, text } = require('node:stream/iter');

async function run() {
  const bc = broadcastFrom(['hello', ' ', 'world']);
  const [a, b] = await Promise.all([text(bc.push()), text(bc.push())]);
  console.log(a); // 'hello world'
  console.log(b); // 'hello world'
}

run().catch(console.error);
```

### `share(source[, options])`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `source` {AsyncIterable} 要共享的源。
* `options` {Object}
  * `budget` {number} 缓冲区大小，以字节为单位。必须为正整数。
    **默认值：** `65536`。
  * `backpressure` {string} `'strict'`、`'unbounded'`、`'drop-oldest'` 或
    `'drop-newest'`。**默认值：** `'strict'`。
  * `signal` {AbortSignal}
* 返回：{Share}

创建一个拉模型多消费者共享流。与 `broadcast()` 不同，源仅在有消费者拉取时才会被读取。多个消费者共享单个缓冲区。

如果 `source` 实现 `Symbol.for('Stream.shareProtocol')`，则会先用未验证的 `options` 调用该方法，并返回其结果。结果必须是对象。

其他情况下，会先转换 `options`，再规范化 `source`。如果 `options.signal` 已中止，返回的共享流会以 `signal.reason` 取消，`source` 不会规范化。因此即使 `source` 无效也不会抛出异常，每个消费者都会以 `signal.reason` 拒绝。

通过 `share.pull()` 创建的使用方从缓冲区中尚存的最早条目开始读取。所有使用方都读取某个条目后，该条目即被释放。当所有使用方都已分离时，缓冲数据会保留给之后附加的使用方，且不会关闭源。不再需要源时，请调用 `share.cancel()`（或释放共享对象）来释放源。

在 `'strict'` 背压模式下，如果使用方在缓冲区达到或超过 `budget` 时仍需从源拉取数据，该使用方会以 `ERR_OUT_OF_RANGE` 拒绝并被分离。它的后续读取以 `{ done: true }` 完成。分离可防止不会重试的使用方（例如通过 `for await...of` 读取，读取被拒绝时不会调用 `return()`）持有缓冲数据并阻塞其他使用方。

使用 `'unbounded'` 时，这类使用方会等到最慢的使用方释放缓冲配额。使用 `'drop-newest'` 时，从源拉取的条目会被丢弃，使用方随后以相同方式等待。因此，这两种情况下，停滞的使用方也会阻塞进度更快的使用方。只有 `'drop-oldest'` 能让进度更快的使用方继续，它会丢弃最慢使用方尚未读取的最早缓冲条目。如果从源拉取的批次超过 `budget`，则先将其拆为更小的条目，以便淘汰时保留配额内最新的数据块。

```mjs
import { from, share, text } from 'node:stream/iter';

const shared = share(from('hello'));

const c1 = shared.pull();
const c2 = shared.pull();

// 并发消费以避免小缓冲区死锁。
const [r1, r2] = await Promise.all([text(c1), text(c2)]);
console.log(r1); // 'hello'
console.log(r2); // 'hello'
```

```cjs
const { from, share, text } = require('node:stream/iter');

async function run() {
  const shared = share(from('hello'));

  const c1 = shared.pull();
  const c2 = shared.pull();

  // 并发消费以避免小缓冲区死锁。
  const [r1, r2] = await Promise.all([text(c1), text(c2)]);
  console.log(r1); // 'hello'
  console.log(r2); // 'hello'
}

run().catch(console.error);
```

<a id="class-share"></a>

### 类：`Share`

<a id="static-method-sharefrominput-options"></a>

#### 静态方法：`Share.from(input[, options])`

<!-- YAML
added:
 - v25.9.0
-->

* `input` {AsyncIterable|Shareable}
* `options` {Object} 与 `share()` 相同。
* 返回：{Share}

从现有源创建一个 {Share}。

#### `share.cancel([reason])`

* `reason` {any}

取消共享流。如果提供的 `reason` 不是 `undefined`，所有消费者都会以原样传入的原因拒绝，有变换的消费者按 [`broadcast.cancel()`][] 的方式停止。若省略原因或传入 `undefined`，则消费者正常完成。

取消后通过 `share.pull()` 创建的消费者不会注册。若提供了 `reason`，首次读取会以此拒绝。下述错误情形下会以对应错误拒绝，其他情况则以 `{ done: true }` 完成。

如果不带原因调用 `cancel()` 时来源已经失败（包括通过 `share[Symbol.dispose]()` 调用时），会保留错误。消费者仍先读完为自己缓冲的数据，再以来源错误拒绝。之后创建的消费者也以此拒绝。

#### `share.consumerCount`

* {number}

活动消费者的数量。

#### `share.pull([...transforms][, options])`

* `...transforms` {Function|Object}
* `options` {Object}
  * `signal` {AbortSignal}
* 返回：{AsyncIterable}，其块以 {Uint8Array\[]} 兑现

创建共享源的新消费者。

调用消费者迭代器的 `return()` 会立即使消费者脱离，即使还有读取在等待。它不再计入 `consumerCount` 或背压限额，等待及在其之后排队的读取都会立即以 `{ done: true, value: undefined }` 兑现。若存在变换，按调用 [`pull()`][] 的 `return()` 停止管道，变换不会收到刷新信号（`null`）。如果该读取还在等待读取来源，则该次来源读取仍会完成。除非届时共享流已取消，结果会像其他结果一样缓冲，提供给其他消费者及之后加入的消费者。如果来源读取报错，会保存错误。

在消费者迭代器上调用 `throw(error)`，会等此前读取完成，并按原本的结果返回数据、流的终点或其自身的错误。之后会像调用 `return()` 一样停止消费者，再以 `error` 拒绝。后续读取以 `{ done: true, value: undefined }` 兑现。若没有读取等待，`throw()` 立即执行。在它等待时调用 `return()` 会立即使消费者脱离，随后 `throw()` 以 `error` 拒绝。

#### `share[Symbol.dispose]()`

`share.cancel()` 的别名。

<a id="interface-shareable"></a>

### 接口：`Shareable`

#### `sharable[Symbol.for('Stream.shareProtocol')]`

* {Function} 返回一个 {Share} 的函数。

<a id="interface-syncshareable"></a>

### 接口：`SyncShareable`

#### `sharable[Symbol.for('Stream.shareSyncProtocol')]`

* {Function} 返回一个 {SyncShare} 的函数。

### `shareSync(source[, options])`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `source` {Iterable} 要共享的同步源。
* `options` {Object}
  * `budget` {number} 必须为正整数。
    **默认值：** `65536`。
  * `backpressure` {string} `'strict'` 或 `'drop-oldest'`。
    **默认值：** `'strict'`。
* 返回：{SyncShare}

[`share()`][] 的同步版本。如果 `source` 实现 `Symbol.for('Stream.shareSyncProtocol')`，就以 `options` 调用该方法并返回其结果。结果必须为对象。

同步使用方无法等待最慢的使用方释放缓冲配额，另一个使用方正在读取时，最慢的使用方也无法前进。因此，不支持 `'unbounded'` 和 `'drop-newest'`，使用它们会抛出 `ERR_INVALID_ARG_VALUE`。

如果来源抛出错误，每个消费者仍会先读取为它缓冲的数据，之后抛出来源错误。

<a id="class-syncshare"></a>

### 类：`SyncShare`

<a id="static-method-syncsharefromsyncinput-options"></a>

#### 静态方法：`SyncShare.fromSync(input[, options])`

<!-- YAML
added:
 - v25.9.0
 - v24.20.0
-->

* `input` {Iterable|SyncShareable}
* `options` {Object}
* 返回：{SyncShare}

#### `share.cancel([reason])`

* `reason` {any}

取消共享流。如果提供的 `reason` 不是 `undefined`，所有消费者都会抛出原样传入的原因。若省略原因或传入 `undefined`，则消费者正常完成。

取消后通过 `share.pull()` 创建的消费者不会注册。若提供 `reason`，首次读取会抛出该原因。下述错误情形下会抛出相应错误，其他情况以 `{ done: true }` 结束。

当 `cancel()` 未提供原因且来源已经失败时（包括通过 `share[Symbol.dispose]()` 调用），会保留来源错误。消费者仍会先读取为自己缓冲的数据，再抛出来源错误，之后创建的消费者也会抛出该错误。

#### `share.consumerCount`

* {number}

活动消费者的数量。

#### `share.pull([...transforms])`

* `...transforms` {Function|Object}
* 返回：{Iterable}，其块返回 {Uint8Array\[]}

创建共享源的新消费者。

调用消费者迭代器的 `return()` 会使消费者脱离。调用 `throw(error)` 会用同样的方式脱离，然后抛出 `error`。后续读取返回 `{ done: true, value: undefined }`。

#### `share[Symbol.dispose]()`

`share.cancel()` 的别名。

## 压缩和解压缩转换

用于 `pull()`、`pullSync()`、
`pipeTo()` 和 `pipeToSync()` 的压缩和解压缩转换可通过
[`node:zlib/iter`][] 模块获得。有关详细信息，请参阅
[`node:zlib/iter` 文档][`node:zlib/iter`]。

## 经典流互操作

这些工具函数在经典
[`stream.Readable`][]/[`stream.Writable`][] 流和 `stream/iter`
API 之间架起了桥梁。

`fromReadable()` 和 `fromWritable()` 都接受鸭子类型对象——它们
不要求输入直接扩展 `stream.Readable` 或 `stream.Writable`。
每个函数的最低契约如下所述。

### `fromReadable(readable)`

<!-- YAML
added:
 - v26.1.0
 - v24.20.0
-->

> 稳定性：1 - 实验性

* `readable` {stream.Readable|Object} 经典 Readable 流，或具有
  `read()`、`pipe()`、`destroy()`、`on()` 和 `removeListener()`
  方法的兼容对象。
* 返回：{AsyncIterable}，其块以 {Uint8Array\[]} 兑现

将经典 Readable 流（或鸭子类型的等效对象）转换为
stream/iter 异步可迭代源，可以传递给 [`from()`][]、
[`pull()`][]、[`text()`][] 等。

如果对象实现了 [`toAsyncStreamable`][] 协议（`stream.Readable` 即如此），
则会使用该协议。否则，该函数会通过鸭子类型检查 `read()`、`pipe()`、`destroy()`、`on()` 和 `removeListener()`
（EventEmitter）方法，并使用批处理异步迭代器包装流。

结果会按实例缓存——使用同一流调用 `fromReadable()` 两次
会返回相同的可迭代对象。

对于 object-mode 或已编码的 Readable 流，块会自动
规范化为 `Uint8Array`。

```mjs
import { Readable } from 'node:stream';
import { fromReadable, text } from 'node:stream/iter';

const readable = new Readable({
  read() { this.push('hello world'); this.push(null); },
});

const result = await text(fromReadable(readable));
console.log(result); // 'hello world'
```

```cjs
const { Readable } = require('node:stream');
const { fromReadable, text } = require('node:stream/iter');

const readable = new Readable({
  read() { this.push('hello world'); this.push(null); },
});

async function run() {
  const result = await text(fromReadable(readable));
  console.log(result); // 'hello world'
}
run();
```

### `fromWritable(writable[, options])`

<!-- YAML
added:
 - v26.1.0
 - v24.20.0
-->

> 稳定性：1 - 实验性

* `writable` {stream.Writable|Object} 经典 Writable 流，或具有
  `write()`、`end()`、`destroy()`、`on()` 和 `removeListener()`
  方法的兼容对象。
* `options` {Object}
  * `backpressure` {string} 背压策略。**默认值：** `'strict'`。
    * `'strict'` —— 缓冲区已满时，一次写入可能需要等待。在该写入被接受或取消之前，后续写入都会被拒绝。
    * `'unbounded'` —— 缓冲区已满时，写入会排队。建议与 [`pipeTo()`][] 一起使用。
    * `'drop-newest'` —— 缓冲区已满时，写入会被静默丢弃。
    * `'drop-oldest'` —— 不支持。会抛出 `ERR_INVALID_ARG_VALUE`。
* 返回：{Object} stream/iter Writer 适配器。

从经典 Writable 流（或
鸭子类型的等效对象）创建 stream/iter Writer 适配器。该适配器可以作为
目的地传递给 [`pipeTo()`][]。

由于经典 Writable 上的所有写入本质上都是异步的，
同步 Writer 方法（`writeSync`、`writevSync`、`endSync`）始终
返回 `false` 或 `-1`，并交由异步路径处理。排队的 `write()` 或
`writev()` 在到达经典 Writable 之前，可以通过其 `options.signal`
取消。

如果 `writer.fail(reason)` 接收到非 Error 类型的原因，经典 Writable 会以
`ERR_FALSY_VALUE_REJECTION` 或 `ERR_OPERATION_FAILED` 错误销毁。
其 `reason` 属性包含原始值，该值仍是 Writer 存储的失败原因。

结果会按实例和背压策略进行缓存——使用相同的流和 `backpressure` 选项两次调用
`fromWritable()` 会返回同一个 Writer。

对于不公开 `writableHighWaterMark`、
`writableLength` 或类似属性的鸭子类型流，
会使用合理的默认值。如果可检测到 Object 模式 writable，则会拒绝它，因为 Writer
接口仅支持字节。

```mjs
import { Writable } from 'node:stream';
import { from, fromWritable, pipeTo } from 'node:stream/iter';

const writable = new Writable({
  write(chunk, encoding, cb) { console.log(chunk.toString()); cb(); },
});

await pipeTo(from('hello world'),
             fromWritable(writable, { backpressure: 'unbounded' }));
```

```cjs
const { Writable } = require('node:stream');
const { from, fromWritable, pipeTo } = require('node:stream/iter');

async function run() {
  const writable = new Writable({
    write(chunk, encoding, cb) { console.log(chunk.toString()); cb(); },
  });

  await pipeTo(from('hello world'),
               fromWritable(writable, { backpressure: 'unbounded' }));
}
run().catch(console.error);
```

### `toReadable(source[, options])`

<!-- YAML
added:
 - v26.1.0
 - v24.20.0
-->

> 稳定性：1 - 实验性

* `source` {AsyncIterable}，其块必须以 {Uint8Array\[]} 形式完成，
  即 [`pull()`][] 或 [`from()`][] 的返回值。
* `options` {Object}
  * `highWaterMark` {number} 在应用背压之前内部缓冲区的大小（以字节为单位）。**默认值：** `65536` (64 KB)。
  * `signal` {AbortSignal} 用于中止 readable 的可选 signal。
* 返回：{stream.Readable}

从 `source` 创建字节模式的 [`stream.Readable`][]（使用
stream/iter API 的原生批处理格式）。生成的每个批次中的 `Uint8Array` 都会作为单独的块推送到 Readable 中。

经典流无法将任意值表示为发出的错误。非 Error 类型的原因会被包装为
`ERR_FALSY_VALUE_REJECTION` 或 `ERR_OPERATION_FAILED` 错误，其
`reason` 属性包含原始值。

```mjs
import { createWriteStream } from 'node:fs';
import { from, pull, toReadable } from 'node:stream/iter';
import { compressGzip } from 'node:zlib/iter';

const source = pull(from('hello world'), compressGzip());
const readable = toReadable(source);

readable.pipe(createWriteStream('output.gz'));
```

```cjs
const { createWriteStream } = require('node:fs');
const { from, pull, toReadable } = require('node:stream/iter');
const { compressGzip } = require('node:zlib/iter');

const source = pull(from('hello world'), compressGzip());
const readable = toReadable(source);

readable.pipe(createWriteStream('output.gz'));
```

### `toReadableSync(source[, options])`

<!-- YAML
added:
 - v26.1.0
 - v24.20.0
-->

> 稳定性：1 - 实验性

* `source` {Iterable}，其块必须返回 {Uint8Array\[]}，例如
  [`pullSync()`][] 或 [`fromSync()`][] 的返回值。
* `options` {Object}
  * `highWaterMark` {number} 在应用背压之前内部缓冲区的大小（以字节为单位）。**默认值：** `65536` (64 KB)。
* 返回：{stream.Readable}

从 `source` 创建字节模式的 [`stream.Readable`][]。
`_read()` 方法会同步从迭代器中提取数据，因此可以立即通过
`readable.read()` 获取数据。

```mjs
import { fromSync, toReadableSync } from 'node:stream/iter';

const source = fromSync('hello world');
const readable = toReadableSync(source);

console.log(readable.read().toString()); // 'hello world'
```

```cjs
const { fromSync, toReadableSync } = require('node:stream/iter');

const source = fromSync('hello world');
const readable = toReadableSync(source);

console.log(readable.read().toString()); // 'hello world'
```

### `toWritable(writer)`

<!-- YAML
added:
 - v26.1.0
 - v24.20.0
-->

> 稳定性：1 - 实验性

* `writer` {Object} 一个 stream/iter Writer。仅需要 `write()` 方法；`end()`、`fail()`、`writeSync()`、`writevSync()`、`endSync()`、
  和 `writev()` 是可选的。
* 返回：{stream.Writable}

创建由 stream/iter Writer 支持的经典 [`stream.Writable`][]。

每次 `_write()` / `_writev()` 调用都会先尝试 Writer 的同步方法
（`writeSync` / `writevSync`），如果同步路径返回 `false`，
则回退到异步方法。类似地，`_final()` 会先尝试 `endSync()`
再尝试 `end()`。当同步路径成功时，回调会通过
`queueMicrotask` 延迟，以保持异步解析约定。

经典流回调无法将任意值表示为错误。非 Error 类型的原因会被包装为
`ERR_FALSY_VALUE_REJECTION` 或 `ERR_OPERATION_FAILED` 错误，然后
传递给回调。该错误的 `reason` 属性包含原始值。

在成功完成之前销毁 Writable 会调用 `writer.fail()`。
如果 `fail()` 不可用，则在 Writer 实现了 `Symbol.dispose` 或
`Symbol.asyncDispose` 时使用相应方法。

Writable 使用经典流的默认 `highWaterMark`。
经典流背压会限制等待传递到底层 Writer 的写入数量，而 Writer 则控制活动的
`_write()` 或 `_writev()` 操作何时完成。

```mjs
import { push, toWritable } from 'node:stream/iter';

const { writer, readable } = push();
const writable = toWritable(writer);

writable.write('hello');
writable.end();
```

```cjs
const { push, toWritable } = require('node:stream/iter');

const { writer, readable } = push();
const writable = toWritable(writer);

writable.write('hello');
writable.end();
```

## 协议符号

这些众所周知的符号允许第三方对象参与流协议，而无需直接从 `node:stream/iter` 导入。

### `Stream.broadcastProtocol`

* 值：`Symbol.for('Stream.broadcastProtocol')`

该值必须是一个函数。当被 `Broadcast.from()` 调用时，它会接收传递给 `Broadcast.from()` 的选项，并且必须返回一个符合 {BroadcastChannel} 接口的对象。实现完全是自定义的——它可以随意管理消费者、缓冲和背压。

```mjs
import {
  broadcast as createBroadcast,
  Broadcast,
  text,
} from 'node:stream/iter';

// 此示例委托给内置的 Broadcast，但自定义
// 实现可以使用任何机制。
class MessageBus {
  #broadcast;
  #writer;

  constructor() {
    const { writer, broadcast } = createBroadcast();
    this.#writer = writer;
    this.#broadcast = broadcast;
  }

  [Symbol.for('Stream.broadcastProtocol')](options) {
    return this.#broadcast;
  }

  send(data) {
    this.#writer.write(new TextEncoder().encode(data));
  }

  close() {
    this.#writer.end();
  }
}

const bus = new MessageBus();
const broadcast = Broadcast.from(bus);
const consumer = broadcast.push();
bus.send('hello');
bus.close();
console.log(await text(consumer)); // 'hello'
```

```cjs
const {
  broadcast: createBroadcast,
  Broadcast,
  text,
} = require('node:stream/iter');

// 此示例委托给内置的 Broadcast，但自定义
// 实现可以使用任何机制。
class MessageBus {
  #broadcast;
  #writer;

  constructor() {
    const { writer, broadcast } = createBroadcast();
    this.#writer = writer;
    this.#broadcast = broadcast;
  }

  [Symbol.for('Stream.broadcastProtocol')](options) {
    return this.#broadcast;
  }

  send(data) {
    this.#writer.write(new TextEncoder().encode(data));
  }

  close() {
    this.#writer.end();
  }
}

const bus = new MessageBus();
const broadcast = Broadcast.from(bus);
const consumer = broadcast.push();
bus.send('hello');
bus.close();
text(consumer).then(console.log); // 'hello'
```

### `Stream.drainableProtocol`

* 值：`Symbol.for('Stream.drainableProtocol')`

实现该协议即可使写入器与 `ondrain()` 兼容。如果没有背压，该方法应返回 `null`；或者在背压解除时返回一个会以真值完成的 promise。

```mjs
import { ondrain } from 'node:stream/iter';

class CustomWriter {
  #queue = [];
  #drain = null;
  #closed = false;
  [Symbol.for('Stream.drainableProtocol')]() {
    if (this.#closed) return null;
    if (this.#queue.length < 3) return Promise.resolve(true);
    this.#drain ??= Promise.withResolvers();
    return this.#drain.promise;
  }
  write(chunk) {
    this.#queue.push(chunk);
  }
  flush() {
    this.#queue.length = 0;
    this.#drain?.resolve(true);
    this.#drain = null;
  }
  close() {
    this.#closed = true;
  }
}
const writer = new CustomWriter();
const ready = ondrain(writer);
console.log(ready); // Promise { true } -- 无背压
```

```cjs
const { ondrain } = require('node:stream/iter');

class CustomWriter {
  #queue = [];
  #drain = null;
  #closed = false;

  [Symbol.for('Stream.drainableProtocol')]() {
    if (this.#closed) return null;
    if (this.#queue.length < 3) return Promise.resolve(true);
    this.#drain ??= Promise.withResolvers();
    return this.#drain.promise;
  }

  write(chunk) {
    this.#queue.push(chunk);
  }

  flush() {
    this.#queue.length = 0;
    this.#drain?.resolve(true);
    this.#drain = null;
  }

  close() {
    this.#closed = true;
  }
}

const writer = new CustomWriter();
const ready = ondrain(writer);
console.log(ready); // Promise { true } -- 无背压
```

### `Stream.shareProtocol`

* 值：`Symbol.for('Stream.shareProtocol')`

该值必须是一个函数。当被 `Share.from()` 调用时，它会接收传递给 `Share.from()` 的选项，并且必须返回一个符合 {Share} 接口的对象。实现完全是自定义的——它可以随意管理共享源、消费者、缓冲和背压。

```mjs
import { share, Share, text } from 'node:stream/iter';

// 此示例委托给内置的 share()，但自定义
// 实现可以使用任何机制。
class DataPool {
  #share;

  constructor(source) {
    this.#share = share(source);
  }

  [Symbol.for('Stream.shareProtocol')](options) {
    return this.#share;
  }
}

const pool = new DataPool(
  (async function* () {
    yield 'hello';
  })(),
);

const shared = Share.from(pool);
const consumer = shared.pull();
console.log(await text(consumer)); // 'hello'
```

```cjs
const { share, Share, text } = require('node:stream/iter');

// 此示例委托给内置的 share()，但自定义
// 实现可以使用任何机制。
class DataPool {
  #share;

  constructor(source) {
    this.#share = share(source);
  }

  [Symbol.for('Stream.shareProtocol')](options) {
    return this.#share;
  }
}

const pool = new DataPool(
  (async function* () {
    yield 'hello';
  })(),
);

const shared = Share.from(pool);
const consumer = shared.pull();
text(consumer).then(console.log); // 'hello'
```

### `Stream.shareSyncProtocol`

* 值：`Symbol.for('Stream.shareSyncProtocol')`

该值必须是一个函数。当被 `SyncShare.fromSync()` 调用时，它会接收传递给 `SyncShare.fromSync()` 的选项，并且必须返回一个符合 {SyncShare} 接口的对象。实现完全是自定义的——它可以随意管理共享源、消费者和缓冲。

```mjs
import { shareSync, SyncShare, textSync } from 'node:stream/iter';

// 此示例委托给内置的 shareSync()，但自定义
// 实现可以使用任何机制。
class SyncDataPool {
  #share;

  constructor(source) {
    this.#share = shareSync(source);
  }

  [Symbol.for('Stream.shareSyncProtocol')](options) {
    return this.#share;
  }
}

const encoder = new TextEncoder();
const pool = new SyncDataPool(
  function* () {
    yield [encoder.encode('hello')];
  }(),
);

const shared = SyncShare.fromSync(pool);
const consumer = shared.pull();
console.log(textSync(consumer)); // 'hello'
```

```cjs
const { shareSync, SyncShare, textSync } = require('node:stream/iter');

// 此示例委托给内置的 shareSync()，但自定义
// 实现可以使用任何机制。
class SyncDataPool {
  #share;

  constructor(source) {
    this.#share = shareSync(source);
  }

  [Symbol.for('Stream.shareSyncProtocol')](options) {
    return this.#share;
  }
}

const encoder = new TextEncoder();
const pool = new SyncDataPool(
  function* () {
    yield [encoder.encode('hello')];
  }(),
);

const shared = SyncShare.fromSync(pool);
const consumer = shared.pull();
console.log(textSync(consumer)); // 'hello'
```

<a id="streamtoasyncstreamable"></a>

### 可流式传输对象

* 值：toWellFormed

该值必须是一个函数，用于将对象转换为可流式传输的值。
当对象传递给 `from()` 时，会调用此方法以生成
实际数据。它可以返回任何解析为字符串、`Uint8Array`、
`AsyncIterable`、`Iterable` 或其他可流式传输对象的值。

```mjs
import { from, text } from 'node:stream/iter';

class Greeting {
  #name;

  constructor(name) {
    this.#name = name;
  }

  [Symbol.for('Stream.toAsyncStreamable')]() {
    return `hello ${this.#name}`;
  }
}

const stream = from(new Greeting('world'));
console.log(await text(stream)); // 'hello world'
```

```cjs
const { from, text } = require('node:stream/iter');

class Greeting {
  #name;

  constructor(name) {
    this.#name = name;
  }

  [Symbol.for('Stream.toAsyncStreamable')]() {
    return `hello ${this.#name}`;
  }
}

const stream = from(new Greeting('world'));
text(stream).then(console.log); // 'hello world'
```

### `Stream.toStreamable`

* 值：`Symbol.for('Stream.toStreamable')`

值须为同步将对象转换为流式值的函数。对象传给 `fromSync()` 时，会调用此方法取得实际数据。它必须同步返回字符串、`Uint8Array` 或 `Iterable` 等流式值，不能返回 Promise。[`from()`][] 会以 `TypeError` 拒绝该方法返回的 Promise，包括对嵌套值及变换输出的转换。异步转换对象请使用 `Stream.toAsyncStreamable`。

```mjs
import { fromSync, textSync } from 'node:stream/iter';

class Greeting {
  #name;

  constructor(name) {
    this.#name = name;
  }

  [Symbol.for('Stream.toStreamable')]() {
    return `hello ${this.#name}`;
  }
}

const stream = fromSync(new Greeting('world'));
console.log(textSync(stream)); // 'hello world'
```

```cjs
const { fromSync, textSync } = require('node:stream/iter');

class Greeting {
  #name;

  constructor(name) {
    this.#name = name;
  }

  [Symbol.for('Stream.toStreamable')]() {
    return `hello ${this.#name}`;
  }
}

const stream = fromSync(new Greeting('world'));
console.log(textSync(stream)); // 'hello world'
```

[Byte streams]: #byte-streams
[Iterable Streams API]: https://iter-streams.proposal.wintertc.org/
[`--experimental-stream-iter`]: cli.md#--experimental-stream-iter
[`Broadcast.from()`]: #broadcastfrominput-options
[`Buffer.from()`]: buffer.md#static-method-bufferfromstring-encoding
[`Share.from()`]: #static-method-sharefrominput-options
[`SyncShare.fromSync()`]: #static-method-syncsharefromsyncinput-options
[`array()`]: #arraysource-options
[`arrayBuffer()`]: #arraybuffersource-options
[`broadcast()`]: #broadcastoptions
[`broadcast.cancel()`]: #broadcastcancelreason
[`broadcast.push()`]: #broadcastpushtransforms-options
[`bytes()`]: #bytessource-options
[`channel.abort()`]: #channelabortreason
[`dump()`]: #drainsource-options
[`duplex()`]: #duplexoptions
[`filehandle.writer()`]: fs.md#filehandlewriteroptions
[`from()`]: #frominput
[`fromReadable()`]: #fromreadablereadable
[`fromSync()`]: #fromsyncinput
[`fromWritable()`]: #fromwritablewritable-options
[`node:zlib/iter`]: zlib.md#iterable-compression
[`ondrain()`]: #ondraindrainable
[`pipeTo()`]: #pipetosource-transforms-writer-options
[`pipeToSync()`]: #pipetosyncsource-transforms-writer-options
[`pull()`]: #pullsource-transforms-options
[`pullSync()`]: #pullsyncsource-transforms
[`push()`]: #pushtransforms-options
[`share()`]: #sharesource-options
[`share.pull()`]: #sharepulltransforms-options
[`stream.Readable`]: stream.md#class-streamreadable
[`stream.Writable`]: #class-streamwritable
[`stream.writer`]: quic.md#streamwriter
[`tap()`]: #tapcallback
[`text()`]: #textsource-options
[`toAsyncStreamable`]: #streamtoasyncstreamable
[`toReadable()`]: #toreadablesource-options
[`toReadableSync()`]: #toreadablesyncsource-options
[`toWritable()`]: #towritablewriter
[`writer.end()`]: #writerendoptions
[`writer.signal`]: #writersignal
