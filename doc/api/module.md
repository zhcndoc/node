# 模块：`node:module` API

<!--introduced_in=v12.20.0-->

> 稳定性：2 - 稳定

<!-- source_link=lib/module.js -->

`node:module` 模块提供了用于与 Node.js 模块系统交互的实用工具。

可以通过以下方式访问：

```mjs
import module from 'node:module';
```

## 类：`Module`

<!-- YAML
added: v0.3.5
-->

[CommonJS][] 模块中的 `module` 对象是此类的实例。

参见 CommonJS 文档中的[ `module` 对象][]。

## `module.builtinModules`

<!-- YAML
added:
  - v9.3.0
  - v8.10.0
  - v6.13.0
changes:
  - version: v23.5.0
    pr-url: https://github.com/nodejs/node/pull/56185
    description: 此列表现在也包含仅前缀模块。
-->

* 类型：{string\[]}

Node.js 提供的所有模块的名称列表。

```mjs
import { builtinModules } from 'node:module';
console.log(builtinModules.filter((name) => name.startsWith('path')));
// Prints: [ 'path', 'path/posix', 'path/win32' ]
```

要测试模块名称是否对应内置模块，请使用
[`module.isBuiltin()`][]。

## `module.createRequire(filename)`

<!-- YAML
added: v12.2.0
-->

* `filename` {string|URL} 用于构造 require 函数的文件名。必须是文件 URL 对象、文件 URL 字符串或绝对路径字符串。
* 返回：{require} Require 函数

```mjs
import { createRequire } from 'node:module';
const require = createRequire(import.meta.url);

// sibling-module.js 是一个 CommonJS 模块。
const siblingModule = require('./sibling-module');
```

## `module.clearCache(specifier, options)`

<!-- YAML
added: REPLACEME
-->

> 稳定性：1.0 - 处于开发初期

* `specifier` {string|URL} 模块说明符，与传给 `import()` 或 `require()` 的形式相同。`resolver` 为 `'require'` 时，必须是 `require()` 能接受的路径或标识符字符串。在 `resolver: 'require'` 时传入 `URL` 对象会抛出 `ERR_INVALID_ARG_TYPE`。
* `options` {Object} 必填。
  * `parentURL` {string|URL} 必填。解析说明符时所用的父模块 URL。父模块的身份是解析缓存键的一部分。CommonJS 传入 `pathToFileURL(__filename)`，ES 模块传入 `import.meta.url`。
  * `resolver` {string} 必填。指定解析方式，必须为 `'import'` 或 `'require'`。
  * `importAttributes` {Object} 可选的导入属性。仅在 `resolver` 为 `'import'` 时生效。

清除模块的解析缓存和模块缓存。这支持类似 CommonJS 中删除 `require.cache` 的重新加载方式，适合模块热重载。

`options.parentURL` 和 `options.resolver` 都是必填项。`clearCache` 只会使解析到的模块失效，不会递归清除依赖。需要重新加载整个模块图时，调用方须自行追踪并清除每个模块。

先用选定的 `resolver` 解析说明符，再从 Node.js 的所有相关内部缓存移除已解析模块，包括 CommonJS `require` 缓存、CommonJS 解析缓存、ESM 解析缓存和 ESM 加载缓存。`resolver` 为 `'import'` 时，`importAttributes` 是 ESM 解析缓存键的一部分，因此仅移除完全匹配 `(specifier, parentURL, importAttributes)` 的解析记录。如果解析结果为 `file:` URL，同一文件路径的缓存模块任务都会清除，即便 URL 查询参数或片段不同。例如，清除 `'./mod.mjs?v=1'` 也会清除 `'./mod.mjs?v=2'` 以及解析到同一文件的其他查询参数或片段变体。

`resolver` 为 `'require'` 时，还会清除所解析模块所属软件包的 `package.json` 缓存，以便下次解析时使用更新后的 exports 和 imports 条件。

清除模块时会保留依赖模块的缓存条目。使用 `resolver: 'import'` 时，只有精确匹配 `(specifier, parentURL, importAttributes)` 的解析缓存条目会被删除，其他解析到同一目标的说明符仍保留解析缓存。模块缓存会按解析后的文件路径清除，因此指向同一文件的说明符下次导入时会重新执行该模块。

#### 内存保留与静态导入

`clearCache()` 是实验性功能，尚不能释放 ES 模块的所有内部引用。在 V8 完成相应修改前，一些引用会被保留。只要执行导入的模块图仍存活，已清除的 ES 模块可能无法完全回收。这些 V8 模块图引用不会保留 CommonJS 模块。

`clearCache` 只会移除 Node.js 内部缓存中的引用，包括 ESM 加载缓存、解析缓存、CommonJS `require.cache` 和相关结构。它**不会**影响用户模块创建的引用，例如静态 `import` 创建的引用。如果一个模块导入另一个，`clearCache` 无法清理该连接，只会清除 Node.js 内部缓存指向用户模块的引用。

当存活的父模块 P 通过已经执行的顶层 `import … from '…'` 语句**静态导入**模块 M 时，引擎会在 P 的编译后模块记录中保留对 M 模块记录的强引用。调用 `clearCache(M)` 无法断开该引用。因此：

* 只要 P 仍然存活，M 的旧实例就**保留在内存中**，不受清除与重新导入次数影响。
* 清除后调用新的 `import(M)` 会创建一个**独立**模块实例，供后续导入者使用。P 继续使用原有实例，两个实例会同时存在。
* 这是**有上限的**内存保留。对每个仍存活的静态父模块，每个已清除的模块保留一个旧实例。反复清除和重新导入不会使其无限增长。

对于**动态导入**的模块，例如没有仍存活的静态父模块保留 `await import('./M.mjs')` 结果时，在 `clearCache` 从 Node.js 缓存移除模块，且所有 JavaScript 引用（如保存的命名空间对象）均已释放后，旧模块即可被垃圾回收。

对于需要热重载的 ES 模块，建议采用不同的 URL 查询参数区分版本，使每个版本都有不同的模块 URL，并使用动态导入：

#### ECMA-262 规范注意事项

清除模块缓存后，重新导入完全相同的 `(specifier, parentURL, importAttributes)` 元组，会违反 ECMA-262 宿主钩子 [`HostLoadImportedModule`][] 的幂等要求。该钩子要求给定引用方的同一模块请求总是返回相同的 Module Record。违反此要求会导致未定义的行为，例如进程崩溃。为符合规范，请用不同的 URL 查询参数区分每次重新加载的请求：

```mjs
import { clearCache } from 'node:module';
import { watch } from 'node:fs';

let version = 0;
const base = new URL('./app.mjs', import.meta.url);

watch(base, async () => {
  // Clear the module cache for the previous version.
  clearCache(new URL(`${base.href}?v=${version}`), {
    parentURL: import.meta.url,
    resolver: 'import',
  });
  version++;
  // Re-import with a new search parameter — this is a distinct module request
  // and does not violate the ECMA-262 invariant.
  const mod = await import(`${base.href}?v=${version}`);
  console.log('reloaded:', mod);
});
```

#### 示例

相对说明符以 `parentURL` 为基准解析，不使用进程的当前工作目录：

```mjs
import { clearCache } from 'node:module';

// Resolves to the `mod.mjs` sibling of *this* module, then clears it.
await import('./mod.mjs');
clearCache('./mod.mjs', {
  parentURL: import.meta.url,
  resolver: 'import',
});
await import('./mod.mjs'); // re-executes the module
```

```cjs
const { clearCache } = require('node:module');
const { pathToFileURL } = require('node:url');

require('./mod.js');

clearCache('./mod.js', {
  parentURL: pathToFileURL(__filename),
  resolver: 'require',
});
require('./mod.js'); // eslint-disable-line node-core/no-duplicate-requires
// re-executes the module
```

裸说明符的解析方式与从 `parentURL` 调用 `import` 或 `require` 相同，包括 `node_modules` 查找和 `package.json` 的 `"exports"`：

```mjs
import { clearCache } from 'node:module';

await import('some-package');
clearCache('some-package', {
  parentURL: import.meta.url,
  resolver: 'import',
});
await import('some-package'); // re-executes the package entry point
```

绝对 `file:` URL 仍需要提供 `parentURL` 和 `resolver`。URL 用作缓存键。如果加载器需要再次解析，例如使用自定义钩子时，会用到 `parentURL`：

```mjs
import { clearCache } from 'node:module';

const url = new URL('./mod.mjs', import.meta.url);
await import(url);
clearCache(url, {
  parentURL: import.meta.url,
  resolver: 'import',
});
await import(url); // re-executes the module
```

在测试之间重新加载 CommonJS 模块。对于 ESM，应使用不同的 URL 查询参数，参见[ECMA-262 规范注意事项][ECMA-262 spec considerations]：

```cjs
const { clearCache } = require('node:module');
const { pathToFileURL } = require('node:url');

function loadFresh() {
  clearCache('./app.js', {
    parentURL: pathToFileURL(__filename),
    resolver: 'require',
  });
  return require('./app.js');
}

const first = loadFresh();
const second = loadFresh();
// `first` and `second` are independently evaluated copies.
```

## `module.findPackageJSON(specifier[, base])`

<!-- YAML
added:
  - v23.2.0
  - v22.14.0
-->

> 稳定性：1.1 - 积极开发中

* `specifier` {string|URL} 要检索其 `package.json` 的模块的标识符。当传递_裸标识符_时，返回包根目录处的 `package.json`。当传递_相对标识符_或_绝对标识符_时，返回最近的父级 `package.json`。
* `base` {string|URL} 包含模块的绝对位置（`file:` URL 字符串或文件系统路径）。对于 CJS，使用 `__filename`（不是 `__dirname`！）；对于 ESM，使用 `import.meta.url`。如果 `specifier` 是 `绝对标识符`，则无需传递它。
* 返回：{string|undefined} 如果找到 `package.json` 则返回路径。当 `specifier` 是一个包时，返回包的根 `package.json`；当是相对或未解析时，返回最接近 `specifier` 的 `package.json`。

> **注意**：不要使用此方法来尝试确定模块格式。有许多因素会影响该确定；package.json 的 `type` 字段是_最不_确定的（例如文件扩展名优先于它，而加载器钩子优先于该字段）。

> **注意**：目前这仅利用内置的默认解析器；如果注册了 [`resolve` 自定义钩子][resolve 钩子]，它们不会影响解析。这将来可能会改变。

```text
/path/to/project
  ├ packages/
    ├ bar/
      ├ bar.js
      └ package.json // 名称 = '@foo/bar'
    └ qux/
      ├ node_modules/
        └ some-package/
          └ package.json // 名称 = 'some-package'
      ├ qux.js
      └ package.json // 名称 = '@foo/qux'
  ├ main.js
  └ package.json // 名称 = '@foo'
```

```mjs
// /path/to/project/packages/bar/bar.js
import { findPackageJSON } from 'node:module';

findPackageJSON('..', import.meta.url);
// '/path/to/project/package.json'
// 当传递绝对标识符时结果相同：
findPackageJSON(new URL('../', import.meta.url));
findPackageJSON(import.meta.resolve('../'));

findPackageJSON('some-package', import.meta.url);
// '/path/to/project/packages/bar/node_modules/some-package/package.json'
// 当传递绝对标识符时，如果解析的模块位于具有嵌套 `package.json` 的子文件夹内，可能会得到不同的结果。
findPackageJSON(import.meta.resolve('some-package'));
// '/path/to/project/packages/bar/node_modules/some-package/some-subfolder/package.json'

findPackageJSON('@foo/qux', import.meta.url);
// '/path/to/project/packages/qux/package.json'
```

```cjs
// /path/to/project/packages/bar/bar.js
const { findPackageJSON } = require('node:module');
const { pathToFileURL } = require('node:url');
const path = require('node:path');

findPackageJSON('..', __filename);
// '/path/to/project/package.json'
// 当传递绝对标识符时结果相同：
findPackageJSON(pathToFileURL(path.join(__dirname, '..')));

findPackageJSON('some-package', __filename);
// '/path/to/project/packages/bar/node_modules/some-package/package.json'
// 当传递绝对标识符时，如果解析的模块位于具有嵌套 `package.json` 的子文件夹内，可能会得到不同的结果。
findPackageJSON(pathToFileURL(require.resolve('some-package')));
// '/path/to/project/packages/bar/node_modules/some-package/some-subfolder/package.json'

findPackageJSON('@foo/qux', __filename);
// '/path/to/project/packages/qux/package.json'
```

## `module.isBuiltin(moduleName)`

<!-- YAML
added:
  - v18.6.0
  - v16.17.0
-->

* `moduleName` {string} 模块名称
* 返回：{boolean} 如果模块是内置的则返回 true，否则返回 false

```mjs
import { isBuiltin } from 'node:module';
isBuiltin('node:fs'); // true
isBuiltin('fs'); // true
isBuiltin('wss'); // false
```

## `module.registerHooks(options)`

<!-- YAML
added:
  - v23.5.0
  - v22.15.0
changes:
  - version:
    - v25.4.0
    - v24.13.1
    pr-url: https://github.com/nodejs/node/pull/60960
    description: 同步和线程内钩子现在是发布候选状态。
-->

> 稳定性：1.2 - 发布候选

* `options` {Object}
  * `load` {Function|undefined} 参见[加载钩子][]。**默认值：** `undefined`。
  * `resolve` {Function|undefined} 参见[解析钩子][]。**默认值：** `undefined`。
* 返回：{Object} 包含以下属性的对象：
  * `deregister()` {Function} 移除已注册的钩子，使其不再被调用。否则，钩子会在运行中的进程的整个生命周期内保留。
  * `[Symbol.dispose]` {Function} 与 `deregister` 相同。

注册用于自定义 Node.js 模块解析和加载行为的[钩子][hooks]。请参阅[自定义钩子][Customization hooks]。返回的对象可用于[取消注册钩子][deregistration of customization hooks]。

## `module.stripTypeScriptTypes(code[, options])`

<!-- YAML
added:
  - v23.2.0
  - v22.13.0
changes:
  - version: v27.0.0-alpha.0.4.0
    pr-url: https://github.com/nodejs/node/pull/68094
    description: This API is no longer experimental.
  - version: v26.0.0
    pr-url: https://github.com/nodejs/node/pull/61803
    description: Removed `transform` and `sourceMap` options.
-->

> 稳定性：2 - 稳定

* `code` {string} 要从中剥离类型注解的代码。
* `options` {Object}
  * `mode` {string} **默认值：** `'strip'`。可能的值有：
    * `'strip'` 仅剥离类型注解，而不执行 TypeScript 功能的转换。
  * `sourceUrl` {string} 指定源代码映射中使用的源 URL。
* 返回：{string} 剥离了类型注解的代码。

`module.stripTypeScriptTypes()` 从 TypeScript 代码中移除类型注解。它可用于在使用 `vm.runInContext()` 或 `vm.compileFunction()` 运行 TypeScript 代码之前剥离类型注解。

默认情况下，如果代码包含需要转换的 TypeScript 功能（例如 `enum`），它将抛出错误。有关更多信息，请参阅[类型剥离][]。

_警告_：由于 TypeScript 解析器的变化，此函数的输出不应被视为在 Node.js 版本之间稳定。

```mjs
import { stripTypeScriptTypes } from 'node:module';
const code = 'const a: number = 1;';
const strippedCode = stripTypeScriptTypes(code);
console.log(strippedCode);
// 打印：const a         = 1;
```

```cjs
const { stripTypeScriptTypes } = require('node:module');
const code = 'const a: number = 1;';
const strippedCode = stripTypeScriptTypes(code);
console.log(strippedCode);
// 打印：const a         = 1;
```

如果提供了 `sourceUrl`，它将作为注释附加在输出的末尾：

```mjs
import { stripTypeScriptTypes } from 'node:module';
const code = 'const a: number = 1;';
const strippedCode = stripTypeScriptTypes(code, { mode: 'strip', sourceUrl: 'source.ts' });
console.log(strippedCode);
// Prints: const a         = 1;\n\n//# sourceURL=source.ts
```

```cjs
const { stripTypeScriptTypes } = require('node:module');
const code = 'const a: number = 1;';
const strippedCode = stripTypeScriptTypes(code, { mode: 'strip', sourceUrl: 'source.ts' });
console.log(strippedCode);
// Prints: const a         = 1;\n\n//# sourceURL=source.ts
```

## `module.syncBuiltinESMExports()`

<!-- YAML
added: v12.12.0
-->

`module.syncBuiltinESMExports()` 方法更新所有内置 [ES 模块][] 的实时绑定，以匹配 [CommonJS][] 导出的属性。它不会从 [ES 模块][] 中添加或移除导出名称。

```js
const fs = require('node:fs');
const assert = require('node:assert');
const { syncBuiltinESMExports } = require('node:module');

fs.readFile = newAPI;

delete fs.readFileSync;

function newAPI() {
  // ...
}

fs.newAPI = newAPI;

syncBuiltinESMExports();

import('node:fs').then((esmFS) => {
  // 它将现有的 readFile 属性与新值同步
  assert.strictEqual(esmFS.readFile, newAPI);
  // readFileSync 已从所需的 fs 中删除
  assert.strictEqual('readFileSync' in fs, false);
  // syncBuiltinESMExports() 不会从 esmFS 中删除 readFileSync
  assert.strictEqual('readFileSync' in esmFS, true);
  // syncBuiltinESMExports() 不会添加名称
  assert.strictEqual(esmFS.newAPI, undefined);
});
```

## 模块编译缓存

<!-- YAML
added: v22.1.0
changes:
  - version: v22.8.0
    pr-url: https://github.com/nodejs/node/pull/54501
    description: 添加用于运行时访问的初始 JavaScript API。
-->

可以使用 [`module.enableCompileCache()`][] 方法或 [`NODE_COMPILE_CACHE=dir`][] 环境变量启用模块编译缓存。启用后，每当 Node.js 编译 CommonJS、ECMAScript 模块、TypeScript 模块或 WebAssembly 模块时，都会使用保存在指定目录中的 [V8 磁盘代码缓存][V8 code cache]加速编译。
这可能会减慢模块图的首次加载，但如果模块内容未更改，后续加载同一模块图时可能会显著提速。

要清理磁盘上生成的编译缓存，只需删除缓存目录即可。下次使用同一目录进行编译缓存存储时，将重新创建该缓存目录。为避免用过期缓存填满磁盘，建议使用 [`os.tmpdir()`][] 下的目录。如果通过调用 [`module.enableCompileCache()`][] 启用编译缓存而未指定 `directory`，Node.js 将使用 [`NODE_COMPILE_CACHE=dir`][] 环境变量（如果已设置），否则默认为 `path.join(os.tmpdir(), 'node-compile-cache')`。要定位正在运行的 Node.js 实例使用的编译缓存目录，请使用 [`module.getCompileCacheDir()`][]。

启用的模块编译缓存可以通过 [`NODE_DISABLE_COMPILE_CACHE=1`][] 环境变量禁用。当编译缓存导致意外或不需要的行为（例如测试覆盖率不够精确）时，这可能很有用。

目前，当启用编译缓存且模块被重新加载时，代码缓存会立即从编译后的代码生成，但只会在 Node.js 实例即将退出时写入磁盘。这可能会发生变化。[`module.flushCompileCache()`][] 方法可用于确保累积的代码缓存被刷新到磁盘，以防应用程序想要生成其他 Node.js 实例并让它们在主进程退出之前很久就共享缓存。

磁盘上的编译缓存布局是实现细节，不应依赖。生成的编译缓存通常仅在同一版本的 Node.js 中可重用，不应假设在不同版本的 Node.js 之间兼容。

### 编译缓存的便携性

默认情况下，当被缓存模块的绝对路径更改时，缓存会失效。为了在项目目录移动后保持缓存工作，请启用便携编译缓存。这允许以前编译的模块在不同的目录位置之间重用，只要相对于缓存目录的布局保持不变。这将尽力而为。如果 Node.js 无法计算模块相对于缓存目录的位置，则该模块将被缓存。

便携缓存也不会按用户拆分：在具有 uid 的平台上，非便携缓存的缓存子目录会附加创建该缓存的用户的 uid，因此只有该用户可以找到它；而便携缓存对所有用户使用相同的子目录。这样，生成一次的缓存（例如在构建时生成，然后以只读方式随应用程序一起发布）就可以供运行代码的任何人读取；无法写入该目录的用户仍然可以读取它，而写入失败只意味着模块会再次编译。

有两种方法可以启用便携模式：

1. 使用 [`module.enableCompileCache()`][] 中的便携选项：

   ```js
   // 非便携缓存（默认）：如果项目被移动，缓存将失效
   module.enableCompileCache({ directory: '/path/to/cache/storage/dir' });

   // 便携缓存：项目移动后缓存仍然有效
   module.enableCompileCache({ directory: '/path/to/cache/storage/dir', portable: true });
   ```

2. 设置环境变量：[`NODE_COMPILE_CACHE_PORTABLE=1`][]

<a id="webassembly-modules-in-the-compile-cache"></a>

### 编译缓存中的 WebAssembly 模块

对于通过 ES 模块集成加载的 WebAssembly 模块，编译缓存存储 V8 在编译时为该模块生成的机器代码。V8 只序列化其优化编译器所生成的代码。默认情况下，WebAssembly 函数由基线编译器延迟编译，只有在频繁运行后才会优化。因此编译模块时通常没有优化后的代码，也不会写入缓存条目。

要缓存 WebAssembly 模块，请在创建模块时使用优化编译器编译所有函数：

```console
$ NODE_COMPILE_CACHE=/path/to/cache node --no-liftoff --no-wasm-lazy-compilation app.js
```

这样会使首次未缓存的加载变慢，后续加载则可以完全跳过编译。由于 V8 标志是缓存键的一部分，共享缓存的所有进程都必须使用相同的标志。

### 只读编译缓存

预先生成的缓存（例如在构建时生成并随应用程序包一起发布的缓存）可以通过 `readOnly: true`（或 [`NODE_COMPILE_CACHE_READONLY=1`][]）启用。Node.js 随后会加载目录中的所有条目，但不会写入该目录：没有可用条目的模块会像往常一样编译，但不会持久化，[`module.flushCompileCache()`][] 不执行任何操作，且如果目录不存在，也不会创建该目录。

### 编译缓存的限制

V8 无法为从代码缓存反序列化的函数收集块级 [V8 JavaScript 代码覆盖率][V8 JavaScript code coverage]。因此，使用 [`NODE_V8_COVERAGE=dir`][] 或 [`--experimental-test-coverage`][] 随进程启动开始收集覆盖率时，编译缓存会被禁用。稍后开始的覆盖率收集（例如通过检查器）对于已经从代码缓存反序列化的函数可能不够精确。

由一个版本的 Node.js 生成的编译缓存不能被不同版本的 Node.js 重用。如果使用相同的基础目录来持久化缓存，由不同版本的 Node.js 生成的缓存将分别存储，因此它们可以共存。

### `module.constants.compileCacheStatus`

<!-- YAML
added: v22.8.0
changes:
  - version:
     - v25.4.0
     - v24.15.0
    pr-url: https://github.com/nodejs/node/pull/60971
    description: 此功能不再是实验性的。
-->

以下常量作为 [`module.enableCompileCache()`][] 返回的对象中的 `status` 字段返回，以指示启用[模块编译缓存][]的尝试结果。

<table>
  <tr>
    <th>常量</th>
    <th>描述</th>
  </tr>
  <tr>
    <td><code>ENABLED</code></td>
    <td>
      Node.js 已成功启用编译缓存。用于存储编译缓存的目录将在返回对象的 <code>directory</code> 字段中返回。
    </td>
  </tr>
  <tr>
    <td><code>ALREADY_ENABLED</code></td>
    <td>
      编译缓存之前已启用，或者通过之前对 <code>module.enableCompileCache()</code> 的调用，或者通过 <code>NODE_COMPILE_CACHE=dir</code> 环境变量。用于存储编译缓存的目录将在返回对象的 <code>directory</code> 字段中返回。
    </td>
  </tr>
  <tr>
    <td><code>FAILED</code></td>
    <td>
      Node.js 无法启用编译缓存。这可能是由于缺乏使用指定目录的权限，或各种文件系统错误。失败的详细信息将在返回对象的 <code>message</code> 字段中返回。
    </td>
  </tr>
  <tr>
    <td><code>DISABLED</code></td>
    <td>
      Node.js 无法启用编译缓存，因为已设置环境变量 <code>NODE_DISABLE_COMPILE_CACHE=1</code>，或因为正在收集 V8 覆盖率。
    </td>
  </tr>
</table>

### `module.enableCompileCache([options])`

<!-- YAML
added: v22.8.0
changes:
  - version: v26.8.0
    pr-url: https://github.com/nodejs/node/pull/65302
    description: 添加 `readOnly` 选项。
  - version:
     - v25.4.0
     - v24.15.0
    pr-url: https://github.com/nodejs/node/pull/60971
    description: 此功能不再是实验性的。
  - version:
      - v25.0.0
      - v24.12.0
    pr-url: https://github.com/nodejs/node/pull/58797
    description: "添加 `portable` 选项以启用便携编译缓存。"
  - version:
      - v25.0.0
      - v24.12.0
    pr-url: https://github.com/nodejs/node/pull/59931
    description: "将未发布的 `path` 选项重命名为 `directory` 以保持一致性。"
-->

* `options` {string|Object} 可选。如果传入字符串，则视为 `options.directory`。
  * `directory` {string} 可选。用于存储编译缓存的目录。如果未指定，则在设置了 [`NODE_COMPILE_CACHE=dir`][] 环境变量时使用该变量指定的目录，否则使用 `path.join(os.tmpdir(), 'node-compile-cache')`。
  * `portable` {boolean} 可选。如果为 `true`，则启用可移植编译缓存，以便即使项目目录被移动，也可以重复使用缓存。这是一项尽力而为的功能。如果未指定，则取决于是否设置了 [`NODE_COMPILE_CACHE_PORTABLE=1`][] 环境变量。
  * `readOnly` {boolean} 可选。如果为 `true`，则使用 `directory` 中已有的缓存条目，但不会向其中写入任何内容；如果目录不存在，也不会创建该目录（此时启用操作会失败）。适用于预先生成并随应用程序一起发布的缓存。如果未指定，则取决于是否设置了 [`NODE_COMPILE_CACHE_READONLY=1`][] 环境变量。
* 返回值：{Object}
  * `status` {integer} [`module.constants.compileCacheStatus`][] 之一
  * `message` {string|undefined} 如果 Node.js 无法启用编译缓存，此字段包含错误消息。仅当 `status` 为 `module.constants.compileCacheStatus.FAILED` 时设置。
  * `directory` {string|undefined} 如果已启用编译缓存，此字段包含存储编译缓存的目录。仅当 `status` 为 `module.constants.compileCacheStatus.ENABLED` 或 `module.constants.compileCacheStatus.ALREADY_ENABLED` 时设置。

在当前 Node.js 实例中启用 [模块编译缓存][]。

对于一般用例，建议调用 `module.enableCompileCache()` 而不指定 `options.directory`，以便在必要时可以通过 `NODE_COMPILE_CACHE` 环境变量覆盖目录。

由于编译缓存旨在作为非关键的优化功能，因此当无法启用编译缓存时，此方法不会抛出任何异常。相反，它会返回一个对象，其中 `message` 字段包含错误消息，以帮助调试。如果成功启用编译缓存，则返回对象中的 `directory` 字段包含存储编译缓存的目录路径。返回对象中的 `status` 字段将为 [`module.constants.compileCacheStatus`][] 中的某个值，用于指示尝试启用 [模块编译缓存][] 的结果。

此方法仅影响当前 Node.js 实例。要在子工作线程中启用它，要么也在子工作线程中调用此方法，要么将 `process.env.NODE_COMPILE_CACHE` 值设置为编译缓存目录，以便行为可以继承到子工作线程。目录可以从该方法返回的 `directory` 字段获取，或使用 [`module.getCompileCacheDir()`][] 获取。

### `module.flushCompileCache()`

<!-- YAML
added:
 - v23.0.0
 - v22.10.0
changes:
  - version:
     - v25.4.0
     - v24.15.0
    pr-url: https://github.com/nodejs/node/pull/60971
    description: 此功能不再是实验性的。
-->

将当前 Node.js 实例中已从已加载模块累积的 [模块编译缓存][] 刷新到磁盘。无论所有刷新文件系统操作成功与否，此方法都会在它们结束后返回。如果有任何错误，这将静默失败，因为编译缓存未命中不应干扰应用程序的实际操作。

### `module.getCompileCacheDir()`

<!-- YAML
added: v22.8.0
changes:
  - version:
     - v25.4.0
     - v24.15.0
    pr-url: https://github.com/nodejs/node/pull/60971
    description: 此功能不再是实验性的。
-->

* 返回值：{string|undefined} 如果启用了 [模块编译缓存][] 目录，则为路径，否则为 `undefined`。

<i id="module_customization_hooks"></i>

## 自定义钩子

<!-- YAML
added: v8.8.0
changes:
  - version:
    - v25.4.0
    - v24.13.1
    pr-url: https://github.com/nodejs/node/pull/60960
    description: 同步和线程内钩子现在是发布候选。
  - version:
    - v23.5.0
    - v22.15.0
    pr-url: https://github.com/nodejs/node/pull/55698
    description: 添加对同步和线程内钩子的支持。
  - version:
    - v20.6.0
    - v18.19.0
    pr-url: https://github.com/nodejs/node/pull/48842
    description: "添加 `initialize` 钩子以替换 `globalPreload`。"
  - version:
    - v18.6.0
    - v16.17.0
    pr-url: https://github.com/nodejs/node/pull/42623
    description: 添加对链式加载器的支持。
  - version: v16.12.0
    pr-url: https://github.com/nodejs/node/pull/37468
    description: "移除 `getFormat`、`getSource`、`transformSource` 和 `globalPreload`；添加 `load` 钩子和 `getGlobalPreload` 钩子。"
-->

<!-- type=misc -->

Node.js 支持使用 [`module.registerHooks()`][] 注册的模块自定义钩子。

> 稳定性：1.2 - 发布候选

<i id="enabling_module_customization_hooks"></i>

<a id="registration-of-customization-hooks"></a>

### 注册自定义钩子

要注册自定义钩子，请使用 [`module.registerHooks()`][]，它直接接受内联的[钩子函数][hook functions]。

```mjs
// register-hooks.js
import { registerHooks } from 'node:module';
registerHooks({
  resolve(specifier, context, nextResolve) { /* 实现 */ },
  load(url, context, nextLoad) { /* 实现 */ },
});
```

```cjs
// register-hooks.js
const { registerHooks } = require('node:module');
registerHooks({
  resolve(specifier, context, nextResolve) { /* 实现 */ },
  load(url, context, nextLoad) { /* 实现 */ },
});
```

#### 使用标志在应用程序代码运行之前注册钩子

可以通过使用 [`--import`][] 或 [`--require`][] 标志在应用程序代码运行之前注册钩子：

```bash
node --import ./register-hooks.js ./my-app.js
node --require ./register-hooks.js ./my-app.js
```

传递给 `--import` 或 `--require` 的标识符也可以来自包：

```bash
node --import some-package/register ./my-app.js
node --require some-package/register ./my-app.js
```

其中 `some-package` 有一个 [`"exports"`][] 字段，定义 `/register` 导出以映射到调用 `registerHooks()` 的文件，如上方的 `register-hooks.js` 示例。

使用 `--import` 或 `--require` 确保在任何应用程序代码加载之前注册钩子，包括应用程序的入口点，默认情况下也包括任何工作线程。

#### 以编程方式在应用程序代码运行之前注册钩子

或者，可以从入口点调用 `registerHooks()`。

如果入口点需要加载其他模块且加载过程需要自定义，请在注册钩子后使用 `require()` 或动态 `import()` 加载它们。不要在注册钩子的同一模块中使用静态 `import` 语句加载需要自定义的模块，因为静态 `import` 语句在导入器模块中的任何代码运行之前进行评估，包括对 `registerHooks()` 的调用，无论静态 `import` 语句出现在导入器模块中的何处。

```mjs
import { registerHooks } from 'node:module';

registerHooks({ /* implementation of hooks */ });

// 如果使用静态导入加载，加载 my-app.mjs 时不会应用钩子，因为
// 静态导入的模块都在其导入器之前执行，无论静态导入出现在何处。
// import './my-app.mjs';

// 必须动态加载 my-app.mjs 以确保应用钩子。
await import('./my-app.mjs');
```

```cjs
const { registerHooks } = require('node:module');

registerHooks({ /* implementation of hooks */ });

import('./my-app.mjs');
// 或者，如果 my-app.mjs 没有顶层 await 或者它是 CommonJS 模块，
// 也可以使用 require()：
// require('./my-app.mjs');
```

#### 使用 `data:` URL 在应用程序代码运行之前注册钩子

或者，可以将内联 JavaScript 代码嵌入到 `data:` URL 中，以便在应用程序代码运行之前注册钩子。例如，

```bash
node --import 'data:text/javascript,import {registerHooks} from "node:module"; registerHooks(/* 钩子代码 */);' ./my-app.js
```

### 钩子的约定和链式调用

钩子是链的一部分，即使该链只包含一个自定义（用户提供的）钩子和默认钩子，默认钩子始终存在。

钩子函数嵌套：每个函数必须始终返回一个普通对象，链式调用是通过每个函数调用 `next<hookName>()` 发生的，这是对后续加载器钩子的引用（按 LIFO 顺序）。

可以多次调用 `registerHooks()`：

```mjs
// entrypoint.mjs
import { registerHooks } from 'node:module';

const hook1 = { /* 钩子的实现 */ };
const hook2 = { /* 钩子的实现 */ };
// hook2 在 hook1 之前运行。
registerHooks(hook1);
registerHooks(hook2);
```

```cjs
// entrypoint.cjs
const { registerHooks } = require('node:module');

const hook1 = { /* 钩子的实现 */ };
const hook2 = { /* 钩子的实现 */ };
// hook2 在 hook1 之前运行。
registerHooks(hook1);
registerHooks(hook2);
```

在此示例中，注册的钩子将形成链。这些链按后进先出 (LIFO) 运行。如果 `hook1` 和 `hook2` 都定义了 `resolve` 钩子，它们将被这样调用（注意从右到左，从 `hook2.resolve` 开始，然后是 `hook1.resolve`，然后是 Node.js 默认）：

Node.js 默认 `resolve` ← `hook1.resolve` ← `hook2.resolve`

同样适用于所有其他钩子。

返回缺少必需属性的值的钩子会触发异常。返回时未调用 `next<hookName>()` _且_ 未返回 `shortCircuit: true` 的钩子也会触发异常。这些错误有助于防止链中的意外中断。从钩子返回 `shortCircuit: true` 以表明链有意在你的钩子处结束。

如果在加载其他钩子模块时应应用钩子，则应在注册钩子后加载其他钩子模块。

<a id="deregistration-of-customization-hooks"></a>

### 取消注册自定义钩子

`registerHooks()` 返回的对象有一个 `deregister()` 方法，可用于从链中移除钩子。一旦调用 `deregister()`，在模块解析或加载期间将不再调用钩子。

通过 `registerHooks()` 注册的钩子支持此操作。

```mjs
import { registerHooks } from 'node:module';

const hooks = registerHooks({
  resolve(specifier, context, nextResolve) {
    console.log('为 调用了 resolve 钩子', specifier);
    return nextResolve(specifier, context);
  },
  load(url, context, nextLoad) {
    return nextLoad(url, context);
  },
});

// 此时，钩子处于活动状态，将针对任何后续的 import() 或 require() 调用被调用。
await import('./my-module.mjs');

// 稍后，从链中移除钩子。
hooks.deregister();

// 后续加载将不再触发钩子。
await import('./another-module.mjs');
```

```cjs
const { registerHooks } = require('node:module');

const hooks = registerHooks({
  resolve(specifier, context, nextResolve) {
    console.log('为 调用了 resolve 钩子', specifier);
    return nextResolve(specifier, context);
  },
  load(url, context, nextLoad) {
    return nextLoad(url, context);
  },
});

// 此时，钩子处于活动状态，将针对任何后续的 require() 调用被调用。
require('./my-module.cjs');

// 稍后，从链中移除钩子。
hooks.deregister();

// 后续加载将不再触发钩子。
require('./another-module.cjs');
```

### `module.registerHooks()` 接受的钩子函数

<!-- YAML
added:
  - v23.5.0
  - v22.15.0
-->

`module.registerHooks()` 方法接受下列钩子函数。

```mjs
function resolve(specifier, context, nextResolve) {
  // 接受 `import` 或 `require` 标识符并将其解析为 URL。
}

function load(url, context, nextLoad) {
  // 接受已解析的 URL 并返回要评估的源代码。
}
```

钩子与加载的模块在同一个 [realm][] 中运行，因此钩子函数中的代码可以通过全局变量或其他共享状态，将值直接传递给所引用的模块。

子 Worker 线程默认不会继承钩子。如果使用 [`--import`][] 或 [`--require`][] 预加载的文件注册钩子，子 Worker 线程可以通过继承 `process.execArgv` 来继承这些预加载脚本。详情请参阅 [`Worker` 文档][the documentation of `Worker`]。

### `resolve(specifier, context, nextResolve)`

<!-- YAML
changes:
  - version:
    - v23.5.0
    - v22.15.0
    pr-url: https://github.com/nodejs/node/pull/55698
    description: 添加对同步和线程内钩子的支持。
-->

* `specifier` {string}
* `context` {Object}
  * `conditions` {string\[]} 相关 `package.json` 的导出条件
  * `importAttributes` {Object} 一个对象，其键值对表示要导入的模块的属性
  * `parentURL` {string|undefined} 导入此模块的模块，如果这是 Node.js 入口点则为 undefined
* `nextResolve` {Function} 链中的后续 `resolve` 钩子，或在最后一个用户提供的 `resolve` 钩子之后的 Node.js 默认 `resolve` 钩子
  * `specifier` {string}
  * `context` {Object|undefined} 省略时，提供默认值。提供时，默认值与提供的属性合并，优先使用提供的属性。
* 返回值：{Object}
  * `format` {string|null|undefined} 给 `load` 钩子的提示（可能会被忽略）。它可以是模块格式（如 `'commonjs'` 或 `'module'`）或任意值如 `'css'` 或 `'yaml'`。
  * `importAttributes` {Object|undefined} 缓存模块时使用的导入属性（可选；如果排除将使用输入）
  * `shortCircuit` {undefined|boolean} 一个信号，表明此钩子打算终止 `resolve` 钩子链。**默认值：** `false`
  * `url` {string} 此输入解析到的绝对 URL

`resolve` 钩子链负责告诉 Node.js 在哪里找到以及如何缓存给定的 `import` 语句或表达式，或 `require` 调用。它可以可选地返回一个格式（如 `'module'`）作为给 `load` 钩子的提示。如果指定了格式，`load` 钩子最终负责提供最终的 `format` 值（它可以自由忽略 `resolve` 提供的提示）；如果 `resolve` 提供了 `format`，则需要自定义 `load` 钩子，即使只是为了将值传递给 Node.js 默认 `load` 钩子。

导入类型属性是将加载的模块保存到内部模块缓存的缓存键的一部分。如果模块应使用与源代码中存在的属性不同的属性进行缓存，则 `resolve` 钩子负责返回 `importAttributes` 对象。

`context` 中的 `conditions` 属性是一个条件数组，将用于匹配此解析请求的 [包导出条件][条件导出]。它们可用于查找其他地方的条件映射或在调用默认解析逻辑时修改列表。

当前的 [包导出条件][条件导出] 始终在传递给钩子的 `context.conditions` 数组中。为了保证在调用 `defaultResolve` 时的_默认 Node.js 模块标识符解析行为_，传递给它的 `context.conditions` 数组_必须_包含最初传递给 `resolve` 钩子的 `context.conditions` 数组的_所有_元素。

```mjs
import { registerHooks } from 'node:module';

function resolve(specifier, context, nextResolve) {
  // 调用 `defaultResolve` 时，参数可以被修改。例如，
  // 更改标识符或添加适用的导出条件。
  if (specifier.includes('foo')) {
    specifier = specifier.replace('foo', 'bar');
    return nextResolve(specifier, {
      ...context,
      conditions: [...context.conditions, 'another-condition'],
    });
  }

  // 钩子也可以跳过默认解析并提供自定义 URL。
  if (specifier === 'special-module') {
    return {
      url: 'file:///path/to/special-module.mjs',
      format: 'module',
      shortCircuit: true,  // 如果未调用 nextResolve()，这是必需的。
    };
  }

  // 如果不需要自定义，则推迟到链中的下一个钩子，如果这是最后一个用户指定的加载器，则将是
  // Node.js 默认 resolve。
  return nextResolve(specifier);
}

registerHooks({ resolve });
```

### `load(url, context, nextLoad)`

<!-- YAML
changes:
  - version:
    - v23.5.0
    - v22.15.0
    pr-url: https://github.com/nodejs/node/pull/55698
    description: 添加对同步和线程内版本的支持。
-->

* `url` {string} `resolve` 链返回的 URL
* `context` {Object}
  * `conditions` {string\[]} 相关 `package.json` 的导出条件
  * `format` {string|null|undefined} `resolve` 钩子链可选提供的格式。这可以是任何字符串值作为输入；输入值不需要符合下面描述的可接受返回值列表。
  * `importAttributes` {Object}
* `nextLoad` {Function} 链中的后续 `load` 钩子，或在最后一个用户提供的 `load` 钩子之后的 Node.js 默认 `load` 钩子
  * `url` {string}
  * `context` {Object|undefined} 省略时，提供默认值。提供时，默认值与提供的属性合并，优先使用提供的属性。在默认 `nextLoad` 中，如果 `url` 指向的模块没有明确的模块类型信息，则 `context.format` 是必需的。
    <!-- TODO(joyeecheung): 使其至少可选地非必需，允许在格式未知时进行 JS 风格/TS 风格模块检测 -->
* 返回值：{Object}
  * `format` {string} [下方][可接受的最终格式] 列出的可接受模块格式之一。
  * `shortCircuit` {undefined|boolean} 一个信号，表明此钩子打算终止 `load` 钩子链。**默认值：** `false`
  * `source` {string|ArrayBuffer|TypedArray} 供 Node.js 评估的源

`load` 钩子提供了一种定义自定义方法来检索已解析 URL 的源代码的方式。这将允许加载器可能避免从磁盘读取文件。它还可用于将无法识别的格式映射到支持的格式，例如 `yaml` 到 `module`。

```mjs
import { registerHooks } from 'node:module';
import { TextDecoder } from 'node:util';

function load(url, context, nextLoad) {
  // The hook can skip default loading and provide a custom source code.
  if (url === 'file:///path/to/special-module.mjs') {
    return {
      source: 'export const special = 42;',
      format: 'module',
      shortCircuit: true,  // This is mandatory if nextLoad() is not called.
    };
  }

  // It's possible to modify the source code loaded by the next - possibly default - step,
  // for example, replacing 'foo' with 'bar' in the source code of the module.
  const result = nextLoad(url, context);
  if (result.source == null || result.format === 'wasm') {
    return result;
  }
  const source = typeof result.source === 'string' ?
    result.source : new TextDecoder().decode(result.source);
  return {
    ...result,
    source: source.replace(/foo/g, 'bar'),
  };
}

registerHooks({ load });
```

在更高级的场景中，这也可用于将不支持的源转换为支持的源（参见下面的 [示例](#examples)）。

#### `load` 返回的可接受的最终格式

`format` 的最终值必须是以下之一：

| `format`                | 描述                                           | `load` 返回的 `source` 的可接受类型   |
| ----------------------- | ----------------------------------------------------- | -------------------------------------------------- |
| `'addon'`               | 加载 Node.js 插件                                  | {null}                                             |
| `'builtin'`             | 加载 Node.js 内置模块                         | {null}                                             |
| `'commonjs-typescript'` | 加载带有 TypeScript 语法的 Node.js CommonJS 模块 | {string\|ArrayBuffer\|TypedArray\|null\|undefined} |
| `'commonjs'`            | 加载 Node.js CommonJS 模块                        | {string\|ArrayBuffer\|TypedArray\|null\|undefined} |
| `'json'`                | 加载 JSON 文件                                      | {string\|ArrayBuffer\|TypedArray}                  |
| `'module-typescript'`   | 加载带有 TypeScript 语法的 ES 模块              | {string\|ArrayBuffer\|TypedArray}                  |
| `'module'`              | 加载 ES 模块                                     | {string\|ArrayBuffer\|TypedArray}                  |
| `'wasm'`                | 加载 WebAssembly 模块                             | {ArrayBuffer\|TypedArray}                          |

对于格式 `'builtin'`，`source` 的值被忽略，因为目前无法替换 Node.js 内置（核心）模块的值。

> 这些类型都对应于 ECMAScript 中定义的类。

* 特定的 {ArrayBuffer} 对象是 {SharedArrayBuffer}。
* 特定的 {TypedArray} 对象是 {Uint8Array}。

如果基于文本的格式（即 `'json'`、`'module'`）的源值不是字符串，则使用 [`TextDecoder`][] 将其转换为字符串。

### 示例

各种模块自定义钩子可以一起使用，以完成 Node.js 代码加载和评估行为的广泛自定义。

#### 转译

Node.js 无法理解的格式的来源可以使用 [`load` 钩子][load 钩子]转换为 JavaScript。

这比在运行 Node.js 之前转译源文件的性能要低；
转译器钩子应仅用于开发和测试目的。

```mjs
// coffeescript-sync-hooks.mjs
import { readFileSync } from 'node:fs';
import { registerHooks, findPackageJSON } from 'node:module';
import coffeescript from 'coffeescript';

const extensionsRegex = /\.(coffee|litcoffee|coffee\.md)$/;

function load(url, context, nextLoad) {
  if (extensionsRegex.test(url)) {
    const { source: rawSource } = nextLoad(url, { ...context, format: 'coffee' });
    const transformedSource = coffeescript.compile(rawSource.toString(), url);

    return {
      format: getPackageType(url),
      shortCircuit: true,
      source: transformedSource,
    };
  }

  return nextLoad(url, context);
}

function getPackageType(url) {
  const pJson = findPackageJSON(url);
  if (!pJson) {
    return undefined;
  }
  try {
    const file = readFileSync(pJson, 'utf-8');
    return JSON.parse(file)?.type;
  } catch {
    return undefined;
  }
}

registerHooks({ load });
```

#### 运行钩子

```coffee
# main.coffee
import { scream } from './scream.coffee'
console.log scream 'hello, world'

import { version } from 'node:process'
console.log "Brought to you by Node.js version #{version}"
```

```coffee
# scream.coffee
export scream = (str) -> str.toUpperCase()
```

为了运行示例，添加一个包含 CoffeeScript 文件模块类型的 `package.json` 文件。

```json
{
  "type": "module"
}
```

这仅用于运行示例。在现实世界的加载器中，`getPackageType()` 必须能够返回一个 Node.js 已知的 `format`，即使 `package.json` 中没有显式类型，否则 `nextLoad` 调用将抛出 `ERR_UNKNOWN_FILE_EXTENSION`（如果为 undefined）或 `ERR_UNKNOWN_MODULE_FORMAT`（如果它不是 [load 钩子][] 文档中列出的知格式）。

使用前面的钩子模块运行 `node --import ./coffeescript-sync-hooks.mjs ./main.coffee`，会在从磁盘加载 `main.coffee` 源码之后、Node.js 执行它之前将其转换为 JavaScript。通过 `import` 语句引用的任何 `.coffee`、`.litcoffee` 或 `.coffee.md` 文件也会以同样方式处理。

#### 导入映射

前两个示例定义了 `load` 钩子。这是一个 `resolve` 钩子的示例。此钩子模块读取一个 `import-map.json` 文件，该文件定义了要将哪些说明符覆盖为其他 URL（这是“导入映射”规范的一小部分的一个非常简化的实现）。

```mjs
// import-map-sync-hooks.js
import fs from 'node:fs';
import module from 'node:module';

const { imports } = JSON.parse(fs.readFileSync('import-map.json', 'utf-8'));

function resolve(specifier, context, nextResolve) {
  if (Object.hasOwn(imports, specifier)) {
    return nextResolve(imports[specifier], context);
  }

  return nextResolve(specifier, context);
}

module.registerHooks({ resolve });
```

##### 使用钩子

使用这些文件：

```mjs
// main.js
import 'a-module';
```

```json
// import-map.json
{
  "imports": {
    "a-module": "./some-module.js"
  }
}
```

```mjs
// some-module.js
console.log('some module!');
```

运行 `node --import ./import-map-sync-hooks.js main.js` 应打印 `some module!`。

## 源代码映射支持

<!-- YAML
added:
 - v13.7.0
 - v12.17.0
-->

> 稳定性：1 - 实验性

Node.js 支持 TC39 ECMA-426 [source map][] 格式（它被称为源代码映射修订版 3 格式）。

本节中的 API 是与源代码映射缓存交互的辅助工具。当启用源代码映射解析并且在模块的脚注中找到 [source map directive][] 时，将填充此缓存。

要启用源代码映射解析，必须使用标志 [`--enable-source-maps`][] 运行 Node.js，或者通过设置 [`NODE_V8_COVERAGE=dir`][] 启用代码覆盖率，或者通过 [`module.setSourceMapsSupport()`][] 以编程方式启用。

```mjs
// module.mjs
// 在 ECMAScript 模块中
import { findSourceMap, SourceMap } from 'node:module';
```

```cjs
// module.cjs
// 在 CommonJS 模块中
const { findSourceMap, SourceMap } = require('node:module');
```

### `module.getSourceMapsSupport()`

<!-- YAML
added:
  - v23.7.0
  - v22.14.0
-->

* 返回：{Object}
  * `enabled` {boolean} 是否已启用 source map 支持
  * `nodeModules` {boolean} 是否已对 `node_modules` 中的文件启用支持。
  * `generatedCode` {boolean} 是否已对来自 `eval` 或 `new Function` 的生成代码启用支持。

此方法返回是否已启用用于堆栈跟踪的 [source map v3][source map] 支持。

<!-- Anchors to make sure old links find a target -->

<a id="module_module_findsourcemap_path_error"></a>

### `module.findSourceMap(path)`

<!-- YAML
added:
 - v13.7.0
 - v12.17.0
-->

* `path` {string}
* 返回：{module.SourceMap|undefined} 如果找到 source map 则返回 `module.SourceMap`，否则返回 `undefined`。

`path` 是应获取相应 source map 的文件的路径。

### `module.setSourceMapsSupport(enabled[, options])`

<!-- YAML
added:
  - v23.7.0
  - v22.14.0
-->

* `enabled` {boolean} 启用 source map 支持。
* `options` {Object} 可选
  * `nodeModules` {boolean} 是否启用对 `node_modules` 中文件的支持。**默认值：** `false`。
  * `generatedCode` {boolean} 是否启用对来自 `eval` 或 `new Function` 的生成代码的支持。**默认值：** `false`。

此函数启用或禁用用于堆栈跟踪的 [source map v3][source map] 支持。

此方法提供与使用命令行选项 `--enable-source-maps` 启动 Node.js 进程相同的功能，并提供额外选项来支持 `node_modules` 中的文件或生成的代码。

只有在启用 source map 后加载的 JavaScript 文件中的 source map 才会被解析和加载。最好使用命令行选项 `--enable-source-maps` 以避免丢失在此 API 调用之前加载的模块的 source map。

### Class: `module.SourceMap`

<!-- YAML
added:
 - v13.7.0
 - v12.17.0
-->

#### `new SourceMap(payload[, { lineLengths }])`

<!-- YAML
changes:
  - version: v20.5.0
    pr-url: https://github.com/nodejs/node/pull/48461
    description: "添加对 `lineLengths` 的支持。"
-->

* `payload` {Object}
* `lineLengths` {number\[]}

创建一个新的 `sourceMap` 实例。

`payload` 是一个键与 [source map format][] 匹配的对象：

* `file` {string}
* `version` {number}
* `sources` {string\[]|null\[]}
* `sourcesContent` {string\[]|null\[]}
* `names` {string\[]}
* `mappings` {string}
* `sourceRoot` {string}

`lineLengths` 是生成代码中每行长度的可选数组。

#### `sourceMap.payload`

<!-- YAML
changes:
  - version: v27.0.0-alpha.0.0.0
    pr-url: https://github.com/nodejs/node/pull/62830
    description: 对象已冻结。
-->

* 返回：{Object}

用于构造 [`SourceMap`][] 实例的有效负载的 getter。

返回的对象使用 [`Object.freeze()`][] 冻结，并且每次访问都会返回相同的引用。不要修改返回的对象。

#### `sourceMap.findEntry(lineOffset, columnOffset)`

* `lineOffset` {number} 生成源中从零开始的行号偏移量
* `columnOffset` {number} 生成源中从零开始的列号偏移量
* 返回：{Object}

给定生成源文件中的行偏移量和列偏移量，如果找到则返回表示原始文件中 SourceMap 范围的对象，否则返回空对象。

返回的对象包含以下键：

* `generatedLine` {number} 生成源中范围起始的行偏移量
* `generatedColumn` {number} 生成源中范围起始的列偏移量
* `originalSource` {string} 原始源的文件名，如 SourceMap 中报告
* `originalLine` {number} 原始源中范围起始的行偏移量
* `originalColumn` {number} 原始源中范围起始的列偏移量
* `name` {string}

返回值表示 SourceMap 中出现的原始范围，基于从零开始的偏移量，_不是_ 错误消息和 CallSite 对象中出现的从 1 开始的行号和列号。

要从错误堆栈和 CallSite 对象报告的行号和列号获取相应的从 1 开始的行号和列号，请使用 `sourceMap.findOrigin(lineNumber, columnNumber)`

#### `sourceMap.findOrigin(lineNumber, columnNumber)`

<!-- YAML
added:
  - v20.4.0
  - v18.18.0
-->

* `lineNumber` {number} 生成源中调用站的从 1 开始的行号
* `columnNumber` {number} 生成源中调用站的从 1 开始的列号
* 返回：{Object}

给定生成源中调用站的从 1 开始的 `lineNumber` 和 `columnNumber`，查找原始源中相应的调用站位置。

如果在任何 source map 中未找到提供的 `lineNumber` 和 `columnNumber`，则返回空对象。否则，返回的对象包含以下键：

* `name` {string|undefined} source map 中范围的名称（如果提供）
* `fileName` {string} 原始源的文件名，如 SourceMap 中报告
* `lineNumber` {number} 原始源中相应调用站的从 1 开始的行号
* `columnNumber` {number} 原始源中相应调用站的从 1 开始的列号

[CommonJS]: modules.md
[条件导出]: packages.md#conditional-exports
[自定义钩子]: #customization-hooks
[ECMA-262 spec considerations]: #ecma-262-spec-considerations
[ES 模块]: esm.md
[Source Map]: https://tc39.es/ecma426/
[Source map format]: https://tc39.es/ecma426/#sec-source-map-format
[V8 JavaScript code coverage]: https://v8project.blogspot.com/2017/12/javascript-code-coverage.html
[V8 code cache]: https://v8.dev/blog/code-caching-for-devs
[`"exports"`]: packages.md#exports
[`--enable-source-maps`]: cli.md#--enable-source-maps
[`--experimental-test-coverage`]: cli.md#--experimental-test-coverage
[`--import`]: cli.md#--importmodule
[`--require`]: cli.md#-r---require-module
[`HostLoadImportedModule`]: https://tc39.es/ecma262/#sec-HostLoadImportedModule
[`NODE_COMPILE_CACHE=dir`]: cli.md#node_compile_cachedir
[`NODE_COMPILE_CACHE_PORTABLE=1`]: cli.md#node_compile_cache_portable1
[`NODE_COMPILE_CACHE_READONLY=1`]: cli.md#node_compile_cache_readonly1
[`NODE_DISABLE_COMPILE_CACHE=1`]: cli.md#node_disable_compile_cache1
[`NODE_V8_COVERAGE=dir`]: cli.md#node_v8_coveragedir
[`Object.freeze()`]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Object/freeze
[`SourceMap`]: #class-modulesourcemap
[`TextDecoder`]: globals.md#class-textdecoder
[`module.constants.compileCacheStatus`]: #moduleconstantscompilecachestatus
[`module.enableCompileCache()`]: #moduleenablecompilecacheoptions
[`module.flushCompileCache()`]: #moduleflushcompilecache
[`module.getCompileCacheDir()`]: #modulegetcompilecachedir
[`module.isBuiltin()`]: #moduleisbuiltinmodulename
[`module.registerHooks()`]: #moduleregisterhooksoptions
[`module.setSourceMapsSupport()`]: #modulesetsourcemapssupportenabled-options
[`os.tmpdir()`]: os.md#ostmpdir
[accepted final formats]: #accepted-final-formats-returned-by-load
[deregistration of customization hooks]: #deregistration-of-customization-hooks
[hook functions]: #hook-functions-accepted-by-moduleregisterhooks
[hooks]: #customization-hooks
[load hook]: #loadurl-context-nextload
[module compile cache]: #module-compile-cache
[realm]: https://tc39.es/ecma262/#realm
[resolve hook]: #resolvespecifier-context-nextresolve
[source map include directives]: https://tc39.es/ecma426/#sec-linking-generated-code
[the `module` object]: modules.md#the-module-object
[the documentation of `Worker`]: worker_threads.md#new-workerfilename-options
[type-stripping]: typescript.md#type-stripping
