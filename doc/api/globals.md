# 全局对象

<!--introduced_in=v0.10.0-->

<!-- type=misc -->

> 稳定性：2 - 稳定

这些对象在所有模块中均可用。

以下变量可能看起来是全局的，但实际上不是。它们仅存在于 [CommonJS 模块][] 的作用域中：

* [`__dirname`][]
* [`__filename`][]
* [`exports`][]
* [`module`][]
* [`require()`][]

此处列出的对象是 Node.js 特有的。还有 [内置对象][] 是 JavaScript 语言本身的一部分，它们也是全局可访问的。

## `__dirname`

此变量可能看起来是全局的，但实际上不是。参见 [`__dirname`][]。

## `__filename`

此变量可能看起来是全局的，但实际上不是。参见 [`__filename`][]。

## 类：`AbortController`

<!-- YAML
added:
  - v15.0.0
  - v14.17.0
changes:
  - version: v15.4.0
    pr-url: https://github.com/nodejs/node/pull/35949
    description: 不再处于实验阶段。
-->

一个用于在选定的基于 `Promise` 的 API 中信号取消的工具类。该 API 基于 Web API {AbortController}。

```js
const ac = new AbortController();

ac.signal.addEventListener('abort', () => console.log('已中止!'),
                           { once: true });

ac.abort();

console.log(ac.signal.aborted);  // 打印 true
```

### `abortController.abort([reason])`

<!-- YAML
added:
  - v15.0.0
  - v14.17.0
changes:
  - version:
      - v17.2.0
      - v16.14.0
    pr-url: https://github.com/nodejs/node/pull/40807
    description: 新增了可选的 reason 参数。
-->

* `reason` {any} 一个可选的原因，可在 `AbortSignal` 的 `reason` 属性上检索。

触发中止信号，导致 `abortController.signal` 发出 `'abort'` 事件。

### `abortController.signal`

<!-- YAML
added:
  - v15.0.0
  - v14.17.0
-->

* 类型：{AbortSignal}。

## 类：`AbortSignal`

<!-- YAML
added:
  - v15.0.0
  - v14.17.0
-->

* 继承自：{EventTarget}

`AbortSignal` 用于在调用 `abortController.abort()` 方法时通知观察者。

### 静态方法：`AbortSignal.abort([reason])`

<!-- YAML
added: v15.12.0
  - v14.17.0
changes:
  - version:
      - v17.2.0
      - v16.14.0
    pr-url: https://github.com/nodejs/node/pull/40807
    description: 新增了可选的 reason 参数。
-->

* `reason` {any}
* 返回：{AbortSignal}

返回一个新的已中止的 `AbortSignal`。

### 静态方法：`AbortSignal.timeout(delay)`

<!-- YAML
added:
  - v17.3.0
  - v16.14.0
-->

* `delay` {number} 触发 AbortSignal 之前等待的毫秒数。

返回一个新的 `AbortSignal`，它将在 `delay` 毫秒后中止。

### 静态方法：`AbortSignal.any(signals)`

<!-- YAML
added:
  - v20.3.0
  - v18.17.0
changes:
  - version: REPLACEME
    pr-url: https://github.com/nodejs/node/pull/67920
    description: Objects that implement `aborted`, `reason`,
                 `addEventListener()` and `removeEventListener()` like an
                 `AbortSignal`, such as `AbortSignal` polyfills, are accepted.
-->

* `signals` {Iterable} 用于组合出新的 {AbortSignal} 的 {AbortSignal} 可迭代对象。

返回一个新的 `AbortSignal`，如果任何提供的信号被中止，它也将被中止。其 [`abortSignal.reason`][] 将设置为导致其被中止的任一 `signals`。

`signals` 也可包含未继承 `AbortSignal` 但实现了其 `aborted` 和 `reason` 属性及 `addEventListener()`、`removeEventListener()` 方法的对象，例如 `AbortSignal` 的 polyfill。Node.js 会对这些对象设置 `'abort'` 事件监听器。当返回的信号中止或被垃圾回收后，监听器会移除。

### 事件：`'abort'`

<!-- YAML
added:
  - v15.0.0
  - v14.17.0
-->

当调用 `abortController.abort()` 方法时，会发出 `'abort'` 事件。回调被调用时传入单个对象参数，该对象具有单个 `type` 属性，设置为 `'abort'`：

```js
const ac = new AbortController();

// 使用 onabort 属性...
ac.signal.onabort = () => console.log('aborted!');

// 或使用 EventTarget API...
ac.signal.addEventListener('abort', (event) => {
  console.log(event.type);  // 打印 'abort'
}, { once: true });

ac.abort();
```

关联 `AbortSignal` 的 `AbortController` 只会触发一次 `'abort'` 事件。我们建议代码在添加 `'abort'` 事件监听器之前检查 `abortSignal.aborted` 属性是否为 `false`。

附加到 `AbortSignal` 的任何事件监听器都应使用 `{ once: true }` 选项（或者，如果使用 `EventEmitter` API 附加监听器，请使用 `once()` 方法），以确保一旦 `'abort'` 事件被处理，事件监听器即被移除。否则可能导致内存泄漏。

### `abortSignal.aborted`

<!-- YAML
added:
  - v15.0.0
  - v14.17.0
-->

* 类型：{boolean}

在 `AbortController` 被中止后为 true。

### `abortSignal.onabort`

<!-- YAML
added:
  - v15.0.0
  - v14.17.0
-->

* 类型：{Function}

一个可选的回调函数，可由用户代码设置，以便在调用 `abortController.abort()` 函数时收到通知。

### `abortSignal.reason`

<!-- YAML
added:
  - v17.2.0
  - v16.14.0
-->

* 类型：{any}

在触发 `AbortSignal` 时指定的可选原因。

```js
const ac = new AbortController();
ac.abort(new Error('boom!'));
console.log(ac.signal.reason);  // 错误：boom!
```

### `abortSignal.throwIfAborted()`

<!-- YAML
added:
  - v17.3.0
  - v16.17.0
-->

如果 `abortSignal.aborted` 为 `true`，则抛出 `abortSignal.reason`。

## `atob(data)`

<!-- YAML
added: v16.0.0
-->

> 稳定性：3 - 遗留。请改用 `Buffer.from(data, 'base64')`。

[`buffer.atob()`][] 的全局别名。

提供了一个自动迁移工具 ([来源](https://github.com/nodejs/userland-migrations/tree/main/recipes/buffer-atob-btoa))：

```bash
npx codemod@latest @nodejs/buffer-atob-btoa
```

## 类：`Blob`

<!-- YAML
added: v18.0.0
-->

参见 {Blob}。

## 类：`BroadcastChannel`

<!-- YAML
added: v18.0.0
-->

参见 {BroadcastChannel}。

## `btoa(data)`

<!-- YAML
added: v16.0.0
-->

> 稳定性：3 - 遗留。请改用 `buf.toString('base64')`。

[`buffer.btoa()`][] 的全局别名。

提供了一个自动迁移工具 ([来源](https://github.com/nodejs/userland-migrations/tree/main/recipes/buffer-atob-btoa))：

```bash
npx codemod@latest @nodejs/buffer-atob-btoa
```

## 类：`Buffer`

<!-- YAML
added: v0.1.103
-->

* 类型：{Function}

用于处理二进制数据。参见 [buffer 部分][]。

## 类：`ByteLengthQueuingStrategy`

<!-- YAML
added: v18.0.0
changes:
 - version:
    - v23.11.0
    - v22.15.0
   pr-url: https://github.com/nodejs/node/pull/57510
   description: 标记 API 为稳定。
-->

[`ByteLengthQueuingStrategy`][] 的与浏览器兼容的实现。

## `clearImmediate(immediateObject)`

<!-- YAML
added: v0.9.1
-->

[`clearImmediate`][] 在 [计时器][] 部分中描述。

## `clearInterval(intervalObject)`

<!-- YAML
added: v0.0.1
-->

[`clearInterval`][] 在 [计时器][] 部分中描述。

## `clearTimeout(timeoutObject)`

<!-- YAML
added: v0.0.1
-->

[`clearTimeout`][] 在 [计时器][] 部分中描述。

## 类：`CloseEvent`

<!-- YAML
added: v23.0.0
changes:
  - version: v27.0.0-alpha.0.0.0
    pr-url: https://github.com/nodejs/node/pull/65284
    description: 不再可通过 `--no-experimental-websocket` CLI 标志禁用。
-->

与浏览器兼容的 {CloseEvent} 实现。

## 类：`CompressionStream`

<!-- YAML
added: v18.0.0
changes:
 - version:
   - v24.7.0
   - v22.20.0
   pr-url: https://github.com/nodejs/node/pull/59464
   description: "format 现在接受 `brotli` 值。"
 - version:
    - v23.11.0
    - v22.15.0
   pr-url: https://github.com/nodejs/node/pull/57510
   description: 标记 API 为稳定。
-->

[`CompressionStream`][] 的与浏览器兼容的实现。

## `console`

<!-- YAML
added: v0.1.100
-->

* 类型：{Object}

用于打印到 stdout 和 stderr。参见 [`console`][] 部分。

## 类：`CountQueuingStrategy`

<!-- YAML
added: v18.0.0
changes:
 - version:
    - v23.11.0
    - v22.15.0
   pr-url: https://github.com/nodejs/node/pull/57510
   description: 标记 API 为稳定。
-->

[`CountQueuingStrategy`][] 的与浏览器兼容的实现。

## 类：`Crypto`

<!-- YAML
added:
  - v17.6.0
  - v16.15.0
changes:
  - version: v23.0.0
    pr-url: https://github.com/nodejs/node/pull/52564
    description: 不再处于实验阶段。
  - version: v19.0.0
    pr-url: https://github.com/nodejs/node/pull/42083
    description: "不再受 `--experimental-global-webcrypto` CLI 标志限制。"
-->

{Crypto} 的与浏览器兼容的实现。仅当编译 Node.js 二进制文件时包含对 `node:crypto` 模块的支持，此全局对象才可用。

## `crypto`

<!-- YAML
added:
  - v17.6.0
  - v16.15.0
changes:
  - version: v23.0.0
    pr-url: https://github.com/nodejs/node/pull/52564
    description: 不再处于实验阶段。
  - version: v19.0.0
    pr-url: https://github.com/nodejs/node/pull/42083
    description: "不再受 `--experimental-global-webcrypto` CLI 标志限制。"
-->

[Web Crypto API][] 的与浏览器兼容的实现。

## 类：`CryptoKey`

<!-- YAML
added:
  - v17.6.0
  - v16.15.0
changes:
  - version: v23.0.0
    pr-url: https://github.com/nodejs/node/pull/52564
    description: 不再处于实验阶段。
  - version: v19.0.0
    pr-url: https://github.com/nodejs/node/pull/42083
    description: "不再受 `--experimental-global-webcrypto` CLI 标志限制。"
-->

{CryptoKey} 的与浏览器兼容的实现。仅当编译 Node.js 二进制文件时包含对 `node:crypto` 模块的支持，此全局对象才可用。

## 类：`CustomEvent`

<!-- YAML
added:
  - v18.7.0
  - v16.17.0
changes:
  - version: v23.0.0
    pr-url: https://github.com/nodejs/node/pull/52723
    description: 不再处于实验阶段。
  - version:
    - v22.1.0
    - v20.13.0
    pr-url: https://github.com/nodejs/node/pull/52618
    description: CustomEvent 现在已稳定。
  - version: v19.0.0
    pr-url: https://github.com/nodejs/node/pull/44860
    description: "不再受 `--experimental-global-customevent` CLI 标志限制。"
-->

与浏览器兼容的 {CustomEvent} 实现。

## 类：`DecompressionStream`

<!-- YAML
added: v18.0.0
changes:
  - version:
    - v24.7.0
    - v22.20.0
    pr-url: https://github.com/nodejs/node/pull/59464
    description: "format 现在接受 `brotli` 值。"
  - version:
    - v23.11.0
    - v22.15.0
    pr-url: https://github.com/nodejs/node/pull/57510
    description: 标记 API 为稳定。
-->

[`DecompressionStream`][] 的与浏览器兼容的实现。

## 类：`DOMException`

<!-- YAML
added: v17.0.0
-->

WHATWG {DOMException} 类。

## `ErrorEvent`

<!-- YAML
added: v25.0.0
-->

{ErrorEvent} 的与浏览器兼容的实现。

## 类：`Event`

<!-- YAML
added: v15.0.0
changes:
  - version: v15.4.0
    pr-url: https://github.com/nodejs/node/pull/35949
    description: 不再是实验性的。
-->

与浏览器兼容的 `Event` 类实现。有关更多详细信息，请参阅
[`EventTarget` 和 `Event` API][]。

## 类：`EventSource`

<!-- YAML
added:
  - v22.3.0
  - v20.18.0
-->

> 稳定性：1 - 实验性。使用 [`--experimental-eventsource`][]
> CLI 标志启用此 API。

与浏览器兼容的 {EventSource} 实现。

## 类：`EventTarget`

<!-- YAML
added: v15.0.0
changes:
  - version: v15.4.0
    pr-url: https://github.com/nodejs/node/pull/35949
    description: 不再是实验性的。
-->

与浏览器兼容的 `EventTarget` 类实现。有关更多详细信息，请参阅
[`EventTarget` 和 `Event` API][]。

## `exports`

此变量可能看起来是全局的，但并不是。请参阅 [`exports`][]。

## `fetch`

<!-- YAML
added:
  - v17.5.0
  - v16.15.0
changes:
  - version:
    - v21.0.0
    pr-url: https://github.com/nodejs/node/pull/45684
    description: 不再是实验性的。
  - version: v18.0.0
    pr-url: https://github.com/nodejs/node/pull/41811
    description: "不再位于 `--experimental-fetch` CLI 标志之后。"
-->

与浏览器兼容的 [`fetch()`][] 函数实现。

```mjs
const res = await fetch('https://nodejs.org/api/documentation.json');
if (res.ok) {
  const data = await res.json();
  console.log(data);
}
```

该实现基于 [undici](https://undici.nodejs.org)，这是一个专为 Node.js 从头编写的 HTTP/1.1 客户端。你可以通过读取 `process.versions.undici` 属性来确定你的 Node.js 进程中捆绑了哪个版本的 `undici`。

### 自定义 dispatcher

你可以在 `fetch` 的选项对象中传入自定义 dispatcher，以使用它来调度请求。
该 dispatcher 必须与 `undici` 的
[`Dispatcher` 类](https://undici.nodejs.org/api/Dispatcher)兼容。

```js
fetch(url, { dispatcher: new MyAgent() });
```

可以通过安装 `undici` 并使用
`setGlobalDispatcher()` 方法来更改 Node.js 中的全局 dispatcher。调用此方法将影响 `undici` 和
Node.js 两者。

```mjs
import { setGlobalDispatcher } from 'undici';
setGlobalDispatcher(new MyAgent());
```

### 相关类

以下全局变量可与 `fetch` 一起使用：

* [`FormData`][]
* [`Headers`][]
* [`Request`][]
* [`Response`][]

## 类：`File`

<!-- YAML
added: v20.0.0
-->

请参阅 {File}。

## 类 `FileReader`

<!-- YAML
added: REPLACEME
-->

> 稳定性：1.1 - 积极开发中。通过 [`--experimental-fileapi`][] 命令行标志启用该 API。

[File API][] 定义的 {FileReader} 实现。`readAsArrayBuffer()`、`readAsBinaryString()`、`readAsText()` 和 `readAsDataURL()` 异步读取 {Blob}，并通过 `loadstart`、`progress`、`load`、`abort`、`error` 与 `loadend` 事件报告结果。`readyState` 可以是 `FileReader.EMPTY`（`0`）、`FileReader.LOADING`（`1`）或 `FileReader.DONE`（`2`）。

`FileReader` 和 `FileReaderSync` 独立于 [`node:fs`][] 和 [`node:vfs`][]。它们只读取 {Blob} 和 {File}，不接受路径、文件描述符或 {FileHandle}。{File} 与磁盘上的文件无关。要使用这些 API 读取文件，先通过 [`fs.openAsBlob()`][] 创建文件支持的 {Blob}。也可直接使用 [`fsPromises.readFile()`][] 读取文件。

```js
const { openAsBlob } = require('node:fs');

(async () => {
  const blob = await openAsBlob(__filename);
  const reader = new FileReader();
  reader.onload = () => console.log(reader.result.length);
  reader.readAsText(blob);
})();
```

`readAsDataURL()` 生成 base64 编码的 `data:` URL。Blob 的类型为空字符串时，URL 不包含媒体类型（`data:;base64,...`）。Chrome 和 Firefox 在此情形下使用 `application/octet-stream`。媒体类型中的 `#`、`?`、`%`、`,` 和空白会进行百分号编码，确保结果仍是一个 URL，可由 [`fetch()`][] 读取为 Blob 的字节。

`readAsText()` 遵循 {TextDecoder} 对所选编码的处理，包括 ICU 要求。如果输入非空，编码标准映射到替换编码的标签（如 `'iso-2022-kr'`）会解码成 U+FFFD。

```js
const reader = new FileReader();
reader.addEventListener('load', () => {
  console.log(reader.result); // Prints: hello
});
reader.readAsText(new Blob(['hello']));
```

## 类 `FileReaderSync`

<!-- YAML
added: REPLACEME
-->

> 稳定性：1.1 - 积极开发中。通过 [`--experimental-fileapi`][] 命令行标志启用该 API。

[File API][] 定义的 {FileReaderSync} 实现。File API 只在专用和共享 Worker 中公开该类。启用此标志时，Node.js 也会在主线程和 [`node:worker_threads`][] 中公开它。

`readAsArrayBuffer()`、`readAsBinaryString()`、`readAsText()` 和 `readAsDataURL()` 同步读取 {Blob}，包括由 [`fs.openAsBlob()`][] 返回的、由文件支持的 Blob。底层文件已被移除时会抛出 `NotFoundError`。如果文件自创建 Blob 后发生变化，则抛出 `NotReadableError`。

```js
const text = new FileReaderSync().readAsText(new Blob(['hello']));
console.log(text); // Prints: hello
```

## 类：`FormData`

<!-- YAML
added:
  - v17.6.0
  - v16.15.0
changes:
  - version:
    - v21.0.0
    pr-url: https://github.com/nodejs/node/pull/45684
    description: 不再是实验性的。
  - version: v18.0.0
    pr-url: https://github.com/nodejs/node/pull/41811
    description: "不再位于 `--experimental-fetch` CLI 标志之后。"
-->

与浏览器兼容的 {FormData} 实现。

## `global`

<!-- YAML
added: v0.1.27
-->

> 稳定性：3 - 遗留。请改用 [`globalThis`][]。

* 类型：{Object} 全局命名空间对象。

在浏览器中，顶层作用域传统上是全局作用域。这
意味着 `var something` 将定义一个新的全局变量，除了在
ECMAScript 模块内。在 Node.js 中，这是不同的。顶层作用域不是
全局作用域；Node.js 模块内的 `var something` 将局限于该
模块，无论它是 [CommonJS 模块][] 还是
[ECMAScript 模块][]。

## 类：`Headers`

<!-- YAML
added:
  - v17.5.0
  - v16.15.0
changes:
  - version:
    - v21.0.0
    pr-url: https://github.com/nodejs/node/pull/45684
    description: 不再是实验性的。
  - version: v18.0.0
    pr-url: https://github.com/nodejs/node/pull/41811
    description: "不再位于 `--experimental-fetch` CLI 标志之后。"
-->

与浏览器兼容的 {Headers} 实现。

## `localStorage`

<!-- YAML
added: v22.4.0
changes:
  - version: v26.0.0
    pr-url: https://github.com/nodejs/node/pull/60351
    description: "在不提供`--localstorage-file` 的情况下访问 `localStorage` 全局现在会抛出 `DOMException`，以符合 Web Storage 规范。"
  - version: v25.0.0
    pr-url: https://github.com/nodejs/node/pull/57666
    description: "当启用 webstorage 且未提供`--localstorage-file` 时，访问 `localStorage` 全局现在返回一个空对象。"
  - version: v25.0.0
    pr-url: https://github.com/nodejs/node/pull/57666
    description: "此 API 不再位于 `--experimental-webstorage` 运行时标志之后。"
-->

> 稳定性：1.2 - 发布候选。使用 [`--no-experimental-webstorage`][] 禁用此 API。

与浏览器兼容的 [`localStorage`][] 实现。数据存储在
由 [`--localstorage-file`][] CLI 标志指定的文件中，未加密。
可存储的最大数据量为 10 MB。
不支持在 Web Storage API 之外对此数据进行任何修改。
在服务器上下文中使用时，`localStorage` 数据不是按用户或按请求存储的，它在所有用户和请求之间共享。

## 类：`MessageChannel`

<!-- YAML
added: v15.0.0
-->

`MessageChannel` 类。有关更多详细信息，请参阅 [`MessageChannel`][]

## 类：`MessageEvent`

<!-- YAML
added: v15.0.0
-->

与浏览器兼容的 {MessageEvent} 实现。

## 类：`MessagePort`

<!-- YAML
added: v15.0.0
-->

`MessagePort` 类。有关更多详细信息，请参阅 [`MessagePort`][]。

## `module`

此变量可能看起来是全局的，但并不是。请参阅 [`module`][]。

## 类：`Navigator`

<!-- YAML
added: v21.0.0
-->

> 稳定性：1.1 - 积极开发中。使用
> [`--no-experimental-global-navigator`][] CLI 标志禁用此 API。

[Navigator API][] 的部分实现。

## `navigator`

<!-- YAML
added: v21.0.0
-->

> 稳定性：1.1 - 积极开发中。使用
> [`--no-experimental-global-navigator`][] CLI 标志禁用此 API。

[`window.navigator`][] 的部分实现。

### `navigator.hardwareConcurrency`

<!-- YAML
added: v21.0.0
-->

* 类型：{number}

`navigator.hardwareConcurrency` 只读属性返回当前 Node.js 实例可用的
逻辑处理器数量。

```js
console.log(`This process is running on ${navigator.hardwareConcurrency} logical processors`);
```

### `navigator.language`

<!-- YAML
added: v21.2.0
-->

* 类型：{string}

`navigator.language` 只读属性返回一个字符串，表示
Node.js 实例的首选语言。语言将由
运行时基于操作系统的默认语言使用的 Node.js 的
ICU 库确定。

该值表示 [RFC 5646][] 中定义的语言版本。

在没有 ICU 的构建上，回退值为 `'en-US'`。

```js
console.log(`The preferred language of the Node.js instance has the tag '${navigator.language}'`);
```

### `navigator.languages`

<!-- YAML
added: v21.2.0
-->

* 类型：{string\[]}

`navigator.languages` 只读属性返回一个字符串数组，
表示 Node.js 实例的首选语言。
默认情况下，`navigator.languages` 仅包含
`navigator.language` 的值，该值将由
运行时基于操作系统的默认语言使用的 Node.js 的 ICU 库确定。

在没有 ICU 的构建上，回退值为 `['en-US']`。

```js
console.log(`The preferred languages are '${navigator.languages}'`);
```

### `navigator.locks`

<!-- YAML
added: v24.5.0
-->

> 稳定性：1 - 实验性

`navigator.locks` 只读属性返回一个 [`LockManager`][] 实例，该实例
可用于协调对可能在同一进程内多个
线程之间共享的资源的访问。此全局实现匹配
[浏览器 `LockManager`][] API 的语义。

```mjs
// 请求独占锁
await navigator.locks.request('my_resource', async (lock) => {
  // 锁已获取。
  console.log(`Lock acquired: ${lock.name}`);
  // 函数返回时锁会自动释放
});

// 请求共享锁
await navigator.locks.request('shared_resource', { mode: 'shared' }, async (lock) => {
  // 可以同时持有多个共享锁
  console.log(`Shared lock acquired: ${lock.name}`);
});
```

```cjs
// 请求独占锁
navigator.locks.request('my_resource', async (lock) => {
  // 锁已获取。
  console.log(`Lock acquired: ${lock.name}`);
  // 函数返回时锁会自动释放
}).then(() => {
  console.log('Lock released');
});

// 请求共享锁
navigator.locks.request('shared_resource', { mode: 'shared' }, async (lock) => {
  // 可以同时持有多个共享锁
  console.log(`Shared lock acquired: ${lock.name}`);
}).then(() => {
  console.log('Shared lock released');
});
```

有关详细的 API 文档，请参阅 [`worker_threads.locks`][]。

### `navigator.platform`

<!-- YAML
added: v21.2.0
-->

* 类型：{string}

`navigator.platform` 只读属性返回一个字符串，标识
运行 Node.js 实例的平台。

```js
console.log(`This process is running on ${navigator.platform}`);
```

### `navigator.userAgent`

<!-- YAML
added: v21.1.0
-->

* 类型：{string}

`navigator.userAgent` 只读属性返回用户代理，
由运行时名称和主版本号组成。

```js
console.log(`The user-agent is ${navigator.userAgent}`); // 打印 "Node.js/21"
```

## `performance`

<!-- YAML
added: v16.0.0
-->

[`perf_hooks.performance`][] 对象。

## 类：`PerformanceEntry`

<!-- YAML
added: v19.0.0
-->

`PerformanceEntry` 类。有关更多详细信息，请参阅 [`PerformanceEntry`][]。

## 类：`PerformanceMark`

<!-- YAML
added: v19.0.0
-->

`PerformanceMark` 类。有关更多详细信息，请参阅 [`PerformanceMark`][]。

## 类：`PerformanceMeasure`

<!-- YAML
added: v19.0.0
-->

`PerformanceMeasure` 类。有关更多详细信息，请参阅 [`PerformanceMeasure`][]。

## 类：`PerformanceObserver`

<!-- YAML
added: v19.0.0
-->

`PerformanceObserver` 类。有关更多详细信息，请参阅 [`PerformanceObserver`][]。

## 类：`PerformanceObserverEntryList`

<!-- YAML
added: v19.0.0
-->

`PerformanceObserverEntryList` 类。详见 [`PerformanceObserverEntryList`][] 以获取更多详情。

## 类：`PerformanceResourceTiming`

<!-- YAML
added: v19.0.0
-->

`PerformanceResourceTiming` 类。详见 [`PerformanceResourceTiming`][] 以获取更多详情。

## `process`

<!-- YAML
added: v0.1.7
-->

* 类型：{Object}

`process` 对象。详见 [`process` 对象][] 部分。

## 类 `ProgressEvent`

<!-- YAML
added: REPLACEME
-->

> 稳定性：1.1 - 积极开发中。通过 [`--experimental-fileapi`][] 命令行标志启用该 API。

[XMLHttpRequest 标准][XMLHttpRequest Standard] 定义的 {ProgressEvent} 实现。`FileReader` 会针对 `ProgressEvent`、`loadstart`、`progress`、`load`、`abort` 和 `error` 派发 `loadend`。这些事件不会冒泡，也无法取消。`lengthComputable`、`loaded` 和 `total` 返回初始化时设置的值，省略时分别为 `false`、`0` 和 `0`。File API 中触发进度事件的算法不会设置这三个字段，因此 `FileReader` 派发的事件使用默认值。

```js
const event = new ProgressEvent('progress', {
  lengthComputable: true,
  loaded: 50,
  total: 100,
});
console.log(event.loaded / event.total); // Prints: 0.5
```

## `queueMicrotask(callback)`

<!-- YAML
added: v11.0.0
-->

* `callback` {Function} 用于排队等待执行的函数。

`queueMicrotask()` 方法将一个微任务排队以调用 `callback`。如果 `callback` 抛出异常，将发出 [`process` 对象][] 的 `'uncaughtException'` 事件。

微任务队列由 V8 管理，其使用方式可能与由 Node.js 管理的 [`process.nextTick()`][] 队列类似。在 Node.js 事件循环的每一轮中，`process.nextTick()` 队列总是在微任务队列之前被处理。

```js
// 这里，`queueMicrotask()` 用于确保 'load' 事件总是
// 异步发出，因此保持一致。使用
// `process.nextTick()` 会导致 'load' 事件总是在
// 任何其他 Promise 作业之前发出。

DataHandler.prototype.load = async function load(key) {
  const hit = this._cache.get(key);
  if (hit !== undefined) {
    queueMicrotask(() => {
      this.emit('load', hit);
    });
    return;
  }

  const data = await fetchData(key);
  this._cache.set(key, data);
  this.emit('load', data);
};
```

## 类：`QuotaExceededError`

<!-- YAML
added: v26.0.0
-->

WHATWG {QuotaExceededError} 类。继承自 {DOMException}。

## 类：`ReadableByteStreamController`

<!-- YAML
added: v18.0.0
changes:
 - version:
    - v23.11.0
    - v22.15.0
   pr-url: https://github.com/nodejs/node/pull/57510
   description: 标记 API 为稳定。
-->

与浏览器兼容的 [`ReadableByteStreamController`][] 实现。

## 类：`ReadableStream`

<!-- YAML
added: v18.0.0
changes:
 - version:
    - v23.11.0
    - v22.15.0
   pr-url: https://github.com/nodejs/node/pull/57510
   description: 标记 API 为稳定。
-->

与浏览器兼容的 [`ReadableStream`][] 实现。

## 类：`ReadableStreamBYOBReader`

<!-- YAML
added: v18.0.0
changes:
- version:
  - v23.11.0
  - v22.15.0
  pr-url: https://github.com/nodejs/node/pull/57510
  description: 标记 API 为稳定。
-->

与浏览器兼容的 [`ReadableStreamBYOBReader`][] 实现。

## 类：`ReadableStreamBYOBRequest`

<!-- YAML
added: v18.0.0
changes:
 - version:
    - v23.11.0
    - v22.15.0
   pr-url: https://github.com/nodejs/node/pull/57510
   description: 标记 API 为稳定。
-->

与浏览器兼容的 [`ReadableStreamBYOBRequest`][] 实现。

## 类：`ReadableStreamDefaultController`

<!-- YAML
added: v18.0.0
changes:
 - version:
    - v23.11.0
    - v22.15.0
   pr-url: https://github.com/nodejs/node/pull/57510
   description: 标记 API 为稳定。
-->

与浏览器兼容的 [`ReadableStreamDefaultController`][] 实现。

## 类：`ReadableStreamDefaultReader`

<!-- YAML
added: v18.0.0
changes:
 - version:
    - v23.11.0
    - v22.15.0
   pr-url: https://github.com/nodejs/node/pull/57510
   description: 标记 API 为稳定。
-->

与浏览器兼容的 [`ReadableStreamDefaultReader`][] 实现。

## 类：`Request`

<!-- YAML
added:
  - v17.5.0
  - v16.15.0
changes:
  - version:
    - v21.0.0
    pr-url: https://github.com/nodejs/node/pull/45684
    description: 不再是实验性的。
  - version: v18.0.0
    pr-url: https://github.com/nodejs/node/pull/41811
    description: "不再位于 `--experimental-fetch` CLI 标志之后。"
-->

与浏览器兼容的 {Request} 实现。

## `require()`

此变量可能看起来是全局的，但并非如此。详见 [`require()`][]。

## 类：`Response`

<!-- YAML
added:
  - v17.5.0
  - v16.15.0
changes:
  - version:
    - v21.0.0
    pr-url: https://github.com/nodejs/node/pull/45684
    description: 不再是实验性的。
  - version: v18.0.0
    pr-url: https://github.com/nodejs/node/pull/41811
    description: "不再位于 `--experimental-fetch` CLI 标志之后。"
-->

与浏览器兼容的 {Response} 实现。

## `sessionStorage`

<!-- YAML
added: v22.4.0
changes:
  - version: v25.0.0
    pr-url: https://github.com/nodejs/node/pull/57666
    description: "此 API 不再位于 `--experimental-webstorage` 运行时标志之后。"
-->

> 稳定性：1.2 - 发布候选。使用 [`--no-experimental-webstorage`][] 禁用此 API。

与浏览器兼容的 [`sessionStorage`][] 实现。数据存储在内存中，存储配额为 10 MB。`sessionStorage` 数据仅在当前运行的进程内持久存在，且不在 worker 之间共享。

## `setImmediate(callback[, ...args])`

<!-- YAML
added: v0.9.1
-->

[`setImmediate`][] 在 [定时器][] 部分中描述。

## `setInterval(callback, delay[, ...args])`

<!-- YAML
added: v0.0.1
-->

[`setInterval`][] 在 [定时器][] 部分中描述。

## `setTimeout(callback, delay[, ...args])`

<!-- YAML
added: v0.0.1
-->

[`setTimeout`][] 在 [定时器][] 部分中描述。

## 类：`Storage`

<!-- YAML
added: v22.4.0
-->

> 稳定性：1.2 - 发布候选。使用 [`--no-experimental-webstorage`][] 禁用此 API。

与浏览器兼容的 {Storage} 实现。

## `structuredClone(value[, options])`

<!-- YAML
added: v17.0.0
-->

WHATWG 的 [`structuredClone`][] 方法。

## 类：`SubtleCrypto`

<!-- YAML
added:
  - v17.6.0
  - v16.15.0
changes:
  - version: v19.0.0
    pr-url: https://github.com/nodejs/node/pull/42083
    description: "不再位于 `--experimental-global-webcrypto` CLI 标志之后。"
-->

与浏览器兼容的 {SubtleCrypto} 实现。仅当 Node.js 二进制文件编译时包含对 `node:crypto` 模块的支持时，此全局变量才可用。

## 类：`TextDecoder`

<!-- YAML
added: v11.0.0
-->

[WHATWG 编码标准][WHATWG Encoding Standard]中 `TextDecoder` API 的实现。

```js
const decoder = new TextDecoder();
const u8arr = new Uint8Array([72, 101, 108, 108, 111]);
console.log(decoder.decode(u8arr)); // Hello
```

<a id="whatwg-supported-encodings"></a>

### WHATWG 支持的编码

根据 [WHATWG 编码标准][WHATWG Encoding Standard]，`TextDecoder` API 支持的编码如下表所示。每种编码可以使用一个或多个别名。

不同 Node.js 构建配置支持的编码集合不同。
（参见[国际化][Internationalization]）

<a id="encodings-supported-by-default-with-full-icu-data"></a>

#### 默认支持的编码（包含完整 ICU 数据）

| 编码 | 别名 |
| ------------------ | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `'ibm866'`         | `'866'`, `'cp866'`, `'csibm866'`                                                                                                                                                                                                    |
| `'iso-8859-2'`     | `'csisolatin2'`, `'iso-ir-101'`, `'iso8859-2'`, `'iso88592'`, `'iso_8859-2'`, `'iso_8859-2:1987'`, `'l2'`, `'latin2'`                                                                                                               |
| `'iso-8859-3'`     | `'csisolatin3'`, `'iso-ir-109'`, `'iso8859-3'`, `'iso88593'`, `'iso_8859-3'`, `'iso_8859-3:1988'`, `'l3'`, `'latin3'`                                                                                                               |
| `'iso-8859-4'`     | `'csisolatin4'`, `'iso-ir-110'`, `'iso8859-4'`, `'iso88594'`, `'iso_8859-4'`, `'iso_8859-4:1988'`, `'l4'`, `'latin4'`                                                                                                               |
| `'iso-8859-5'`     | `'csisolatincyrillic'`, `'cyrillic'`, `'iso-ir-144'`, `'iso8859-5'`, `'iso88595'`, `'iso_8859-5'`, `'iso_8859-5:1988'`                                                                                                              |
| `'iso-8859-6'`     | `'arabic'`, `'asmo-708'`, `'csiso88596e'`, `'csiso88596i'`, `'csisolatinarabic'`, `'ecma-114'`, `'iso-8859-6-e'`, `'iso-8859-6-i'`, `'iso-ir-127'`, `'iso8859-6'`, `'iso88596'`, `'iso_8859-6'`, `'iso_8859-6:1987'`                |
| `'iso-8859-7'`     | `'csisolatingreek'`, `'ecma-118'`, `'elot_928'`, `'greek'`, `'greek8'`, `'iso-ir-126'`, `'iso8859-7'`, `'iso88597'`, `'iso_8859-7'`, `'iso_8859-7:1987'`, `'sun_eu_greek'`                                                          |
| `'iso-8859-8'`     | `'csiso88598e'`, `'csisolatinhebrew'`, `'hebrew'`, `'iso-8859-8-e'`, `'iso-ir-138'`, `'iso8859-8'`, `'iso88598'`, `'iso_8859-8'`, `'iso_8859-8:1988'`, `'visual'`                                                                   |
| `'iso-8859-8-i'`   | `'csiso88598i'`, `'logical'`                                                                                                                                                                                                        |
| `'iso-8859-10'`    | `'csisolatin6'`, `'iso-ir-157'`, `'iso8859-10'`, `'iso885910'`, `'l6'`, `'latin6'`                                                                                                                                                  |
| `'iso-8859-13'`    | `'iso8859-13'`, `'iso885913'`                                                                                                                                                                                                       |
| `'iso-8859-14'`    | `'iso8859-14'`, `'iso885914'`                                                                                                                                                                                                       |
| `'iso-8859-15'`    | `'csisolatin9'`, `'iso8859-15'`, `'iso885915'`, `'iso_8859-15'`, `'l9'`                                                                                                                                                             |
| `'koi8-r'`         | `'cskoi8r'`, `'koi'`, `'koi8'`, `'koi8_r'`                                                                                                                                                                                          |
| `'koi8-u'`         | `'koi8-ru'`                                                                                                                                                                                                                         |
| `'macintosh'`      | `'csmacintosh'`, `'mac'`, `'x-mac-roman'`                                                                                                                                                                                           |
| `'windows-874'`    | `'dos-874'`, `'iso-8859-11'`, `'iso8859-11'`, `'iso885911'`, `'tis-620'`                                                                                                                                                            |
| `'windows-1250'`   | `'cp1250'`, `'x-cp1250'`                                                                                                                                                                                                            |
| `'windows-1251'`   | `'cp1251'`, `'x-cp1251'`                                                                                                                                                                                                            |
| `'windows-1252'`   | `'ansi_x3.4-1968'`, `'ascii'`, `'cp1252'`, `'cp819'`, `'csisolatin1'`, `'ibm819'`, `'iso-8859-1'`, `'iso-ir-100'`, `'iso8859-1'`, `'iso88591'`, `'iso_8859-1'`, `'iso_8859-1:1987'`, `'l1'`, `'latin1'`, `'us-ascii'`, `'x-cp1252'` |
| `'windows-1253'`   | `'cp1253'`, `'x-cp1253'`                                                                                                                                                                                                            |
| `'windows-1254'`   | `'cp1254'`, `'csisolatin5'`, `'iso-8859-9'`, `'iso-ir-148'`, `'iso8859-9'`, `'iso88599'`, `'iso_8859-9'`, `'iso_8859-9:1989'`, `'l5'`, `'latin5'`, `'x-cp1254'`                                                                     |
| `'windows-1255'`   | `'cp1255'`, `'x-cp1255'`                                                                                                                                                                                                            |
| `'windows-1256'`   | `'cp1256'`, `'x-cp1256'`                                                                                                                                                                                                            |
| `'windows-1257'`   | `'cp1257'`, `'x-cp1257'`                                                                                                                                                                                                            |
| `'windows-1258'`   | `'cp1258'`, `'x-cp1258'`                                                                                                                                                                                                            |
| `'x-mac-cyrillic'` | `'x-mac-ukrainian'`                                                                                                                                                                                                                 |
| `'gbk'`            | `'chinese'`, `'csgb2312'`, `'csiso58gb231280'`, `'gb2312'`, `'gb_2312'`, `'gb_2312-80'`, `'iso-ir-58'`, `'x-gbk'`                                                                                                                   |
| `'gb18030'`        |                                                                                                                                                                                                                                     |
| `'big5'`           | `'big5-hkscs'`, `'cn-big5'`, `'csbig5'`, `'x-x-big5'`                                                                                                                                                                               |
| `'euc-jp'`         | `'cseucpkdfmtjapanese'`, `'x-euc-jp'`                                                                                                                                                                                               |
| `'iso-2022-jp'`    | `'csiso2022jp'`                                                                                                                                                                                                                     |
| `'shift_jis'`      | `'csshiftjis'`, `'ms932'`, `'ms_kanji'`, `'shift-jis'`, `'sjis'`, `'windows-31j'`, `'x-sjis'`                                                                                                                                       |
| `'euc-kr'`         | `'cseuckr'`, `'csksc56011987'`, `'iso-ir-149'`, `'korean'`, `'ks_c_5601-1987'`, `'ks_c_5601-1989'`, `'ksc5601'`, `'ksc_5601'`, `'windows-949'`                                                                                      |

<a id="encodings-supported-when-nodejs-is-built-with-the-small-icu-option"></a>

#### 使用 `small-icu` 选项构建 Node.js 时支持的编码

| 编码 | 别名 |
| ------------ | ------------------------------- |
| `'utf-8'`    | `'unicode-1-1-utf-8'`, `'utf8'` |
| `'utf-16le'` | `'utf-16'`                      |
| `'utf-16be'` |                                 |

<a id="encodings-supported-when-icu-is-disabled"></a>

#### 禁用 ICU 时支持的编码

| 编码 | 别名 |
| ------------ | ------------------------------- |
| `'utf-8'`    | `'unicode-1-1-utf-8'`, `'utf8'` |
| `'utf-16le'` | `'utf-16'`                      |

不支持 [WHATWG 编码标准][WHATWG Encoding Standard]中列出的 `'iso-8859-16'` 编码。

### `new TextDecoder([encoding[, options]])`

* `encoding` {string} 标识此 `TextDecoder` 实例支持的 `encoding`。**默认值：** `'utf-8'`。
* `options` {Object}
  * `fatal` {boolean} 如果解码失败属于致命错误，则为 `true`。
    禁用 ICU 时不支持此选项（参见[国际化][Internationalization]）。**默认值：** `false`。
  * `ignoreBOM` {boolean} 为 `true` 时，`TextDecoder` 会在解码结果中保留字节顺序标记。为 `false` 时，会从输出移除该标记。此选项仅在 `encoding` 为 `'utf-8'`、`'utf-16be'` 或 `'utf-16le'` 时使用。**默认值：** `false`。

创建新的 `TextDecoder` 实例。`encoding` 可以指定一种受支持的编码或其别名。

`TextDecoder` 类也可以从全局对象获取。

### `textDecoder.decode([input[, options]])`

* `input` {ArrayBuffer|DataView|TypedArray} 包含已编码数据的 `ArrayBuffer`、`DataView` 或 `TypedArray` 实例。
* `options` {Object}
  * `stream` {boolean} 如果还有后续数据块，则为 `true`。**默认值：** `false`。
* 返回：{string}

解码 `input` 并返回字符串。如果 `options.stream` 为 `true`，`input` 末尾的任何不完整字节序列都会缓存在内部，在下次调用 `textDecoder.decode()` 后输出。

如果 `textDecoder.fatal` 为 `true`，解码错误会抛出 `TypeError`，并重置解码器，以便下次调用重新开始解码。

### `textDecoder.encoding`

* 类型：{string}

`TextDecoder` 实例支持的编码。

### `textDecoder.fatal`

* 类型：{boolean}

如果解码错误会导致抛出 `TypeError`，则值为 `true`。

### `textDecoder.ignoreBOM`

* 类型：{boolean}

如果解码结果包含字节顺序标记，则值为 `true`。

## 类：`TextDecoderStream`

<!-- YAML
added: v18.0.0
changes:
 - version:
    - v23.11.0
    - v22.15.0
   pr-url: https://github.com/nodejs/node/pull/57510
   description: 标记 API 为稳定。
-->

与浏览器兼容的 [`TextDecoderStream`][] 实现。

## 类：`TextEncoder`

<!-- YAML
added: v11.0.0
-->

[WHATWG 编码标准][WHATWG Encoding Standard]中 `TextEncoder` API 的实现。所有 `TextEncoder` 实例均只支持 UTF-8 编码。

```js
const encoder = new TextEncoder();
const uint8array = encoder.encode('this is some data');
```

`TextEncoder` 类也可以从全局对象获取。

### `textEncoder.encode([input])`

* `input` {string} 要编码的文本。**默认值：** 空字符串。
* 返回：{Uint8Array}

对 `input` 字符串进行 UTF-8 编码，并返回包含编码字节的 `Uint8Array`。

### `textEncoder.encodeInto(src, dest)`

<!-- YAML
added: v12.11.0
-->

* `src` {string} 要编码的文本。
* `dest` {Uint8Array} 存放编码结果的数组。
* 返回：{Object}
  * `read` {number} 从 src 读取的 Unicode 码元数。
  * `written` {number} 写入 dest 的 UTF-8 字节数。

将 `src` 字符串以 UTF-8 编码到 `dest` Uint8Array 中，并返回包含已读取的 Unicode 码元数和已写入的 UTF-8 字节数的对象。

```js
const encoder = new TextEncoder();
const src = 'this is some data';
const dest = new Uint8Array(10);
const { read, written } = encoder.encodeInto(src, dest);
```

### `textEncoder.encoding`

* 类型：{string}

`TextEncoder` 实例支持的编码。始终设为 `'utf-8'`。

## 类：`TextEncoderStream`

<!-- YAML
added: v18.0.0
changes:
 - version:
    - v23.11.0
    - v22.15.0
   pr-url: https://github.com/nodejs/node/pull/57510
   description: 标记 API 为稳定。
-->

与浏览器兼容的 [`TextEncoderStream`][] 实现。

## 类：`TransformStream`

<!-- YAML
added: v18.0.0
changes:
 - version:
    - v23.11.0
    - v22.15.0
   pr-url: https://github.com/nodejs/node/pull/57510
   description: 标记 API 为稳定。
-->

与浏览器兼容的 [`TransformStream`][] 实现。

## 类：`TransformStreamDefaultController`

<!-- YAML
added: v18.0.0
changes:
 - version:
    - v23.11.0
    - v22.15.0
   pr-url: https://github.com/nodejs/node/pull/57510
   description: 标记 API 为稳定。
-->

与浏览器兼容的 [`TransformStreamDefaultController`][] 实现。

## 类：`URL`

<!-- YAML
added: v10.0.0
-->

WHATWG `URL` 类。详见 [`URL`][] 部分。

## 类：`URLPattern`

<!-- YAML
added: v24.0.0
-->

> 稳定性：1 - 实验性的

WHATWG `URLPattern` 类。详见 [`URLPattern`][] 部分。

## 类：`URLSearchParams`

<!-- YAML
added: v10.0.0
-->

WHATWG `URLSearchParams` 类。详见 [`URLSearchParams`][] 部分。

## 类：`WebAssembly`

<!-- YAML
added: v8.0.0
-->

* 类型：{Object}

作为所有 W3C [WebAssembly][webassembly-org] 相关功能命名空间的对象。用法和兼容性请参阅 [Mozilla 开发者网络][webassembly-mdn]。

## 类：`WebSocket`

<!-- YAML
added:
  - v21.0.0
  - v20.10.0
changes:
  - version: v27.0.0-alpha.0.0.0
    pr-url: https://github.com/nodejs/node/pull/65284
    description: 不再可通过 `--no-experimental-websocket` CLI 标志禁用。
  - version: v22.4.0
    pr-url: https://github.com/nodejs/node/pull/53352
    description: 不再是实验性的。
  - version: v22.0.0
    pr-url: https://github.com/nodejs/node/pull/51594
    description: "不再位于 `--experimental-websocket` CLI 标志之后。"
-->

与浏览器兼容的 {WebSocket} 实现。

## 类：`Worker`

<!-- YAML
added: v26.9.0
changes:
  - version: REPLACEME
    pr-url: https://github.com/nodejs/node/pull/65323
    description: This feature is now enabled by default.
-->

> 稳定性：1 - 实验性。可使用 [`--no-experimental-web-worker`][] 命令行标志禁用此 API。

基于 [`node:worker_threads`][] 实现的 [HTML Standard][] Web Workers，整体上与浏览器兼容。通过此 API 创建的线程会获得 {DedicatedWorkerGlobalScope} API（`self`、`name`、`location`、`navigator`、`postMessage()`、`close()` 和 `importScripts()`），以及 `process` 等常见的 Node.js 全局对象。

```js
// worker.js
addEventListener('message', (event) => {
  postMessage(`${event.data} from ${name}!`);
});
```

```js
// main.js
const worker = new Worker('./worker.js', { name: 'greeter' });

worker.addEventListener('message', (event) => {
  console.log(event.data); // Prints: Hello from greeter!
  worker.terminate();
});

worker.postMessage('Hello');
```

由于其生命周期和共享模型依赖于来源和浏览上下文，Node.js 目前不实现 `SharedWorker`。

### 加载 worker 脚本

worker 脚本是从本地文件系统或内存中同步读取的，而不是通过网络获取，因此可接受的 URL 类型以及错误的报告方式会有所不同：

* `new Worker()` 和 `importScripts()` 仅接受 `file:`、`data:` 和 `blob:` URL。其他任何 scheme 都会导致 `new Worker()` 抛出 `NotSupportedError`，而 `importScripts()` 抛出 `NetworkError`。
* 无法读取的脚本会导致 `importScripts()` 抛出 `NetworkError`；对于 `new Worker()`，则会在 `Worker` 对象上触发 `error` 事件。
* 重定向、`nosniff` 检查和 HTTP MIME 类型验证均不适用。仅对 `data:` 和 `blob:` URL 验证 MIME 类型。为保证 API 兼容性，仍会验证 `credentials` 选项，但由于不会发出网络请求，该选项不起作用。
* 在主线程上，相对脚本 URL 会根据当前工作目录解析，因为不存在文档基准 URL。在 worker 内部，它们会根据 worker 自身的 URL 解析（与规范中的行为相同）。
* 对于由文件支持的 `blob:` URL，例如由 [`fs.openAsBlob()`][] 返回的对象，在加载脚本时会同步读取文件。

[类型剥离][type stripping] 仅适用于从 `file:` URL 加载的模块 worker。入口文件如何运行由 `type` 选项决定，而不是由文件扩展名决定，因此 `.cts` 入口仍会作为 ES 模块求值。

Web Worker 内的包解析（包括入口点、其依赖项、`import()`、`require()` 和 `import.meta.resolve()`）会在常规条件之外应用 `"worker"` [包条件][package condition]。在 Web Worker 内通过 [`node:worker_threads`][] 创建的线程不会应用此条件。

### 与 HTML Standard 的差异

除上述脚本加载行为之外：

* Node.js 没有来源模型，因此不存在同源和跨源的区别，并且对于所有受支持的 scheme，`location.origin` 都是 `'null'`。
* `close()` 会立即终止 worker，而不是遵循规范中的“closing flag”算法，因此调用 `close()` 后当前任务中剩余的代码不会执行。
* worker 全局对象是普通的 Node.js 全局对象，其原型链中插入了 `DedicatedWorkerGlobalScope`，而不是根据该接口创建一个全新的全局对象。`process`、`Buffer` 和 `require()` 等 Node.js 全局对象仍可供 worker 脚本使用。
* 在 `Worker` 实例上分发的 `ErrorEvent` 包含 `message` 和 `error`，但 `filename`、`lineno` 和 `colno` 始终分别为 `''`、`0` 和 `0`。未捕获的异常会终止 worker 线程；未处理的 `error` 事件不会进一步传播：既不会到达父级的全局作用域，也不会影响进程的退出代码。
* 以下 {WorkerGlobalScope} 事件不会被分发，尽管其处理器属性存在：`languagechange`、`online` 和 `offline`，因为这些概念在 Node.js 中不存在；`rejectionhandled` 和 `unhandledrejection`，因为 Node.js 不实现等效机制，也不实现 `PromiseRejectionEvent` 接口或 HTML Standard 要求的、针对每次拒绝的 `preventDefault()` 行为。
* 从 `file:` URL 加载的模块 worker 支持[类型剥离][]。

### Web Workers 和 `node:worker_threads`

每个 Web Worker 都由 [`node:worker_threads`][] {Worker} 支持，因此这两个 API 共享线程、结构化克隆和传输语义。在 worker 内部，\[`worker_threads.parentPort`]\[] 是 `self.postMessage()` 和 worker 的 `message` 事件背后的端口，`isMainThread` 为 `false`，而 `workerData` 为 `undefined`。

Web Workers 与 `node:worker_threads` worker 一样，默认会使事件循环保持活动状态。在 Node.js 中，Web Workers 实现了 [Refable 协议][]，可以使用 `process.ref(worker)` 和 `process.unref(worker)` 对其进行 ref 和 unref。

一般来说，如果程序需要 `workerData`、自定义 `env` 或 `execArgv`、资源限制、stdio 重定向、`'online'` 和 `'exit'` 事件，或 `worker.threadId`，则应直接使用 [`node:worker_threads`][]；`Worker` 仅接受 `name`、`type` 和 `credentials` 选项，并且按照规范，其 `terminate()` 返回 `undefined`，而不是一个 promise。通过 [`node:worker_threads`][] 启动的线程是普通的 Node.js 线程，不会获得 worker 全局作用域 API。

## 类：`WritableStream`

<!-- YAML
added: v18.0.0
changes:
 - version:
    - v23.11.0
    - v22.15.0
   pr-url: https://github.com/nodejs/node/pull/57510
   description: 标记 API 为稳定。
-->

与浏览器兼容的 [`WritableStream`][] 实现。

## 类：`WritableStreamDefaultController`

<!-- YAML
added: v18.0.0
changes:
 - version:
    - v23.11.0
    - v22.15.0
   pr-url: https://github.com/nodejs/node/pull/57510
   description: 标记 API 为稳定。
-->

与浏览器兼容的 [`WritableStreamDefaultController`][] 实现。

## 类：`WritableStreamDefaultWriter`

<!-- YAML
added: v18.0.0
changes:
 - version:
    - v23.11.0
    - v22.15.0
   pr-url: https://github.com/nodejs/node/pull/57510
   description: 标记 API 为稳定。
-->

与浏览器兼容的 [`WritableStreamDefaultWriter`][] 实现。

[CommonJS module]: modules.md
[CommonJS modules]: modules.md
[ECMAScript module]: esm.md
[File API]: https://w3c.github.io/FileAPI/
[HTML Standard]: https://html.spec.whatwg.org/multipage/workers.html
[Internationalization]: intl.md
[Navigator API]: https://html.spec.whatwg.org/multipage/system-state.html#the-navigator-object
[RFC 5646]: https://www.rfc-editor.org/rfc/rfc5646.txt
[Refable protocol]: process.md#processrefmayberefable
[WHATWG Encoding Standard]: https://encoding.spec.whatwg.org/
[Web Crypto API]: webcrypto.md
[XMLHttpRequest Standard]: https://xhr.spec.whatwg.org/#interface-progressevent
[`--experimental-eventsource`]: cli.md#--experimental-eventsource
[`--experimental-fileapi`]: cli.md#--experimental-fileapi
[`--localstorage-file`]: cli.md#--localstorage-filefile
[`--no-experimental-global-navigator`]: cli.md#--no-experimental-global-navigator
[`--no-experimental-web-worker`]: cli.md#--no-experimental-web-worker
[`--no-experimental-webstorage`]: cli.md#--no-experimental-webstorage
[`ByteLengthQueuingStrategy`]: webstreams.md#class-bytelengthqueuingstrategy
[`CompressionStream`]: webstreams.md#class-compressionstream
[`CountQueuingStrategy`]: webstreams.md#class-countqueuingstrategy
[`DecompressionStream`]: webstreams.md#class-decompressionstream
[`EventTarget` 和 `Event` API]: events.md#eventtarget-and-event-api
[`FormData`]: #class-formdata
[`Headers`]: #class-headers
[`LockManager`]: worker_threads.md#class-lockmanager
[`MessageChannel`]: worker_threads.md#class-messagechannel
[`MessagePort`]: worker_threads.md#class-messageport
[`PerformanceEntry`]: perf_hooks.md#class-performanceentry
[`PerformanceMark`]: perf_hooks.md#class-performancemark
[`PerformanceMeasure`]: perf_hooks.md#class-performancemeasure
[`PerformanceObserverEntryList`]: perf_hooks.md#class-performanceobserverentrylist
[`PerformanceObserver`]: perf_hooks.md#class-performanceobserver
[`PerformanceResourceTiming`]: perf_hooks.md#class-performanceresourcetiming
[`ReadableByteStreamController`]: webstreams.md#class-readablebytestreamcontroller
[`ReadableStreamBYOBReader`]: webstreams.md#class-readablestreambyobreader
[`ReadableStreamBYOBRequest`]: webstreams.md#class-readablestreambyobrequest
[`ReadableStreamDefaultController`]: webstreams.md#class-readablestreamdefaultcontroller
[`ReadableStreamDefaultReader`]: webstreams.md#class-readablestreamdefaultreader
[`ReadableStream`]: webstreams.md#class-readablestream
[`Request`]: #class-request
[`Response`]: #class-response
[`TextDecoderStream`]: webstreams.md#class-textdecoderstream
[`TextEncoderStream`]: webstreams.md#class-textencoderstream
[`TransformStreamDefaultController`]: webstreams.md#class-transformstreamdefaultcontroller
[`TransformStream`]: webstreams.md#class-transformstream
[`URLPattern`]: url.md#class-urlpattern
[`URLSearchParams`]: url.md#class-urlsearchparams
[`URL`]: url.md#class-url
[`WritableStreamDefaultController`]: webstreams.md#class-writablestreamdefaultcontroller
[`WritableStreamDefaultWriter`]: webstreams.md#class-writablestreamdefaultwriter
[`WritableStream`]: webstreams.md#class-writablestream
[`__dirname`]: modules.md#__dirname
[`__filename`]: modules.md#__filename
[`abortSignal.reason`]: #abortsignalreason
[`buffer.atob()`]: buffer.md#bufferatobdata
[`buffer.btoa()`]: buffer.md#bufferbtoadata
[`clearImmediate`]: timers.md#clearimmediateimmediate
[`clearInterval`]: timers.md#clearintervaltimeout
[`clearTimeout`]: timers.md#cleartimeouttimeout
[`console`]: console.md
[`exports`]: modules.md#exports
[`fetch()`]: https://developer.mozilla.org/en-US/docs/Web/API/Window/fetch
[`fs.openAsBlob()`]: fs.md#fsopenasblobpath-options
[`fsPromises.readFile()`]: fs.md#fspromisesreadfilepath-options
[`globalThis`]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/globalThis
[`localStorage`]: https://developer.mozilla.org/en-US/docs/Web/API/Window/localStorage
[`module`]: modules.md#module
[`node:fs`]: fs.md
[`node:vfs`]: vfs.md
[`node:worker_threads`]: worker_threads.md
[`perf_hooks.performance`]: perf_hooks.md#perf_hooksperformance
[`process.nextTick()`]: process.md#processnexttickcallback-args
[`process` 对象]: process.md#process
[`require()`]: modules.md#requireid
[`sessionStorage`]: https://developer.mozilla.org/en-US/docs/Web/API/Window/sessionStorage
[`setImmediate`]: timers.md#setimmediatecallback-args
[`setInterval`]: timers.md#setintervalcallback-delay-args
[`setTimeout`]: timers.md#settimeoutcallback-delay-args
[`structuredClone`]: https://developer.mozilla.org/en-US/docs/Web/API/Window/structuredClone
[`window.navigator`]: https://developer.mozilla.org/en-US/docs/Web/API/Window/navigator
[`worker_threads.locks`]: worker_threads.md#worker_threadslocks
[browser `LockManager`]: https://developer.mozilla.org/en-US/docs/Web/API/LockManager
[buffer section]: buffer.md
[built-in objects]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects
[package condition]: packages.md#conditional-exports
[timers]: timers.md
[type stripping]: typescript.md#type-stripping
[webassembly-mdn]: https://developer.mozilla.org/en-US/docs/WebAssembly
[webassembly-org]: https://webassembly.org
