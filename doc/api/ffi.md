# FFI

<!--introduced_in=v26.1.0-->

<!-- YAML
added: v26.1.0
-->

> 稳定性：1 - 实验性

<!-- source_link=lib/ffi.js -->

`node:ffi` 模块为从 JavaScript 加载动态库并调用原生符号提供了一种实验性的外部函数接口（FFI）。

此 API 不安全。传入无效指针、使用错误的符号签名，或在内存被释放后访问其内容，可能导致进程崩溃或破坏内存。

要使用它：

```mjs
import ffi from 'node:ffi';
```

```cjs
const ffi = require('node:ffi');
```

此模块仅在支持 FFI 的构建中通过 `node:` 方案提供。可以使用 `--no-experimental-ffi` 标志禁用它。

通过捆绑的 `libffi` 在 `libffi` 提供兼容的静态后端的平台上，可以使用 `node:ffi` 支持构建 Node.js；或者在使用共享 `libffi` 的情况下通过 `--shared-ffi` 配置标志启用。
非官方的 GN 构建不支持 `node:ffi`。

捆绑的 libffi 不支持以下目标平台：

* `s390x`。
* `mips`、`mipsel` 和 `mips64el` 在 FreeBSD、Linux 和
  OpenBSD 之外的目标平台上。
* `ppc64` 在 Android、CloudABI、iOS、OpenHarmony、IBM i、Solaris 和 Windows 上。

在使用[权限模型][]时，除非提供 [`--allow-ffi`][] 标志，否则将限制 FFI API。

某些 FFI 操作需要在运行时分配可执行内存。如果符合其他条件的 Fast API 函数因可执行内存不可用而无法创建，创建操作会抛出 [`ERR_RX_MEMORY_NOT_SUPPORTED`](errors.md#err_rx_memory_not_supported)，不会选择其他调用路径。分配回调时也可能报告此错误。加载模块或库本身无需生成跳板。

## 概览

`node:ffi` 模块提供两组 API：

* 动态库 API：用于加载库、解析符号以及创建可调用的 JavaScript 包装器。
* 原始内存辅助工具：通过指针读取和写入基本值，将指针转换为 JavaScript 字符串、`Buffer` 实例和 `ArrayBuffer` 实例，并将数据复制回原生内存。

## 类型名称

FFI 签名使用字符串类型名称。

支持的类型名称：

* `void`
* `char`
* `int8`
* `uint8`
* `int16`
* `uint16`
* `int32`
* `uint32`
* `int64`
* `uint64`
* `float32`
* `float64`
* `pointer`
* `string`
* `buffer`
* `arraybuffer`
* `function`

<details>
<summary>其他拼写形式</summary>

* `i8` 表示 `int8`
* `u8` 和 `bool` 表示 `uint8`
* `i16` 表示 `int16`
* `u16` 表示 `uint16`
* `i32` 表示 `int32`
* `u32` 表示 `uint32`
* `i64` 表示 `int64`
* `u64` 表示 `uint64`
* `f32` 和 `float` 表示 `float32`
* `f64` 和 `double` 表示 `float64`
* `ptr` 表示 `pointer`
* `str` 表示 `string`

</details>

这些类型名称也作为常量公开在 `ffi.types` 上：

* `ffi.types.VOID` = `'void'`
* `ffi.types.POINTER` = `'pointer'`
* `ffi.types.BUFFER` = `'buffer'`
* `ffi.types.ARRAY_BUFFER` = `'arraybuffer'`
* `ffi.types.FUNCTION` = `'function'`
* `ffi.types.BOOL` = `'bool'`
* `ffi.types.CHAR` = `'char'`
* `ffi.types.STRING` = `'string'`
* `ffi.types.FLOAT` = `'float'`
* `ffi.types.DOUBLE` = `'double'`
* `ffi.types.INT_8` = `'int8'`
* `ffi.types.UINT_8` = `'uint8'`
* `ffi.types.INT_16` = `'int16'`
* `ffi.types.UINT_16` = `'uint16'`
* `ffi.types.INT_32` = `'int32'`
* `ffi.types.UINT_32` = `'uint32'`
* `ffi.types.INT_64` = `'int64'`
* `ffi.types.UINT_64` = `'uint64'`
* `ffi.types.FLOAT_32` = `'float32'`
* `ffi.types.FLOAT_64` = `'float64'`

类似指针的类型（`pointer`、`string`、`buffer`、`arraybuffer` 和 `function`）都会作为指针传递给原生层。

当 `Buffer`、`ArrayBuffer` 或类型化数组值作为类似指针的参数传入时，Node.js 会在原生调用期间借用它们底层内存的一个原始指针。调用方必须确保底层存储在整个调用过程中保持有效且稳定。

在原生调用处于活动状态时（包括通过 FFI 回调等可重入 JavaScript 进行的操作），调整、转移、分离或以其他方式使该底层存储失效都不受支持且是危险的。这样做可能导致进程崩溃、产生不正确的输出，或破坏内存。

`char` 类型遵循平台 C ABI。在普通 C `char` 为有符号的平台上，它的行为类似于 `int8`；否则，它的行为类似于 `uint8`。

`bool` 类型会以 8 位无符号整数的形式进行封送（marshaled）。传入诸如 `0` 和 `1` 这类数值；不接受 JavaScript 的 `true` 和 `false`。

在优化的 Fast FFI 调用中，`pointer` 和 `function` 参数接受原始指针 `bigint` 值。对于类似指针的参数，`null`、`undefined`、字符串、`Buffer`、类型化数组、`DataView` 和 `ArrayBuffer` 值会在调用优化的原生包装器之前在 JavaScript 端进行转换。

当函数的参数或返回类型不符合特定平台的快速跳板要求时，优化的 Fast FFI 调用会回退到另一个[调用路径][call paths]。Fast FFI 调用最多支持 8 个总参数，寄存器和参数限制因架构而异：

| 架构                       | 整数/指针参数上限                  | 浮点参数上限 | 类 Buffer 参数 | 类 Buffer 与浮点参数同时出现 | 窄（8/16 位）返回值 |
| -------------------------- | ----------------------------------------- | ----------------------- | ------------------ | --------------------------- | ------------------------ |
| AArch64                    | 7（存在类 buffer 参数时为 6） | 8                       | 支持          | 不支持               | 支持                |
| x86-64，Linux/macOS（SysV） | 6（存在类 buffer 参数时为 4） | 8                       | 支持          | 不支持               | 支持                |
| x86-64，Windows（Win64）    | 3（总参数也限制为 3）      | 3                       | 不支持      | 不适用                         | 支持                |
| s390x                      | 4                                         | 4                       | 不支持      | 不适用                         | 不支持            |
| PPC64LE                    | 7                                         | 8                       | 不支持      | 不适用                         | 不支持            |
| LoongArch64                | 7                                         | 8                       | 不支持      | 不适用                         | 不支持            |
| RISC-V（64 位）            | 7                                         | 8                       | 不支持      | 不适用                         | 不支持            |

PPC64BE 没有快速调用跳板，因此始终使用通用调用路径。
“类 Buffer 参数”指作为类似指针参数传入的 `Buffer`、类型化数组、`DataView` 或 `ArrayBuffer` 值。参数或返回类型超出当前平台限制的函数会改用其他[调用路径][]。

## 签名对象

函数和回调用签名对象来描述。

签名对象可以包含以下属性，两者都是可选的：

* `return` {string} 一个指定函数或回调返回类型的 [类型名称][type names]。**默认值：** `'void'`。
* `arguments` {string\[]} 一个指定函数或回调参数类型列表的 [类型名称][] 数组。**默认值：** `[]`。

```js
const signature = {
  return: 'int32',
  arguments: ['int32', 'int32'],
};
```

## `ffi.suffix`

<!-- YAML
added: v26.1.0
-->

* {字符串}

当前平台的原生共享库后缀：

* macOS：`'dylib'`
* 类 Unix 平台：`'so'`
* Windows：`'dll'`

可使用此属性构建可移植的库路径：

```cjs
const { suffix } = require('node:ffi');

const path = `libsqlite3.${suffix}`;
```

## `ffi.dlopen(path[, definitions])`

<!-- YAML
added: v26.1.0
changes:
  - version: v26.10.0
    pr-url: https://github.com/nodejs/node/pull/65909
    description: Library paths inside a mounted virtual file system are now
                 supported.
-->

* `path` {string|null} 动态库的路径，或使用 `null` 从当前进程映像中解析符号。
* `definitions` {Object} 要立即解析的符号定义。
* 返回：{Object}

加载一个动态库并解析所请求的函数定义。

在 Windows 上不支持传入 `null`。

支持位于已挂载[虚拟文件系统][]中的 `path`：操作系统的动态加载器无法打开虚拟路径，因此会从 VFS 读取库的字节，并从一个私有的、自行清理的临时映像中加载；同时，`lib.path` 仍会报告虚拟路径。真实文件系统上的库不受影响，仍会直接加载。

省略 `definitions` 时，在显式解析符号之前，`functions` 将作为空对象返回。

返回的对象包含：

* `lib` {DynamicLibrary}：已加载的库句柄。
* `functions` {Object}：所请求符号的可调用包装器。

返回的对象也实现了显式资源管理协议，因此可以与 [`using`][] 声明一起使用。释放返回的对象会关闭库句柄。

```mjs
import { dlopen, suffix } from 'node:ffi';

{
  using handle = dlopen(`./mylib.${suffix}`, {
    add_i32: { arguments: ['int32', 'int32'], return: 'int32' },
  });
  console.log(handle.functions.add_i32(20, 22));
} // 这会自动调用 handle.lib.close()。
```

```mjs
import { dlopen, suffix } from 'node:ffi';

const { lib, functions } = dlopen(`./mylib.${suffix}`, {
  add_i32: { arguments: ['int32', 'int32'], return: 'int32' },
  string_length: { arguments: ['pointer'], return: 'uint64' },
});

console.log(functions.add_i32(20, 22));
```

```cjs
const { dlopen, suffix } = require('node:ffi');

const { lib, functions } = dlopen(`./mylib.${suffix}`, {
  add_i32: { arguments: ['int32', 'int32'], return: 'int32' },
  string_length: { arguments: ['pointer'], return: 'uint64' },
});

console.log(functions.add_i32(20, 22));
```

## `ffi.dlclose(handle)`

<!-- YAML
added: v26.1.0
-->

* `handle` {DynamicLibrary}

关闭一个动态库。

这相当于调用 `handle.close()`。

## `ffi.dlsym(handle, symbol)`

<!-- YAML
added: v26.1.0
-->

* `handle` {DynamicLibrary}
* `symbol` {string}
* 返回：{bigint}

从已加载的库中解析符号地址。

这等价于调用 `handle.getSymbol(symbol)`。

## 类：`DynamicLibrary`

<!-- YAML
added: v26.1.0
-->

表示一个已加载的动态库。

### `new DynamicLibrary(path)`

<!-- YAML
changes:
  - version: v26.10.0
    pr-url: https://github.com/nodejs/node/pull/65909
    description: Library paths inside a mounted virtual file system are now
                 supported.
-->

* `path` {string|null} 动态库的路径，或传入 `null` 以从当前进程映像中解析符号。

加载动态库，但不会急切解析任何函数。

在 Windows 上不支持传入 `null`。

位于已挂载[虚拟文件系统][]中的 `path` 的加载方式与 [`ffi.dlopen()`][] 相同。

```cjs
const { DynamicLibrary, suffix } = require('node:ffi');

const lib = new DynamicLibrary(`./mylib.${suffix}`);
```

### `library.path`

* {string}

用于加载该库的路径。

### `library.functions`

* {Object}

包含先前已解析函数包装器的对象。

### `library.symbols`

* {Object}

包含先前已解析的符号地址（作为 `bigint` 值）的对象。

### `library.close()`

关闭库句柄。

`DynamicLibrary` 实现了显式资源管理协议，因此可以使用 [`using`][] 声明来管理库实例。离开包含作用域时会自动调用 `library.close()`。

```mjs
import { DynamicLibrary, suffix } from 'node:ffi';

{
  using lib = new DynamicLibrary(`./mylib.${suffix}`);
  // 在此处使用 `lib`；代码块退出时会调用 `lib.close()`。
}
```

多次调用 `library.close()`（或多次释放该库）不会产生任何效果。

在库关闭后：

* 已解析的函数包装器会变为无效。
* 进一步的符号与函数解析将抛出异常。
* 已注册的回调将被失效。

关闭库不会使之前导出的回调指针变得安全可复用。Node.js 不会跟踪或撤销已经交给原生代码的回调指针。

如果原生代码在 `library.close()` 之后或在 `library.unregisterCallback(pointer)` 之后仍持有回调指针，那么调用该指针将产生未定义行为，不被允许且很危险：它可能导致进程崩溃、产生不正确的输出，或破坏内存。原生代码必须在库关闭之前，或在回调被取消注册之前停止使用回调地址。

从库的某个活动回调内部调用 `library.close()` 不受支持且危险。回调必须在库被关闭之前返回。

### `library[Symbol.dispose]()` 

<!-- YAML
added: v26.1.0
-->

调用 `library.close()`。这允许 `DynamicLibrary` 实例与 [`using`][] 声明一起使用，以便在包含作用域退出时自动清理。对于已经关闭的库，这是一个空操作。

### `library.getFunction(name, signature)`

* `name` {string}
* `signature` {Object}
* 返回：{Function}

解析一个符号并返回一个可调用的 JavaScript 包装器。

返回的函数具有一个 `.pointer` 属性，其中包含原生函数地址（作为 `bigint`）。

如果同一个符号已经解析过，再次使用不同的签名请求它会抛出异常。使用相同的签名再次请求它会返回同一个函数，从 [`library.functions`][] 中读取它也是如此。

```cjs
const { DynamicLibrary, suffix } = require('node:ffi');

const lib = new DynamicLibrary(`./mylib.${suffix}`);
const add = lib.getFunction('add_i32', {
  arguments: ['int32', 'int32'],
  return: 'int32',
});

console.log(add(20, 22));
console.log(add.pointer);
```

### `library.toFunction(pointer, signature)`

* `pointer` {bigint}
* `signature` {Object}
* 返回：{Function}

为原生函数地址创建可调用的 JavaScript 包装器。指针必须是适合平台指针宽度的正 `bigint`。它可以来自已解析的符号、原生函数返回值或原生内存中存储的函数指针，例如虚函数表条目。

```cjs
const { DynamicLibrary, suffix } = require('node:ffi');

const lib = new DynamicLibrary(`./mylib.${suffix}`);
try {
  const address = lib.getSymbol('add_i32');
  const add = lib.toFunction(address, {
    arguments: ['int32', 'int32'],
    return: 'int32',
  });
  console.log(add(20, 22));
  console.log(add.pointer === address);
} finally {
  lib.close();
}
```

参数和返回值的转换遵守与 `getFunction()` 相同的规则。此方法支持使用平台默认调用约定的固定签名。不支持显式选择调用约定，也不支持按值传递或返回结构体。

每次调用都会创建独立的包装器。可以将多个签名与同一地址关联，但由调用方确保签名正确。除非另行按名称解析了符号，否则这些包装器不会出现在 `library.functions`、`library.getFunctions()`、`library.symbols` 或 `library.getSymbols()` 中。它们使用通用 libffi 调用路径，不使用 Fast API 或 SharedBuffer 调用器。

包装器使关联的库保持存活。在调用 `library.close()` 后调用包装器会抛出 `ERR_FFI_LIBRARY_CLOSED`。创建包装器需要 FFI 权限，即使所用的库在权限撤销前已经打开。

**关联的库无法证明地址的归属或有效性。** Node.js 无法判断指针是否指向可执行代码、是否与签名匹配，或是否仍然有效。传入数据指针、使用错误的签名或调用已经卸载的代码可能导致进程崩溃或内存损坏。

调用方须保持实际代码及调用所用的任何原生对象存活。例如，将 COM 虚函数表中的方法与 `ole32.dll` 关联并不会保留该 COM 对象或实现该方法的模块。调用方须管理其原生引用和生命周期。如果取消注册回调，回调指针的包装器会变得不安全，即使关联的库仍处于打开状态。

### `library.getFunctions([definitions])`

* `definitions` {Object}
* 返回：{Object}

当提供 `definitions` 时，会解析每个具名符号并返回一个包含可调用包装器的对象。

当省略 `definitions` 时，会为该库中已经解析过的所有函数返回包装器。

### `library.getSymbol(name)`

* `name` {string}
* 返回：{bigint}

解析一个符号，并将其原生地址作为 `bigint` 返回。

### `library.getSymbols()`

* 返回：{Object}

返回一个包含所有先前已解析符号地址的对象。

### `library.registerCallback([signature,] callback)`

* `signature` {Object}
* `callback` {Function}
* 返回：{bigint}

创建一个由 JavaScript 函数支撑的原生回调指针。

如果 libffi 无法分配闭包且可执行内存不可用，此方法会抛出 [`ERR_RX_MEMORY_NOT_SUPPORTED`](errors.md#err_rx_memory_not_supported)。其他闭包分配失败会抛出 `ERR_FFI_CALL_FAILED`。特定平台的 libffi 实现可能无需动态生成代码即可提供回调。

当省略 `signature` 时，回调使用默认的 `void ()` 签名。

返回值是回调指针地址（作为 `bigint`）。它可以传递给期望回调指针的原生函数。

只要库还有已注册的回调，就不会被垃圾回收，即使已无 JavaScript 引用。这样可以保证原生代码持有的回调指针一直有效，直到调用 `library.unregisterCallback(pointer)` 或 `library.close()`。不再需要时，请取消注册回调或关闭库，避免库泄漏。

```cjs
const { DynamicLibrary, suffix } = require('node:ffi');

const lib = new DynamicLibrary(`./mylib.${suffix}`);

const callback = lib.registerCallback(
  { arguments: ['int32'], return: 'int32' },
  (value) => value * 2,
);
```

回调受以下限制：

* 它们必须在创建它们的同一系统线程上被调用。
* 它们不能抛出异常。
* 它们不能返回 promise。
* 它们必须返回与声明的返回类型兼容的值。
* 在运行时，它们不能对其所属库调用 `library.close()`。
* 在运行时，它们不能自行注销。

在回调内部关闭其所属库，或在回调执行时从内部对当前执行的回调进行注销，不受支持且危险。这样做可能导致进程崩溃、产生不正确的输出，或破坏内存。

如果运行回调的线程在回调执行期间停止，例如调用 `worker.terminate()`、在 Worker 中调用 `process.exit()` 或主线程退出，仅该线程停止。回调返回到原生代码时不提供值。非 void 返回值会初始化为零，因此原生代码会收到 `0`、`false` 或空指针。如果原生代码未处理该值，例如对返回的空指针解引用，进程可能崩溃。

### `library.unregisterCallback(pointer)`

* `pointer` {bigint}

释放一个先前由 `library.registerCallback()` 创建的回调。

对当前正在执行的回调调用 `library.unregisterCallback(pointer)` 不受支持且危险。回调必须在被注销前返回。

在 `library.unregisterCallback(pointer)` 返回之后，从原生代码调用该回调指针将产生未定义行为，不被允许且很危险：它可能导致进程崩溃、产生不正确的输出，或破坏内存。

### `library.refCallback(pointer)`

* `pointer` {bigint}

强引用由 JavaScript 持有的回调。

如果回调函数在之前调用 `library.unrefCallback(pointer)` 后已经被垃圾回收，则抛出 `ERR_INVALID_ARG_VALUE`，因为已被回收的函数无法再次建立引用。

### `library.unrefCallback(pointer)`

* `pointer` {bigint}

允许该回调被 JavaScript 以弱引用的方式持有。

如果该回调函数随后被垃圾回收，那么后续的原生调用将变成空操作（no-op）。在返回给原生代码之前，非 `void` 的返回值会被初始化为零。

如果回调函数已经被垃圾回收，则抛出 `ERR_INVALID_ARG_VALUE`。

## 调用原生函数

参数转换取决于声明的 FFI 类型。

对于 8 位、16 位和 32 位整数类型以及浮点类型，请传入与声明类型匹配的
JavaScript `number` 值。

对于 64 位整数类型（`int64` 和 `uint64`），请传入声明类型范围内的 JavaScript `bigint` 值或安全整数 `number` 值。
对于 `int64`，数值须在 `Number.MIN_SAFE_INTEGER` 和 `Number.MAX_SAFE_INTEGER` 之间，包含两端。对于 `uint64`，数值须在 `0` 和 `Number.MAX_SAFE_INTEGER` 之间，包含两端。这样就可以传入 `buffer.byteLength` 等缓冲区长度，无需显式调用 `BigInt()` 转换。
对于 JavaScript 安全整数范围之外的整数，请使用 `bigint`。

无效参数（包括小数、`NaN`、无穷值和超出上述范围的值）会抛出 `ERR_INVALID_ARG_VALUE`。64 位整数类型的返回值始终以 `bigint` 公开。

指针类参数：

* `null` 和 `undefined` 会作为空指针传入。
* `string` 值会被复制为临时的 NUL 终止 UTF-8 字符串，持续时间仅为该调用期间。
* `Buffer`、类型化数组（typed arrays）以及 `DataView` 实例会传入指向其底层内存的指针。
* `ArrayBuffer` 会传入指向其底层内存的指针。
* `bigint` 值会以原始指针地址的形式传入。

指针返回值将以 `bigint` 地址形式暴露。

## 调用路径

通过 [`ffi.dlopen()`][]、[`library.getFunction`][] 或 [`library.getFunctions`][] 解析符号时，Node.js 会为返回的包装器选择三种原生调用路径之一。选择依据是声明的签名、当前平台以及当前进程的功能。选择只会在创建函数时进行，无法配置，也无法从 JavaScript 观察到。

每种调用路径都旨在接受相同的 JavaScript 值、执行相同的验证并抛出相同的错误，以便应用无需了解特定函数使用了哪种调用路径。它们在每次调用所执行的工作量上有所不同。这些路径的存在是为了让常见签名能够以尽可能低的开销调用，同时确保所有受支持的签名都能正常工作。

Node.js 按以下顺序尝试调用路径，并使用第一个支持该签名的路径：

1. [Fast API 调用路径][]，允许优化后的 JavaScript 通过为每个签名生成的跳板直接调用原生符号。
2. [共享缓冲区调用路径][]，通过预分配缓冲区传递参数，而不是在每次调用时都跨越 JavaScript 和 C++ 边界转换每个参数。
3. [通用调用路径][]，在 C++ 中转换每个参数，并通过 `libffi` 调用符号。此路径支持所有签名。

贡献者指南 [FFI Fast API 内部实现][]详细介绍了这些调用路径的实现。

### Fast API 调用路径

Fast API 调用路径会将包装器绑定为 V8 Fast API 函数。当调用包装器的 JavaScript 代码经过 V8 优化后，调用会从优化后的代码直接进入一个小型原生跳板。Node.js 会在创建函数时针对确切的签名生成这个跳板。该跳板会将参数移入原生符号所需的寄存器，并调用该符号。对于标量入口点，C++ 不会进行中间参数转换。

此路径上的函数也保留了常规原生入口点。来自 V8 尚未优化或已被 V8 反优化的代码的调用会使用该入口点，其行为与[通用调用路径][]相同。调用方对此无感知。

类似指针的参数会在跳板运行前于 JavaScript 中进行准备：

* `null` 和 `undefined` 会变为 null 指针。
* `string` 值会在调用期间复制到临时的 NUL 终止 UTF-8 缓冲区中。
* `Buffer`、typed array、`DataView` 和 `ArrayBuffer` 值会转换为原始指针 `bigint` 值，除非下文所述的备用入口点处理这些值。
* `bigint` 值会原样传递。

对于具有单个 `pointer`、`buffer` 或 `arraybuffer` 参数的签名，Node.js 还会创建一个备用 Fast API 入口点，该入口点直接接收 `Buffer`、typed array、`DataView` 和 `ArrayBuffer` 值。如果参数是这类值，JavaScript 包装器会分派到该入口点，而原生辅助函数会从后备存储中提取指针，而不是在 JavaScript 中转换该值。

函数仅在满足以下所有条件时使用此调用路径：

* 进程运行在受支持的 64 位架构上：AArch64、x86-64、PPC64LE、LoongArch64、RISC-V 64 或 s390x。32 位平台和大端序 PPC64 始终使用其他调用路径。
* 进程能够分配可执行内存。Node.js 对每个进程检查一次能否分配内存并将其标记为可执行。如果检查失败，创建满足其他条件的函数时会抛出 [`ERR_RX_MEMORY_NOT_SUPPORTED`](errors.md#err_rx_memory_not_supported)。
* 返回类型和所有参数类型均不是 `function`。
* 签名最多有 8 个参数，并且每个参数都能放入当前平台上 trampoline 可用的参数寄存器中。需要通过原生栈传递的参数不受支持。

寄存器限制因平台而异。整数和类指针参数共用一组寄存器，浮点参数共用另一组寄存器。各架构的限制列在 [Type names][] 中。

Fast API 的类型、参数上限或平台不支持某个签名时，不会报错。函数会通过下一个支持该签名的调用路径创建。仅在确认签名和平台满足条件后，才检查可执行内存是否可用。缺少该能力时不会选择其他调用路径。

### 共享缓冲区调用路径

共享缓冲区调用路径用于 Fast API 调用路径不支持的签名。创建函数时，Node.js 会为每个函数分配一个小型缓冲区，其中包含一个用于返回值的 8 字节槽位，以及每个参数各一个 8 字节槽位。每次调用时，JavaScript 包装器都会验证参数，将它们写入各自的槽位，通过 `libffi` 调用原生符号而不传递任何 JavaScript 参数，然后再从缓冲区读取返回值。这样可以避免在 JavaScript 与 C++ 边界之间逐个转换参数。

函数在满足以下所有条件时会使用此调用路径：

* 对于该签名，Fast API 调用路径不可用。
* 主机为小端序。
* 签名至少有一个参数。零参数函数无法从共享缓冲区中获益，因此会改用其他调用路径。

此路径支持所有类型名称，且参数数量没有限制。

类指针参数（`pointer`、`string`、`buffer`、`arraybuffer` 和 `function`）只有在值为 `bigint`、`null` 或 `undefined` 时才会写入共享缓冲区。当调用向类指针参数传递字符串、`Buffer`、typed array、`DataView` 或 `ArrayBuffer` 时，该次调用会交由[通用调用路径][]处理，并由其在 C++ 中执行转换。函数本身仍会在后续调用中使用共享缓冲区调用路径。

每个函数都有自己的私有共享缓冲区。同一函数的重入调用（例如来自 FFI 回调的调用）是安全的，因为原生侧会在调用符号前将参数从缓冲区复制出来。

### 通用调用路径

通用调用路径会在 C++ 中将每个 JavaScript 参数转换为其原生表示，并通过 `libffi` 调用符号。它支持 `node:ffi` 接受的所有签名，也是其他调用路径复现参数验证和错误行为时所依据的参考实现。

当 Fast API 调用路径不可用，且主机为大端序或签名没有参数时，函数会直接在此调用路径上创建。

通用调用路径还负责处理由其他调用路径转交的单次调用，例如 Fast API 函数未优化或反优化调用点的调用，以及传递非 `bigint` 类指针值的共享缓冲区调用。

使用 [`library.registerCallback()`][] 创建的回调始终通过 `libffi` 闭包实现。它们独立于任何函数所使用的调用路径。

## 原始内存访问辅助函数

以下辅助函数在原生指针处读取和写入原语值，且可以选择带字节偏移：

* `ffi.getInt8(pointer[, offset])`
* `ffi.getUint8(pointer[, offset])`
* `ffi.getInt16(pointer[, offset])`
* `ffi.getUint16(pointer[, offset])`
* `ffi.getInt32(pointer[, offset])`
* `ffi.getUint32(pointer[, offset])`
* `ffi.getInt64(pointer[, offset])`
* `ffi.getUint64(pointer[, offset])`
* `ffi.getFloat32(pointer[, offset])`
* `ffi.getFloat64(pointer[, offset])`
* `ffi.setInt8(pointer, offset, value)`
* `ffi.setUint8(pointer, offset, value)`
* `ffi.setInt16(pointer, offset, value)`
* `ffi.setUint16(pointer, offset, value)`
* `ffi.setInt32(pointer, offset, value)`
* `ffi.setUint32(pointer, offset, value)`
* `ffi.setInt64(pointer, offset, value)`
* `ffi.setUint64(pointer, offset, value)`
* `ffi.setFloat32(pointer, offset, value)`
* `ffi.setFloat64(pointer, offset, value)`

这些辅助函数执行直接的内存读取和写入。`pointer` 必须是一个
`bigint`，指向有效的可读或可写的原生内存。若提供 `offset`，则将其解释为相对于
`pointer` 的字节偏移。

用于读取的辅助函数会对 8 位、16 位和 32 位整数类型以及浮点类型返回 JavaScript 的
`number` 值。对于 64 位整数类型，它们返回 `bigint` 值。

用于写入的辅助函数需要显式的字节偏移，并在写入内存之前将提供的 JavaScript 值
与目标原生类型进行校验。
对于 `setInt64()` 和 `setUint64()`，直接接受 `bigint` 值；
数值输入必须是 JavaScript 安全整数范围内的整数。

```cjs
const {
  getInt32,
  setInt32,
} = require('node:ffi');

setInt32(ptr, 0, 42);
console.log(getInt32(ptr, 0));
```

与本模块中的其他“原始内存”辅助函数一样，这些 API 不会跟踪
所有权、边界或生命周期。传入无效指针、使用错误的偏移，或通过已经过期的指针写入，
都可能破坏内存或导致进程崩溃。

## 读取 NUL 终止的 UTF-8 字符串

<!-- YAML
added: v26.1.0
-->

* 偏移量 {bigint}
* 返回值：{string|null}

从原生内存读取一个 NUL 终止的 UTF-8 字符串。

如果 偏移量 为 0，则返回 null。

此函数不会验证 偏移量 是否指向可读取的内存，也不会验证其指向的数据是否以 NUL 终止。
传入无效指针、指向已释放内存的指针，或指向不包含终止 NUL 字节的字节序列，
可能读取到无关的内存、导致进程崩溃，或产生截断/乱码的输出。

```cjs
const { toString } = require('node:ffi');

const value = toString(ptr);
```

## 从原生内存创建 Buffer

<!-- YAML
added: v26.1.0
-->

* `pointer` {bigint}
* `length` {number}
* `copy` {boolean} 当 `false` 时，创建零拷贝视图。**默认：** `true`。
* 返回：{Buffer}

从原生内存创建一个 Buffer。

当 `copy` 为 `true` 时，返回的 `Buffer` 拥有其自身拷贝的内存。
当 `copy` 为 `false` 时，返回的 `Buffer` 将直接引用原始的原生内存。

使用 `copy: false` 是一个零拷贝“逃生通道”。返回的 `Buffer` 是对外部内存的可写视图，
因此在 JavaScript 中的写入会直接更新原始的原生内存。
调用者必须保证：

* `pointer` 在返回的 `Buffer` 的整个生命周期内保持有效。
* `length` 始终位于已分配的原生区域范围内。
* 当 JavaScript 仍在使用 `Buffer` 时，不会有原生代码释放或重新分配该内存用途。
* 必须遵守内存保护。例如，只读内存页不得写入。

如果无法满足这些保证，读取或写入 `Buffer` 可能会破坏内存或导致进程崩溃。

## 从原生内存创建 ArrayBuffer

<!-- YAML
added: v26.1.0
-->

* `pointer` {bigint}
* `length` {number}
* `copy` {boolean} 当 `false` 时，创建零拷贝视图。**默认：** `true`。
* 返回：{ArrayBuffer}

从原生内存创建一个 ArrayBuffer。

当 `copy` 为 `true` 时，返回的 `ArrayBuffer` 包含已拷贝的字节。
当 `copy` 为 `false` 时，返回的 `ArrayBuffer` 直接引用原始的原生内存。

此处同样适用为
[`ffi.toBuffer(pointer, length, copy)`][] 描述的生命周期和边界要求。
当 `copy: false` 时，返回的 `ArrayBuffer` 是对外部内存的零拷贝视图，
且仅在该内存保持已分配、布局不变且对整个暴露范围都有效时才是安全的。

## 将字符串复制到原生内存

<!-- YAML
added: v26.1.0
-->

* `string` {string}
* `pointer` {bigint}
* `length` {number}
* `encoding` {string} **默认：** `'utf8'`。

将一个 JavaScript 字符串复制到原生内存，并追加一个结尾 NUL 终止符。

`length` 必须足以容纳完整的已编码字符串以及后续的 NUL 终止符。
对于 UTF-16 和 UCS-2 编码，结尾终止符使用两个零字节。

`pointer` 必须指向可写的原生内存，并且可用存储至少为 `length` 字节。
此函数不会自行分配内存。

`string` 必须是一个 JavaScript 字符串。`encoding` 必须是一个字符串。

## `ffi.exportBuffer(buffer, pointer, length)`

<!-- YAML
added: v26.1.0
-->

* `buffer` {Buffer}
* `pointer` {bigint}
* `length` {number}

将字节从一个 `Buffer` 复制到原生内存。

`length` 至少必须等于 `buffer.length`。

`pointer` 必须指向可写的原生内存，并且可用存储至少为 `length` 字节。
此函数不会自行分配内存。

`buffer` 必须是一个 Node.js `Buffer`。

## `ffi.exportArrayBuffer(arrayBuffer, pointer, length)`

<!-- YAML
added: v26.1.0
-->

* `arrayBuffer` {ArrayBuffer}
* `pointer` {bigint}
* `length` {number}

将 `ArrayBuffer` 中的字节复制到本机内存。

`length` 必须至少等于 `arrayBuffer.byteLength`。

`pointer` 必须指向可写的本机内存，并且可用存储空间必须至少为 `length` 个字节。
此函数不会自行分配内存。

## `ffi.exportArrayBufferView(arrayBufferView, pointer, length)`

<!-- YAML
added: v26.1.0
-->

* `arrayBufferView` {ArrayBufferView}
* `pointer` {bigint}
* `length` {number}

将字节从一个 `ArrayBufferView` 复制到原生内存。

`length` 至少必须等于 `arrayBufferView.byteLength`。

`pointer` 必须指向可写的原生内存，并且可用存储至少为 `length` 字节。
此函数不会自行分配内存。

## `ffi.getRawPointer(source)`

<!-- YAML
added: v26.1.0
-->

* `source` {Buffer|ArrayBuffer|SharedArrayBuffer|ArrayBufferView}
* 返回值：{bigint}

返回由 JavaScript 管理的字节存储的原始内存地址。

这不安全且危险。如果底层内存被分离、重新调整大小、传递到别处或以其他方式失效，返回的指针可能会变得无效。
使用过期指针可能导致内存损坏或进程崩溃。

## `ffi.getCurrentEventLoop()`

<!-- YAML
added: v26.6.0
-->

* 返回：{bigint}

返回当前线程的 `uv_loop_t` 地址，类型为 `bigint`。

返回的地址对应当前 Node.js 环境。在主线程中，这就是主线程事件循环。在工作线程中，这就是该工作线程的事件循环。

这不安全且危险。返回的指针仅在当前环境的生命周期内有效。在环境退出后使用它，或者从假定不同线程或生命周期的原生代码中使用它，都可能导致进程崩溃或内存损坏。

## 安全说明

`node:ffi` 模块不会跟踪指针有效性、内存所有权或原生对象的生命周期。

特别是：

* 不要从已释放的内存中读取或写入。
* 原生内存释放后，不要在零拷贝视图上继续使用。
* 不要为原生符号声明不正确的签名。
* 当原生代码可能仍会调用回调时，不要取消注册回调。
* 不要在调用 `library.close()` 后，或在调用 `library.unregisterCallback(pointer)` 后再调用回调指针。
* 不要假设未定义的回调行为不会崩溃进程、产生错误输出或破坏内存。
* 不要假设指针返回值意味着所有权；调用者是否必须释放该返回地址完全取决于原生 API。

作为一般规则，除非必须要零拷贝访问，否则请优先使用拷贝值，并在原生侧保持回调和指针生命周期的显式管理。

[FFI Fast API internals]: https://github.com/nodejs/node/blob/HEAD/doc/contributing/ffi-fast-api-internals.md
[Fast API call path]: #fast-api-call-path
[Permission Model]: permissions.md#permission-model
[`--allow-ffi`]: cli.md#--allow-ffi
[`ffi.dlopen()`]: #ffidlopenpath-definitions
[`ffi.toBuffer(pointer, length, copy)`]: #ffitobufferpointer-length-copy
[`library.functions`]: #libraryfunctions
[`library.getFunction()`]: #librarygetfunctionname-signature
[`library.getFunctions()`]: #librarygetfunctionsdefinitions
[`library.registerCallback()`]: #libraryregistercallbacksignature-callback
[`using`]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/using
[call paths]: #call-paths
[generic call path]: #generic-call-path
[shared buffer call path]: #shared-buffer-call-path
[type names]: #type-names
[virtual file system]: vfs.md
