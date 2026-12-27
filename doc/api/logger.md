# 日志记录器

<!--introduced_in=REPLACEME-->

> 稳定性：1.0 - 处于开发初期

<!-- source_link=lib/logger.js -->

`node:logger` 模块提供结构化日志接口。日志记录器组合日志事件，并将它们交给提供程序。提供程序负责过滤、编码、缓冲及输出。库可直接通过日志记录器记录事件，而应用决定日志由哪个提供程序处理。

此模块只能通过 `node:` 方案访问，且必须启用 [`--experimental-logger`][] 标志。

```mjs
import create from 'node:logger';

const logger = create({ name: 'example' });
logger.info('server started', { port: 3000 });
```

```cjs
const create = require('node:logger');

const logger = create({ name: 'example' });
logger.info('server started', { port: 3000 });
```

此模块导出 [`logger.create()`][] 函数，其他导出项作为该函数的属性提供。ES 模块也可逐一按名称导入。

该实现与 [`@nodejs/logger`][] 软件包共用，两者可以互操作。参见 [`logger.getDefaultProvider()`][]。

<a id="log-events"></a>

## 日志事件

提供程序接收具有以下属性的日志事件：

* `timestamp` {number} 自 Unix 纪元起经过的毫秒数。
* `level` {Object}
  * `name` {string} 级别名称。
  * `value` {number} 级别数值，值越大表示越严重。
* `name` {string|undefined} 日志记录器名称。
* `message` {any} 日志消息的值。
* `bindings` {Object} 与该记录器和各级父记录器关联的属性。
* `attributes` {Object} 为此事件提供的属性。

每次写日志时都会创建一个新的、未冻结的事件对象。`attributes` 是所提供事件属性的浅拷贝，也未冻结。内置级别和记录器的绑定属性在事件间共享，并且只进行浅冻结。若某个绑定属性的直接值是函数，`bindings` 会改用新的未冻结副本。消息值按原样保留，嵌套值也不克隆或冻结。[`AggregateProvider`][] 会将同一事件交给多个提供程序，因此各提供程序应将事件整体视为只读，并在异步保留或修改嵌套值之前复制它们。

若 `bindings` 或 `attributes` 的直接值是函数，日志记录器会在每个事件上调用该函数，并在事件中用其返回值替换原值。不调用嵌套的函数。

## `logger.getDefaultProvider()`

<!-- YAML
added: REPLACEME
-->

* 返回：{Object}

返回创建日志记录器时没有显式指定提供程序所使用的默认提供程序。未设置默认值时，首次调用此方法或创建记录器时会按需创建一个 [`ConsoleProvider`][]。后续记录器继续复用同一个默认提供程序。

默认提供程序在整个进程中共享。`node:logger` 与进程加载的每份 [`@nodejs/logger`][] 共用这个实例。应用无论用哪个模块配置提供程序，库都可以创建无需指定提供程序的记录器，并将日志写入应用配置的提供程序。使用不同副本中的提供程序类执行 `instanceof` 检查会失败。

## `logger.setDefaultProvider(provider)`

<!-- YAML
added: REPLACEME
-->

* `provider` {Object} 默认使用的提供程序。

设置创建日志记录器时未显式指定提供程序所用的默认提供程序。现有记录器继续使用各自的提供程序。

```cjs
const create = require('node:logger');

create.setDefaultProvider(new create.EventProvider());
const logger = create();
```

如果 `provider` 与当前默认值不同，进程会发出 [`'defaultLoggerProviderChanged'`][] 事件，传入 `provider` 和当前默认提供程序。应用可据此检测依赖项对默认提供程序的更改。如需阻止更改，可在事件处理中同步抛出错误，该错误会传播到调用 `setDefaultProvider()` 的代码。

在 `'defaultLoggerProviderChanged'` 事件的监听器中调用 `setDefaultProvider()` 会抛出 `ERR_INVALID_STATE` 错误。

<a id="event-defaultloggerproviderchanged"></a>

### 事件 `'defaultLoggerProviderChanged'`

<!-- YAML
added: REPLACEME
-->

* `provider` {Object} 新的默认日志提供程序。
* `defaultProvider` {Object|undefined} 事件发出时的默认日志提供程序。

使用不同于当前默认值的提供程序调用 [`logger.setDefaultProvider()`][] 时，会在 `process` 上同步触发。

```cjs
process.on('defaultLoggerProviderChanged', (provider, defaultProvider) => {
  throw new Error('The default logger provider is managed by the application');
});
```

## `logger.create([provider][, options])`

<!-- YAML
added: REPLACEME
-->

* `provider` {Object} 接收日志事件的提供程序。**默认值：** [`logger.getDefaultProvider()`][] 的返回值。
* `options` {对象}
  * `name` {string} 日志记录器名称。
  * `bindings` {Object} 包含在记录器发出的每个事件中的属性。**默认值：** `{}`。
* 返回：{Logger}

创建日志记录器。如果第一个参数不符合提供程序约定，则将其作为 `options`。

```cjs
const { create, EventProvider } = require('node:logger');

const defaultLogger = create();

const provider = new EventProvider();
provider.on('log', (event) => {
  // Handle the structured event.
});
const eventLogger = create(provider, {
  name: 'api',
  bindings: { service: 'users' },
});
```

## 提供程序约定

提供程序是具有同步 `log(event, context)` 方法的对象，还可以实现 `isEnabled(level, context)` 以跳过不必构建的事件：

```cjs
class CustomProvider {
  isEnabled(level, context) {
    return level.value >= 30;
  }

  log(event, context) {
    // Handle the structured event.
  }
}
```

传给 `isEnabled()` 的 `level` 是级别描述符，内置级别的描述符会被冻结。记录器的每个事件都会向两个方法传入同一个 `context`，其中包含记录器的 `name` 和 `bindings`。提供程序不应修改它。只有明确返回 `false` 才会禁用事件。不实现 `isEnabled()` 的提供程序接收所有事件。

提供程序方法在日志调用中同步运行，异常会传给调用方。若提供程序执行异步工作，必须先同步加入队列或复制事件。若要序列化 `message`，须在同步调用中完成，或同步复制 `message` 后再序列化副本。

## 类 `Logger`

<!-- YAML
added: REPLACEME
-->

### `new Logger([provider][, options])`

<!-- YAML
added: REPLACEME
-->

* `provider` {Object} 接收日志事件的提供程序。**默认值：** [`logger.getDefaultProvider()`][] 的返回值。
* `options` {对象}
  * `name` {string} 日志记录器名称。
  * `bindings` {Object} 包含在记录器发出的每个事件中的属性。

等价于 [`logger.create()`][]。

### `logger.provider`

<!-- YAML
added: REPLACEME
-->

* {Object}

记录器所使用的提供程序。此属性只读。

### `logger.name`

<!-- YAML
added: REPLACEME
-->

* {string|undefined}

日志记录器名称。

### `logger.bindings`

<!-- YAML
added: REPLACEME
-->

* {Object}

与记录器关联的浅冻结绑定属性。

### `logger.trace(message[, attributes])`

### `logger.debug(message[, attributes])`

### `logger.info(message[, attributes])`

### `logger.warn(message[, attributes])`

### `logger.error(message[, attributes])`

### `logger.fatal(message[, attributes])`

<!-- YAML
added: REPLACEME
-->

* `message` {any} 日志消息的值。
* `attributes` {Object} 与当前事件关联的属性。**默认值：** `{}`。

按对应级别创建结构化事件，如果提供程序启用了该级别，则交给提供程序。

当提供程序是 [`ConsoleProvider`][]、[`EventProvider`][] 或仅包含这两类与未实现 `isEnabled()` 的提供程序的 [`AggregateProvider`][] 时，创建记录器或提供程序的 `level` 改变时会重新确定这些方法。对于禁用级别，相应方法会指向共享的空操作函数，调用时不会查询提供程序。JavaScript 引擎通常可以完全消除这类调用，因此禁用级别的方法也不会验证接收者或参数。对于其他提供程序，包括覆盖了 `isEnabled()` 的提供程序，每次调用都会检查 `isEnabled()`。

```cjs
const { ConsoleProvider, create } = require('node:logger');

const provider = new ConsoleProvider({ level: 'info' });
const logger = create(provider);
logger.debug('not logged'); // No-op.
provider.level = 'debug';
logger.debug('logged');
```

```cjs
logger.info('request completed', {
  method: 'GET',
  statusCode: 200,
});
```

### `logger.log(level, message[, attributes])`

<!-- YAML
added: REPLACEME
-->

* `level` {string|Object} 内置级别名称，或包含 `name`（{string}）与整数 `value`（{number}）的对象。
* `message` {any} 日志消息的值。
* `attributes` {Object} 与当前事件关联的属性。**默认值：** `{}`。

创建指定内置级别或自定义级别的事件。

```cjs
logger.log({ name: 'notice', value: 35 }, 'configuration reloaded');
```

### `logger.isEnabled(level)`

<!-- YAML
added: REPLACEME
-->

* `level` {string|Object} 内置级别名称或自定义级别描述符。
* 返回：{boolean}

返回提供程序是否为此记录器启用了该级别。

### `logger.child(bindings[, options])`

<!-- YAML
added: REPLACEME
-->

* `bindings` {Object} 新增的绑定属性。
* `options` {对象}
  * `name` {string} 子记录器的名称。**默认值：** 父记录器名称。
* 返回：{Logger}

创建使用同一提供程序的子记录器，并在父记录器绑定属性的基础上添加属性。子记录器的同名绑定属性会覆盖父记录器的值。

<a id="class-aggregateprovider"></a>

## 类 `AggregateProvider`

<!-- YAML
added: REPLACEME
-->

`AggregateProvider` 将日志事件传递给固定列表中的提供程序，只要至少一个提供程序启用了该事件，就会启用该事件。在投递前会再次检查各提供程序的 `isEnabled()`，返回 `false` 的提供程序不会收到事件。提供程序按列表顺序调用，异常会立即传播，后续提供程序不会再被调用。

### `new AggregateProvider(providers)`

<!-- YAML
added: REPLACEME
-->

* `providers` {Object\[]} 用于接收日志事件的提供程序。

数组可以为空。构造时会复制并验证提供程序列表。支持重复提供程序和嵌套的聚合提供程序。

### `aggregateProvider.providers`

<!-- YAML
added: REPLACEME
-->

* {Object\[]}

冻结后的提供程序列表。列表中的提供程序对象本身未被冻结。

<a id="class-consoleprovider"></a>

## 类 `ConsoleProvider`

<!-- YAML
added: REPLACEME
-->

`ConsoleProvider` 将每个事件序列化并加换行后写入标准输出或标准错误。默认以 JSON 格式序列化。

### `new ConsoleProvider([options])`

<!-- YAML
added: REPLACEME
-->

* `options` {对象}
  * `destination` {string} 可为 `'stdout'` 或 `'stderr'`。**默认值：** `'stdout'`。
  * `flatten` {boolean} 是否将绑定属性和事件属性复制到序列化记录的顶层。**默认值：** `false`。
  * `level` {string|Object} 启用的最低日志级别。**默认值：** `'info'`。
  * `maxLength` {number} 最多缓冲的字符数。加入下一条记录会超限时，先写出缓冲区。单条记录超过 `maxLength` 时会丢弃该记录。**默认值：** `0`，即不限制。
  * `minLength` {number} 大于 `0` 时，会积攒记录直到达到指定的字符数，不会在每轮事件循环结束时写出。必须小于 1 MiB。**默认值：** `0`。
  * `periodicFlush` {number} 定期写出缓冲记录的间隔，以毫秒为单位。适合与 `minLength` 配合使用。**默认值：** `0`，即不定期写出。
  * `pid` {boolean} 是否在序列化记录的顶层添加 `pid` 属性，记录进程 ID。**默认值：** `false`。
  * `serializer` {Function} 接收日志记录并返回字符串的函数。**默认值：** JSON 序列化器。
  * `sync` {boolean} 是否在记录生成后立即写出。**默认值：** `false`。

`flatten` 为 `true` 时，先将绑定属性复制到顶层记录，再复制事件属性，因此事件属性覆盖同名绑定属性。级别描述符会输出为数字类型的 `level` 和字符串类型的 `levelName`。事件的 `level`、`levelName`、`message`、`name`、`timestamp` 以及启用后添加的 `pid` 都优先于前两类属性。原有的 `bindings` 和 `attributes` 容器不包含在记录中。

默认序列化器遵循 [`JSON.stringify()`][] 的语义，包括调用 `toJSON()` 方法，并有以下扩展：

* `BigInt` 值会序列化为十进制字符串。
* `Error` 对象包含 `name`、`message` 和 `stack`，以及存在的 `code`、`cause`、`errors` 和可枚举属性。
* 循环引用会序列化为字符串 `'[Circular]'`。

[`JSON.stringify()`][] 通常省略的对象属性值，例如 `undefined`、函数和 Symbol，序列化时仍会被省略。

若希望诊断输出采用 JavaScript 风格而不是 JSON，可使用 [`util.inspect()`][]：

```cjs
const { ConsoleProvider, create } = require('node:logger');
const { inspect } = require('node:util');

const logger = create(new ConsoleProvider({ serializer: inspect }));
logger.info('started', { processId: 1n });
```

### 写入记录

记录先缓冲，在以下情况下会作为单批同步写出：

* 默认在当前轮事件循环结束时写出，或在缓冲记录达到 32 KiB 后立即写出。
* 启用 `sync` 时，每条记录生成后立即写出。
* 设置 `minLength` 时，在缓冲字符达到相应数量，或达到 `periodicFlush` 的刷新间隔时写出。
* 调用 [`consoleProvider.flush()`][] 或 [`consoleProvider.flushSync()`][] 时写出。
* 当进程或 Worker 线程退出时写出，包括调用 `process.exit()` 退出。`'exit'` 监听器记录的日志会立即写出。

写入是同步的。如果目标暂时无法接收数据，例如管道的读取方较慢导致管道已满，写入会阻塞线程。记录只在当前线程中写入，不会因为目标缓慢而丢弃。

通过 [`worker.terminate()`][] 停止 Worker 时，仍在缓冲区内的记录会丢失。

#### Worker 线程

每个线程拥有自己的默认提供程序和 `ConsoleProvider` 实例。来自不同线程的记录都不会交错写出，无论记录大小，也无论标准输出或标准错误指向哪里。在没有协调的情况下，操作系统只保证小块写入管道时不会交错（Linux 至多 4,096 字节，macOS 至多 512 字节）。如果一条记录被拆开多次写入，其内容可能被破坏。

在主线程中加载 `node:logger` 时，会创建一把与随后创建的所有 Worker（包括嵌套 Worker）共享的锁。各线程直接向标准输出或标准错误批量写入时持有它。**为获得最佳性能，请在主线程创建 Worker 之前加载 `node:logger`**，即便主线程本身无需记录日志：

```cjs
require('node:logger');
const { Worker } = require('node:worker_threads');

new Worker('./worker.js');
```

提前创建的 Worker 和它们创建的后代 Worker 会通过各自的 `process.stdout` 和 `process.stderr` 写入，由 Node.js 转发到主线程。此方式较慢，即使开启 `sync` 也会异步写出，通过 [`worker.terminate()`][] 停止 Worker 时，仍在转发的记录会丢失。在主线程中，批量记录会排在 `process.stdout` 或 `process.stderr` 已等待写入的数据之后，例如其他转发的输出或 `console.log()` 的输出。

这把锁同时涵盖标准输出和标准错误，会与所有使用相同锁版本的 [`@nodejs/logger`][] 副本共享。其他线程中直接使用文件描述符的写入方式不会参与协调。若线程在持有锁时停止，例如调用 [`worker.terminate()`][] 使其终止，其他线程会在 2 秒后接管锁。

### `consoleProvider.destination`

<!-- YAML
added: REPLACEME
-->

* {string}

当前配置的输出目标。

### `consoleProvider.flatten`

<!-- YAML
added: REPLACEME
-->

* {boolean}

是否将绑定属性和事件属性展开到序列化记录的顶层。

### `consoleProvider.level`

<!-- YAML
added: REPLACEME
-->

* {Object}

最低级别描述符。可设置为内置级别名称或自定义级别描述符，以更新最低级别。

### `consoleProvider.pid`

<!-- YAML
added: REPLACEME
-->

* {boolean}

序列化记录是否包含进程 ID。

### `consoleProvider.serializer`

<!-- YAML
added: REPLACEME
-->

* {Function}

当前配置的序列化器。

### `consoleProvider.stream`

<!-- YAML
added: REPLACEME
-->

* {fs.Utf8Stream}

同步模式下使用的底层 [`fs.Utf8Stream`][]。其 `'drop'` 事件会报告因 `maxLength` 限制而丢弃的记录，`'error'` 事件会报告写入错误。`sync` 为真时同步报告写入错误，否则异步报告。无法写入的记录会被丢弃。直接向该流写入的内容不会经过提供程序的批处理和标准输入输出锁。

### `consoleProvider.flush([callback])`

<!-- YAML
added: REPLACEME
-->

* `callback` {Function} 将缓冲记录写出后调用，参数为 `null` 或写入错误。

同步写出缓冲记录，然后异步调用 `callback`。如果未提供 `callback`，则通过 [`consoleProvider.stream`][] 的 `'error'` 事件报告写入错误。

### `consoleProvider.flushSync()`

<!-- YAML
added: REPLACEME
-->

同步写出缓冲记录。写入失败时会抛出错误。

<a id="class-eventprovider"></a>

## 类 `EventProvider`

<!-- YAML
added: REPLACEME
-->

* 继承：{EventEmitter}

`EventProvider` 对每个已启用的日志事件，先检查是否有事件名称与该级别名称完全一致的监听器。如果有，使用该级别名称发出事件，否则发出 `'log'` 事件。根据级别名称而非数值选择事件。提供程序不缓冲日志事件，因此没有匹配监听器或回退监听器时，事件会被丢弃。

### `new EventProvider([options])`

<!-- YAML
added: REPLACEME
-->

* `options` {对象}
  * `level` {string|Object} 启用的最低级别。**默认值：** `'trace'`。

### 事件 `'<level name>'`

<!-- YAML
added: REPLACEME
-->

* `event` {Object} 结构化日志事件。

在提供程序具有与级别名称完全匹配的监听器时同步触发。此事件优先于 `'log'`。

```mjs
import { create, EventProvider } from 'node:logger';

const ep = new EventProvider();

ep.on('warn', (event) => {
  // Receives all warn logs
});

ep.on('log', (event) => {
  // Receives all other logs
});

const logger = create(ep);
logger.warn('warning!');
logger.info('info!');
```

### 事件 `'log'`

<!-- YAML
added: REPLACEME
-->

* `event` {Object} 结构化日志事件。

提供程序没有该事件级别名称对应的监听器时同步触发。

### `eventProvider.level`

<!-- YAML
added: REPLACEME
-->

* {Object}

最低级别描述符。可设置为内置级别名称或自定义级别描述符，以更新最低级别。

## 诊断通道

在日志事件发送给提供程序期间，如果通道有订阅者，每个已启用的事件都会通过 `nodejs:logger:log` [`TracingChannel`][] 进行跟踪。应用性能监控（APM）等工具只需订阅，无需修改应用对日志记录器或提供程序的配置。底层通道包括：

* `tracing:nodejs:logger:log:start`。在调用提供程序的 `log()` 方法前发布。
* `tracing:nodejs:logger:log:end`。在提供程序的 `log()` 方法返回或抛出异常后发布。
* `tracing:nodejs:logger:log:error`。如果提供程序的 `log()` 方法抛出异常，将先于 `end` 发布。

发布到各通道的消息为具有以下属性的对象：

* `event` {Object} 传给提供程序的[日志事件][log event]原对象。
* `context` {Object} 传给提供程序的上下文，包含记录器的 `name` 和 `bindings`。
* `error` {any} 提供程序的 `log()` 方法抛出异常时设置。
* `result` {any} 设为提供程序的 `log()` 方法的返回值。

同一事件向各通道发布时共享消息对象。`start` 的订阅者可在提供程序接收前对事件进行处理，例如脱敏，`end` 的订阅者可在结束后恢复事件。如果通道有订阅者，`event.attributes` 总是一个新的可变对象，即使没有传入任何属性。`event.bindings` 可能是记录器共用的冻结绑定属性对象，如需更改，请替换该对象：

```cjs
const { tracingChannel } = require('node:diagnostics_channel');

const original = new WeakMap();
tracingChannel('nodejs:logger:log').subscribe({
  start(message) {
    const { event } = message;
    event.attributes.traceId = getCurrentTraceId();
    original.set(message, event.bindings);
    event.bindings = { ...event.bindings, service: 'checkout' };
  },
  end(message) {
    message.event.bindings = original.get(message);
  },
  asyncStart() {},
  asyncEnd() {},
  error() {},
});
```

使用 [`channel.bindStore()`][] 绑定到 `start` 通道的存储区，在提供程序运行时处于活动状态。

只有提供程序启用的事件才会发布。禁用级别不会构造事件，因此也不会传到通道。

## `logger.levels`

<!-- YAML
added: REPLACEME
-->

* {Object}

内置级别的不可变描述符：

| 名称 | 值 |
| ------- | ----: |
| `trace` |    10 |
| `debug` |    20 |
| `info`  |    30 |
| `warn`  |    40 |
| `error` |    50 |
| `fatal` |    60 |

[`'defaultLoggerProviderChanged'`]: #event-defaultloggerproviderchanged
[`--experimental-logger`]: cli.md#--experimental-logger
[`@nodejs/logger`]: https://github.com/nodejs/logger
[`AggregateProvider`]: #class-aggregateprovider
[`ConsoleProvider`]: #class-consoleprovider
[`EventProvider`]: #class-eventprovider
[`JSON.stringify()`]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/stringify
[`TracingChannel`]: diagnostics_channel.md#class-tracingchannel
[`channel.bindStore()`]: diagnostics_channel.md#channelbindstorestore-transform
[`consoleProvider.flush()`]: #consoleproviderflushcallback
[`consoleProvider.flushSync()`]: #consoleproviderflushsync
[`consoleProvider.stream`]: #consoleproviderstream
[`fs.Utf8Stream`]: fs.md#class-fsutf8stream
[`logger.create()`]: #loggercreateprovider-options
[`logger.getDefaultProvider()`]: #loggergetdefaultprovider
[`logger.setDefaultProvider()`]: #loggersetdefaultproviderprovider
[`util.inspect()`]: util.md#utilinspectobject-options
[`worker.terminate()`]: worker_threads.md#workerterminate
[log event]: #log-events
