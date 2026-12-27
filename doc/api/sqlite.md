# SQLite

<!--introduced_in=v22.5.0-->

<!-- YAML
added: v22.5.0
changes:
  - version: REPLACEME
    pr-url: https://github.com/nodejs/node/pull/67698
    description: No longer disableable with the `--no-experimental-sqlite` CLI flag.
  - version: v27.0.0-alpha.0.2.0
    pr-url: https://github.com/nodejs/node/pull/67654
    description: SQLite is now stable.
  - version:
     - v25.7.0
     - v24.15.0
    pr-url: https://github.com/nodejs/node/pull/61262
    description: SQLite is now a release candidate.
  - version:
    - v23.4.0
    - v22.13.0
    pr-url: https://github.com/nodejs/node/pull/55890
    description: SQLite is no longer behind `--experimental-sqlite` but still experimental.
-->

> 稳定性：2 - 稳定

<!-- source_link=lib/sqlite.js -->

`node:sqlite` 模块提供了对 SQLite 数据库的便捷访问。
要访问它：

```mjs
import sqlite from 'node:sqlite';
```

```cjs
const sqlite = require('node:sqlite');
```

此模块仅在 `node:` 方案下可用。SQL 跟踪事件可以通过 [`diagnostics_channel`][] 模块观察。详情请参阅 [`'sqlite.db.query'`][]。

构建 Node.js 时如果未包含 SQLite 支持，加载此模块会抛出 [`ERR_NO_SQLITE`][]。

下面的示例演示了 `node:sqlite` 模块的基本用法，
用于打开一个内存数据库、向其中写入数据，然后再读取出来。

```mjs
import { Database } from 'node:sqlite';
const database = new Database(':memory:');

// 从字符串执行 SQL 语句。
database.exec(`
  CREATE TABLE data(
    key INTEGER PRIMARY KEY,
    value TEXT
  ) STRICT
`);
// 创建一个预编译语句，用于向数据库插入数据。
const insert = database.prepare('INSERT INTO data (key, value) VALUES (?, ?)');
// 使用绑定值执行预编译语句。
insert.run(1, 'hello');
insert.run(2, 'world');
// 不再需要预编译语句时将其终结。
insert.close();
// 创建一个预编译语句，用于从数据库读取数据。
const query = database.prepare('SELECT * FROM data ORDER BY key');
// 执行预编译语句并输出结果集。
console.log(query.all());
// 输出：[ { key: 1, value: 'hello' }, { key: 2, value: 'world' } ]
query.close();
```

```cjs
const { Database } = require('node:sqlite');
const database = new Database(':memory:');

// 从字符串执行 SQL 语句。
database.exec(`
  CREATE TABLE data(
    key INTEGER PRIMARY KEY,
    value TEXT
  ) STRICT
`);
// 创建一个预编译语句，用于向数据库插入数据。
const insert = database.prepare('INSERT INTO data (key, value) VALUES (?, ?)');
// 使用绑定值执行预编译语句。
insert.run(1, 'hello');
insert.run(2, 'world');
// 不再需要预编译语句时将其终结。
insert.close();
// 创建一个预编译语句，用于从数据库读取数据。
const query = database.prepare('SELECT * FROM data ORDER BY key');
// 执行预编译语句并输出结果集。
console.log(query.all());
// 输出：[ { key: 1, value: 'hello' }, { key: 2, value: 'world' } ]
query.close();
```

## JavaScript 与 SQLite 类型转换

当 Node.js 向 SQLite 写入或从 SQLite 读取时，会在 JavaScript 数据类型和 SQLite 的 [数据类型][] 之间进行转换。
由于 JavaScript 支持的数据类型比 SQLite 更多，因此只支持 JavaScript 类型的一个子集。
尝试将不受支持的数据类型写入 SQLite 将导致异常。

| 存储类        | JavaScript 到 SQLite                                          | SQLite 到 JavaScript                  |
| ------------- | --------------------------------------------------------------- | ------------------------------------- |
| `NULL`        | {null} 或 {undefined}                                           | {null}                                |
| `INTEGER` | {bigint} 或 {boolean} | {number} 或 {bigint} _（可配置）_ |
| `REAL`        | {number}                                                        | {number}                              |
| `TEXT`        | {string}                                                        | {string}                              |
| `BLOB`        | {TypedArray}、{DataView}、{ArrayBuffer} 或 {SharedArrayBuffer} | {Uint8Array}                          |

{number} 始终写入为 `REAL`，即使没有小数部分。请参阅[写入 number 和 BigInt][Writing numbers and BigInts]。

布尔值会被写入为 `INTEGER` 值 `1` 和 `0`。与其他 `INTEGER` 值一样，读取时默认会将它们作为 {number} 返回；启用 BigInt 读取后，则会作为 {bigint} 值（`1n` 和 `0n`）返回。写入无法容纳在有符号 64 位整数中的 {bigint} 时，会抛出 `ERR_INVALID_ARG_VALUE` 错误。

`undefined` 会被写入为 `NULL`，因此显式传入它等同于省略一个命名参数。读取 `NULL` 时始终会得到 {null}，而不会得到 `undefined`。

从 SQLite 读取值的 API 具有一个配置选项，用于确定在 JavaScript 中将 `INTEGER` 值转换为 `number` 还是 `bigint`，例如语句的 `readBigInts` 选项和用户定义函数的 `useBigIntArguments` 选项。如果 Node.js 从 SQLite 读取的 `INTEGER` 值超出了 JavaScript [安全整数][]范围，且未启用读取 BigInt 的选项，则会抛出 `ERR_OUT_OF_RANGE` 错误。

<a id="writing-numbers-and-bigints"></a>

### 写入 number 和 BigInt

{number} 始终写入为 `REAL`，即使没有小数部分，因为每个 JavaScript {number} 都是双精度浮点数。要写入 `INTEGER`，请使用 {bigint}：

```js
const database = new Database(':memory:');

console.log(database.prepare('SELECT typeof(?) AS type').get(3));
// Prints: [Object: null prototype] { type: 'real' }
console.log(database.prepare('SELECT typeof(?) AS type').get(3n));
// Prints: [Object: null prototype] { type: 'integer' }
```

这一区别使两种语言之间的映射明确无歧义，因此能够写入 `3.0` 这样的 `REAL`，并将其与 `INTEGER` 类型的 `3` 区分开。

大多数情况下，这一区别并不重要，因为列的[类型亲和性][type affinity]会在写入时转换值。将 {number} 类型的 `3` 写入声明为 `INTEGER` 的列时，实际存储的是 `INTEGER` 类型的 `3`。在不应用亲和性的情况下，这一区别才会影响结果，例如列声明为 `TEXT`、未声明列类型或写入的是表达式。

```js
const database = new Database(':memory:');
database.exec('CREATE TABLE users(id TEXT, name TEXT)');
database.exec("INSERT INTO users VALUES ('3', 'Alice')");

const query = database.prepare('SELECT name FROM users WHERE id = ?');

// The number 3 is REAL, so it compares as '3.0' and does not match.
console.log(query.get(3));
// Prints: undefined
console.log(query.get(3n));
// Prints: [Object: null prototype] { name: 'Alice' }
```

## Class：`Database`

<!-- YAML
added: v22.5.0
changes:
  - version:
    - v24.0.0
    - v22.16.0
    pr-url: https://github.com/nodejs/node/pull/57752
    description: "添加了 `timeout` 选项。"
  - version:
    - v23.10.0
    - v22.15.0
    pr-url: https://github.com/nodejs/node/pull/56991
    description: "`path` 参数现在支持 Buffer 和 URL 对象。"
-->

此类表示到 SQLite 数据库的一个单一 [连接][]。此类暴露的所有 API 都是同步执行的。

`DatabaseSync` 是 `Database` 的弃用别名，为兼容此类之前的名称而保留。请参阅 [DEP0210](deprecations.md#dep0210-sqlitedatabasesync)。

### `new Database(path[, options])`

<!-- YAML
added: v22.5.0
changes:
  - version: v27.0.0-alpha.0.4.0
    pr-url: https://github.com/nodejs/node/pull/68097
    description: Add the `wal` option.
  - version:
     - v25.5.0
     - v24.14.0
    pr-url: https://github.com/nodejs/node/pull/61266
    description: Enable `defensive` by default.
  - version:
      - v25.1.0
      - v24.12.0
    pr-url: https://github.com/nodejs/node/pull/60217
    description: Add `defensive` option.
  - version:
      - v24.4.0
      - v22.18.0
    pr-url: https://github.com/nodejs/node/pull/58697
    description: Add new SQLite database options.
-->

* `path` {string | Buffer | URL} 数据库的路径。SQLite 数据库可以存储在文件中，也可以完全存储在[内存][in memory]中。对于基于文件的数据库，路径应为文件路径。对于内存数据库，路径应为特殊名称 `':memory:'`。启用[权限模型][Permission Model]时，不支持 {URL} 对象和 [URI 文件名][URI filenames]（以 `file:` 开头的路径），使用时会抛出异常。
* `options` {Object} 数据库连接的配置选项。支持以下选项：
  * `open` {boolean} 如果为 `true`，构造函数会打开数据库。当此值为 `false` 时，必须通过 `open()` 方法打开数据库。**默认：** `true`。
  * `readOnly` {boolean} 如果为 `true`，数据库将以只读模式打开。如果数据库不存在，打开将失败。**默认：** `false`。
  * `enableForeignKeyConstraints` {boolean} 如果为 `true`，则启用外键约束。推荐启用，但可为兼容旧数据库模式而禁用。打开数据库后，可使用 [`PRAGMA foreign_keys`][] 启用或禁用外键约束的强制执行。**默认：** `true`。
  * `enableDoubleQuotedStringLiterals` {boolean} 如果为 `true`，SQLite 将接受 [双引号字符串字面量][]。不推荐，但可为兼容旧数据库模式而启用。**默认：** `false`。
  * `allowExtension` {boolean} 如果为 `true`，则启用 `loadExtension` SQL 函数和 `loadExtension()` 方法。
    之后可以调用 `enableLoadExtension(false)` 来禁用此功能。**默认：** `false`。
  * `timeout` {number} [忙等待超时][]（毫秒）。这是 SQLite 在返回错误之前等待数据库锁释放的最长时间。**默认：** `0`。
  * `readBigInts` {boolean} 如果为 `true`，整数字段将作为 JavaScript `BigInt` 值读取。如果为 `false`，整数字段将作为 JavaScript 数字读取。**默认：** `false`。
  * `returnArrays` {boolean} 如果为 `true`，查询结果将以数组而不是对象的形式返回。**默认：** `false`。
  * `allowBareNamedParameters` {boolean} 如果为 `true`，允许绑定不带前缀字符的命名参数（例如使用 `foo` 而不是 `:foo`）。**默认：** `true`。
  * `allowUnknownNamedParameters` {boolean} 如果为 `true`，绑定时会忽略未知命名参数。如果为 `false`，遇到未知命名参数时会抛出异常。**默认：** `false`。
  * `defensive` {boolean} 如果为 `true`，则启用防御性标志。启用防御性标志后，允许普通 SQL 有意损坏数据库文件的语言特性将被禁用。
    也可以使用 `enableDefensive()` 设置该标志。**默认：** `true`。
  * `wal` {boolean} 为 `true` 时执行 `PRAGMA journal_mode = WAL`，以 [WAL 模式][WAL mode]打开数据库。写入器活动时，读取器仍可运行。日志模式保存在数据库文件中，因此后续连接使用默认选项时会保留 WAL 模式。为 `false` 时不改变当前日志模式。新的磁盘数据库使用 SQLite 默认的 `delete` 模式。打开数据库后也可用 [`PRAGMA journal_mode`][] 修改日志模式。若 SQLite 无法切换到 WAL，打开数据库时会抛出错误，其中包含实际保留的模式，内存数据库也是如此。`readOnly` 为 `true` 时，此选项不能设为 `true`。**默认值：** `false`。
  * `limits` {Object} 各种 SQLite 限制的配置。这些限制可用于在处理潜在恶意输入时防止过度消耗资源。更多信息请参阅 SQLite 文档中的 [运行时限制][] 和 [限制常量][]。支持以下属性：
    * `length` {number} 字符串或 BLOB 的最大长度。
    * `sqlLength` {number} SQL 语句的最大长度。
    * `column` {number} 列的最大数量。
    * `exprDepth` {number} 表达式树的最大深度。
    * `compoundSelect` {number} 复合 SELECT 中项目的最大数量。
    * `vdbeOp` {number} VDBE 指令的最大数量。
    * `functionArg` {number} 函数参数的最大数量。
    * `attach` {number} 附加数据库的最大数量。
    * `likePatternLength` {number} LIKE 模式的最大长度。
    * `variableNumber` {number} SQL 变量的最大数量。
    * `triggerDepth` {number} 触发器递归的最大深度。
    * `ctes` {number} 单条 SQL 语句中允许的[公共表表达式][common table expressions]数量上限。如果 Node.js 所用的 SQLite 版本不支持此限制，可能没有此属性。

构造一个新的 `Database` 实例。

### `database.aggregate(name, options)`

<!-- YAML
added:
 - v24.0.0
 - v22.16.0
-->

向 SQLite 数据库注册一个新的聚合函数。此方法是对 [`sqlite3_create_window_function()`][] 的封装。

* `name` {string} 要创建的 SQLite 函数的名称。
* `options` {Object} 函数配置设置。
  * `deterministic` {boolean} 如果为 `true`，则在创建的函数上设置 [`SQLITE_DETERMINISTIC`][] 标志。**默认：** `false`。
  * `directOnly` {boolean} 如果为 `true`，则在创建的函数上设置 [`SQLITE_DIRECTONLY`][] 标志。**默认：** `false`。
  * `useBigIntArguments` {boolean} 如果为 `true`，则将传递给 `options.step` 和 `options.inverse` 的整数参数转换为 `BigInt`。如果为 `false`，则整数参数会以 JavaScript 数字的形式传递。**默认：** `false`。
  * `varargs` {boolean} 如果为 `true`，则调用 `options.step` 和 `options.inverse` 时可以传入任意数量的参数（从零到 [`SQLITE_MAX_FUNCTION_ARG`][]）。如果为 `false`，则调用 `inverse` 和 `step` 时必须传入恰好 `length` 个参数，且它们的 `length` 属性必须是整数。**默认：** `false`。
  * `start` {number | string | null | Array | Object | Function} 聚合函数的恒等值。初始化聚合函数时会使用此值。如果传入 {Function}，则恒等值为该函数的返回值。
  * `step` {Function} 对聚合中的每一行调用的函数。该函数接收当前状态和行值。此函数的返回值应为新状态。
  * `result` {Function} 用于获取聚合结果的函数。该函数接收最终状态，并应返回聚合结果。
  * `inverse` {Function} 提供此函数时，`aggregate` 方法将作为窗口函数工作。该函数接收当前状态和被移除的行值。此函数的返回值应为新状态。

作为窗口函数使用时，`result` 函数将被多次调用。

```cjs
const { Database } = require('node:sqlite');

const db = new Database(':memory:');
db.exec(`
  CREATE TABLE t3(x, y);
  INSERT INTO t3 VALUES ('a', 4),
                        ('b', 5),
                        ('c', 3),
                        ('d', 8),
                        ('e', 1);
`);

db.aggregate('sumint', {
  start: 0,
  step: (acc, value) => acc + value,
});

using query = db.prepare('SELECT sumint(y) as total FROM t3');
query.get(); // { total: 21 }
```

```mjs
import { Database } from 'node:sqlite';

const db = new Database(':memory:');
db.exec(`
  CREATE TABLE t3(x, y);
  INSERT INTO t3 VALUES ('a', 4),
                        ('b', 5),
                        ('c', 3),
                        ('d', 8),
                        ('e', 1);
`);

db.aggregate('sumint', {
  start: 0,
  step: (acc, value) => acc + value,
});

using query = db.prepare('SELECT sumint(y) as total FROM t3');
query.get(); // { total: 21 }
```

### `database.close()`

<!-- YAML
added: v22.5.0
-->

关闭数据库连接。如果数据库未打开，则会抛出异常。如果在语句执行期间（例如在用户定义函数、聚合函数、授权器回调或 [`'sqlite.db.query'`][] 订阅者内部）调用此方法，则会抛出 [`ERR_INVALID_STATE`][] 错误。此方法是对 [`sqlite3_close_v2()`][] 的封装。

### `database.loadExtension(path[, entryPoint])`

<!-- YAML
added:
  - v23.5.0
  - v22.13.0
-->

* `path` {string} 要加载的共享库路径。
* `entryPoint` {string} 扩展入口点函数的名称。省略时，SQLite 会从共享库文件名推导入口点；当推导出的名称不匹配时，请显式传入此参数。

将共享库加载到数据库连接中。此方法是对 [`sqlite3_load_extension()`][] 的封装。构造 `Database` 实例时必须启用 `allowExtension` 选项。

```mjs
import { Database } from 'node:sqlite';
const database = new Database(':memory:', { allowExtension: true });

// 使用从文件名推导出的入口点进行加载。
database.loadExtension('./decimal.dylib');

// 当推导出的名称不匹配时覆盖入口点。
database.loadExtension('./base64.dylib', 'sqlite3_base64_init');
```

```cjs
const { Database } = require('node:sqlite');
const database = new Database(':memory:', { allowExtension: true });

// 使用从文件名推导出的入口点进行加载。
database.loadExtension('./decimal.dylib');

// 当推导出的名称不匹配时覆盖入口点。
database.loadExtension('./base64.dylib', 'sqlite3_base64_init');
```

### `database.enableLoadExtension(allow)`

<!-- YAML
added:
  - v23.5.0
  - v22.13.0
-->

* `allow` {boolean} 是否允许加载扩展。

启用或禁用 `loadExtension` SQL 函数和 `loadExtension()` 方法。出于安全原因，如果构造时 `allowExtension` 为 `false`，则无法启用扩展加载。

### `database.enableDefensive(active)`

<!-- YAML
added:
  - v25.1.0
  - v24.12.0
-->

* `active` {boolean} 是否设置防御性标志。

启用或禁用防御性标志。当防御性标志处于活动状态时，允许普通 SQL 有意损坏数据库文件的语言特性将被禁用。
有关更多信息，请参阅 SQLite 文档中的 [`SQLITE_DBCONFIG_DEFENSIVE`][]。

### `database.location([dbName])`

<!-- YAML
added:
  - v24.0.0
  - v22.16.0
-->

* `dbName` {string} 数据库名称。可以是 `'main'`（默认主数据库）或通过 [`ATTACH DATABASE`][] 添加的任何其他数据库。**默认：** `'main'`。
* 返回：{string | null} 数据库文件的位置。当使用内存数据库时，此方法返回 null。

此方法是对 [`sqlite3_db_filename()`][] 的封装。

### `database.exec(sql)`

<!-- YAML
added: v22.5.0
-->

* `sql` {string} 要执行的 SQL 字符串。

此方法允许执行一个或多个 SQL 语句而不返回任何结果。当执行从文件读取的 SQL 语句时，此方法很有用。此方法是对 [`sqlite3_exec()`][] 的封装。

### `database.function(name[, options], fn)`

<!-- YAML
added:
  - v23.5.0
  - v22.13.0
-->

* `name` {string} 要创建的 SQLite 函数的名称。
* `options` {Object} 函数的可选配置设置。支持以下属性：
  * `deterministic` {boolean} 如果为 `true`，则在创建的函数上设置 [`SQLITE_DETERMINISTIC`][] 标志。**默认：** `false`。
  * `directOnly` {boolean} 如果为 `true`，则在创建的函数上设置 [`SQLITE_DIRECTONLY`][] 标志。**默认：** `false`。
  * `useBigIntArguments` {boolean} 如果为 `true`，则将传递给 `function` 的整数参数转换为 `BigInt`。如果为 `false`，则整数参数会以 JavaScript 数字的形式传递。**默认：** `false`。
  * `varargs` {boolean} 如果为 `true`，则调用 `function` 时可以传入任意数量的参数（从零到 [`SQLITE_MAX_FUNCTION_ARG`][]）。如果为 `false`，则调用 `function` 时必须传入恰好 `function.length` 个参数，且该值必须是整数。**默认：** `false`。
* `fn` {Function} 调用 SQLite 函数时要调用的 JavaScript 函数。此函数的返回值应为有效的 SQLite 数据类型：请参阅 [JavaScript 与 SQLite 类型转换][]。如果返回值为 `undefined`，则结果默认为 `NULL`。

此方法用于创建 SQLite 用户定义函数。此方法是对 [`sqlite3_create_function_v2()`][] 的封装。

### `database.setAuthorizer(callback)`

<!-- YAML
added: v24.10.0
changes:
  - version:
    - v26.8.0
    - v24.22.0
    pr-url: https://github.com/nodejs/node/pull/65156
    description: Accessing the invoking database connection from the authorizer
                 callback now throws.
-->

* `callback` {Function|null} 要设置的授权器函数，或使用 `null` 清除当前授权器。

设置一个授权器回调，当 SQLite 试图通过预编译语句访问数据或修改数据库模式时会调用它。
这可用于强制执行安全策略、审计访问，或限制某些操作。此方法是对 [`sqlite3_set_authorizer()`][] 的封装。

调用时，回调会接收五个参数：

* `actionCode` {number} 正在执行的操作类型（例如 `SQLITE_INSERT`、`SQLITE_UPDATE`、`SQLITE_SELECT`）。
* `arg1` {string|null} 第一个参数（取决于上下文，通常是表名）。
* `arg2` {string|null} 第二个参数（取决于上下文，通常是列名）。
* `dbName` {string|null} 数据库名称。
* `triggerOrView` {string|null} 导致访问的触发器或视图名称。

回调必须返回以下常量之一：

* `SQLITE_OK` - 允许该操作。
* `SQLITE_DENY` - 拒绝该操作（会导致错误）。
* `SQLITE_IGNORE` - 忽略该操作（静默跳过）。

SQLite 要求授权器回调不得修改调用它的数据库连接，包括预编译和步进执行语句。在回调仍位于调用栈上时，任何会执行此类操作的方法都会抛出代码为 `ERR_INVALID_STATE` 的错误，包括 `database.prepare()`、`database.exec()`、该连接语句的执行方法、迭代器和标签存储的方法，以及 `database.setAuthorizer()` 本身。其他连接仍可使用。

SQLite 也可能在执行期间因模式发生变化而重新预编译语句，因此回调也可能在 `statement.run()`、`statement.get()` 等类似方法内部被调用。

另外，当前正在执行的语句无法重新进入。对它调用 `statement.close()` 会释放正在运行的虚拟机，而通过 `statement.run()`、`statement.get()`、`statement.all()`、`statement.iterate()`、`iterator.next()`、`iterator.return()` 或等效的标签存储方法重新运行它，则会在执行过程中重置该虚拟机。这些操作都会改为抛出 `ERR_INVALID_STATE` 错误。这适用于 SQLite 在执行期间调用的任何回调，例如用户定义的函数。连接上的其他语句仍可使用。

在回调中仍可使用不涉及 SQLite 状态的操作：`sqlTagStore.clear()`（它只会丢弃缓存的语句），以及对已经耗尽的迭代器调用 `next()` 和 `return()`（它们会继续返回 `{ done: true }`）。

```cjs
const { Database, constants } = require('node:sqlite');
const db = new Database(':memory:');

// 设置一个拒绝所有建表操作的授权器
db.setAuthorizer((actionCode) => {
  if (actionCode === constants.SQLITE_CREATE_TABLE) {
    return constants.SQLITE_DENY;
  }
  return constants.SQLITE_OK;
});

// 这将正常运行
using query = db.prepare('SELECT 1');
query.get();

// 由于授权被拒绝，这里会抛出错误
try {
  db.exec('CREATE TABLE blocked (id INTEGER)');
} catch (err) {
  console.log('操作被阻止：', err.message);
}
```

```mjs
import { Database, constants } from 'node:sqlite';
const db = new Database(':memory:');

// 设置一个拒绝所有建表操作的授权器
db.setAuthorizer((actionCode) => {
  if (actionCode === constants.SQLITE_CREATE_TABLE) {
    return constants.SQLITE_DENY;
  }
  return constants.SQLITE_OK;
});

// 这将正常运行
using query = db.prepare('SELECT 1');
query.get();

// 由于授权被拒绝，这里会抛出错误
try {
  db.exec('CREATE TABLE blocked (id INTEGER)');
} catch (err) {
  console.log('操作被阻止：', err.message);
}
```

### `database.isOpen`

<!-- YAML
added:
  - v23.11.0
  - v22.15.0
-->

* 类型：{boolean} 数据库当前是否已打开。

### `database.isTransaction`

<!-- YAML
added：
  - v24.0.0
  - v22.16.0
-->

* 类型：{boolean} 数据库当前是否处于事务中。此方法是对 [`sqlite3_get_autocommit()`][] 的封装。

### `database.limits`

<!-- YAML
added:
 - v25.8.0
 - v24.15.0
changes:
  - version: REPLACEME
    pr-url: https://github.com/nodejs/node/pull/68378
    description: Added the `ctes` limit.
-->

* 类型：{Object}

一个用于在运行时获取和设置 SQLite 数据库限制的对象。
每个属性对应一个 SQLite 限制，都可以读取或写入。

```js
const db = new Database(':memory:');

// 读取当前限制
console.log(db.limits.length);

// 设置新的限制
db.limits.sqlLength = 100000;

// 将限制重置为其编译时最大值
db.limits.sqlLength = Infinity;
```

可用属性：`length`、`sqlLength`、`column`、`exprDepth`、`compoundSelect`、`vdbeOp`、`functionArg`、`attach`、`likePatternLength`、`variableNumber`、`triggerDepth`、`ctes`。

将某个属性设置为 `Infinity` 会将该限制重置为其编译时最大值。

### `database.open()`

<!-- YAML
added: v22.5.0
-->

打开 `Database` 构造函数 `path` 参数指定的数据库。仅当数据库不是通过构造函数打开时，才应使用此方法。如果数据库已经打开，则会抛出异常。

### `database.serialize([dbName])`

<!-- YAML
added:
 - v26.1.0
 - v24.16.0
-->

* `dbName` {string} 要序列化的数据库名称。可以是 `'main'`
  （默认主数据库）或通过 [`ATTACH DATABASE`][] 添加的任何其他数据库。**默认：** `'main'`。
* 返回：{Uint8Array} 数据库的二进制表示。

将数据库序列化为二进制表示，并以 `Uint8Array` 形式返回。
这对于保存、克隆或传输内存数据库很有用。此方法是对 [`sqlite3_serialize()`][] 的封装。

```mjs
import { Database } from 'node:sqlite';

const db = new Database(':memory:');
db.exec('CREATE TABLE t(key INTEGER PRIMARY KEY, value TEXT)');
db.exec("INSERT INTO t VALUES (1, 'hello')");
const buffer = db.serialize();
console.log(buffer.length); // 打印数据库的字节长度
```

```cjs
const { Database } = require('node:sqlite');

const db = new Database(':memory:');
db.exec('CREATE TABLE t(key INTEGER PRIMARY KEY, value TEXT)');
db.exec("INSERT INTO t VALUES (1, 'hello')");
const buffer = db.serialize();
console.log(buffer.length); // 打印数据库的字节长度
```

### `database.deserialize(buffer[, options])`

<!-- YAML
added:
 - v26.1.0
 - v24.16.0
-->

* `buffer` {Uint8Array} 数据库的二进制表示形式，例如
  [`database.serialize()`][] 的输出。
* `options` {Object} 反序列化的可选配置。
  * `dbName` {string} 要将数据库反序列化到的数据库名称。
    **默认值：** `'main'`。

将序列化的数据库加载到此连接中，替换当前数据库。反序列化后的数据库可写。即使后续操作失败，也会在尝试反序列化之前完成现有预准备语句。如果在数据库回调位于调用堆栈中时调用此方法，例如用户定义的函数、聚合函数、授权器，或变更集筛选器或冲突处理程序，则会抛出 [`ERR_INVALID_STATE`][] 错误。此方法是 [`sqlite3_deserialize()`][] 的包装器。

```mjs
import { Database } from 'node:sqlite';

const original = new Database(':memory:');
original.exec('CREATE TABLE t(key INTEGER PRIMARY KEY, value TEXT)');
original.exec("INSERT INTO t VALUES (1, 'hello')");
const buffer = original.serialize();
original.close();

const clone = new Database(':memory:');
clone.deserialize(buffer);
using query = clone.prepare('SELECT value FROM t');
console.log(query.get());
// 输出：{ value: 'hello' }
```

```cjs
const { Database } = require('node:sqlite');

const original = new Database(':memory:');
original.exec('CREATE TABLE t(key INTEGER PRIMARY KEY, value TEXT)');
original.exec("INSERT INTO t VALUES (1, 'hello')");
const buffer = original.serialize();
original.close();

const clone = new Database(':memory:');
clone.deserialize(buffer);
using query = clone.prepare('SELECT value FROM t');
console.log(query.get());
// 输出：{ value: 'hello' }
```

### `database.prepare(sql[, options])`

<!-- YAML
added: v22.5.0
changes:
  - version: v26.8.0
    pr-url: https://github.com/nodejs/node/pull/62757
    description: Add the `persistent` option.
  - version:
     - v26.8.0
     - v24.21.0
    pr-url: https://github.com/nodejs/node/pull/65157
    description: Throw `ERR_INVALID_ARG_VALUE` if `sql` contains no statements.
-->

* `sql` {string} 要编译为预准备语句的 SQL 字符串。
* `options` {Object} 预准备语句的可选配置。
  * `readBigInts` {boolean} 如果为 `true`，整数类型的字段将作为 `BigInt` 读取。
    **默认值：** 继承自数据库选项，或为 `false`。
  * `returnArrays` {boolean} 如果为 `true`，结果将以数组形式返回。
    **默认值：** 继承自数据库选项，或为 `false`。
  * `allowBareNamedParameters` {boolean} 如果为 `true`，允许绑定不带前缀字符的命名参数。**默认值：** 继承自数据库选项，或为 `true`。
  * `allowUnknownNamedParameters` {boolean} 如果为 `true`，则忽略未知的命名参数。**默认值：** 继承自数据库选项，或为 `false`。
  * `persistent` {boolean} 如果为 `true`，则向 SQLite 提示此语句将长期保留，并且可能会多次重用。SQLite 目前会通过避免使用旁路内存来响应此提示。对应于 [`SQLITE_PREPARE_PERSISTENT`][] 标志。**默认值：** `false`。
* 返回：{Statement} 预准备语句。

将 SQL 语句编译为[预准备语句][]。此方法是 [`sqlite3_prepare_v3()`][] 的包装器。

### `database.createTagStore([maxSize])`

<!-- YAML
added: v24.9.0
-->

* `maxSize` {integer} 要缓存的预编译语句最大数量。**默认：** `1000`。
* 返回：{SQLTagStore} 一个新的 SQL 标签存储，用于缓存预编译语句。

创建一个新的 [`SQLTagStore`]{}，它是预编译语句的最近最少使用（LRU）缓存。
这使得通过唯一标识符对它们进行标记后，可以高效复用预编译语句。

当执行带标签的 SQL 字面量时，`SQLTagStore` 会检查缓存中是否已存在对应 SQL 查询字符串的预编译语句。
如果存在，则使用缓存的语句。如果不存在，则创建新的预编译语句，执行它，然后存入缓存以供将来使用。
这种机制有助于避免反复解析和准备相同 SQL 语句的开销。

带标签语句会将模板字面量中的占位值作为参数绑定到底层预编译语句中。例如：

```js
sqlTagStore.get`SELECT ${value}`;
```

等同于：

```js
using statement = db.prepare('SELECT ?');
statement.get(value);
```

不过在第一个示例中，标签存储会缓存底层预编译语句以供将来使用。

> **注意：** 带标签的语句使用 `${value}` 语法将参数_绑定_到预处理语句。_不带标签_的模板字面量使用该语法进行字符串插值。
>
> ```js
> // This is a safe example of binding a parameter to a tagged statement.
> sqlTagStore.run`INSERT INTO t1 (id) VALUES (${id})`;
>
> // This is an *unsafe* example of an untagged template string.
> // `id` is interpolated into the query text as a string.
> // This can lead to SQL injection and data corruption.
> db.exec(`INSERT INTO t1 (id) VALUES (${id})`);
> ```

如果查询字符串相同（包括任何已绑定占位符的位置），标签存储会从缓存中匹配语句。

```js
// 以下语句会在缓存中匹配：
sqlTagStore.get`SELECT * FROM t1 WHERE id = ${id} AND active = 1`;
sqlTagStore.get`SELECT * FROM t1 WHERE id = ${12345} AND active = 1`;

// 以下语句不会匹配，因为查询字符串
// 和绑定的占位符不同：
sqlTagStore.get`SELECT * FROM t1 WHERE id = ${id} AND active = 1`;
sqlTagStore.get`SELECT * FROM t1 WHERE id = 12345 AND active = 1`;

// 以下语句不会匹配，因为匹配区分大小写：
sqlTagStore.get`SELECT * FROM t1 WHERE id = ${id} AND active = 1`;
sqlTagStore.get`select * from t1 where id = ${id} and active = 1`;
```

在带标签语句中绑定参数的唯一方式是使用 `${value}` 语法。不要在 SQL 查询字符串本身中添加参数绑定占位符（例如 `?`）。

```mjs
import { Database } from 'node:sqlite';

const db = new Database(':memory:');
const sql = db.createTagStore();

db.exec('CREATE TABLE users (id INT, name TEXT)');

// 使用 'run' 方法插入数据。
// 带标签字面量用于标识预编译语句。
sql.run`INSERT INTO users VALUES (1, 'Alice')`;
sql.run`INSERT INTO users VALUES (2, 'Bob')`;

// 使用 'get' 方法检索单行。
const name = 'Alice';
const user = sql.get`SELECT * FROM users WHERE name = ${name}`;
console.log(user); // { id: 1, name: 'Alice' }

// 使用 'all' 方法检索所有行。
const allUsers = sql.all`SELECT * FROM users ORDER BY id`;
console.log(allUsers);
// [
//   { id: 1, name: 'Alice' },
//   { id: 2, name: 'Bob' }
// ]
```

```cjs
const { Database } = require('node:sqlite');

const db = new Database(':memory:');
const sql = db.createTagStore();

db.exec('CREATE TABLE users (id INT, name TEXT)');

// 使用 'run' 方法插入数据。
// 带标签字面量用于标识预编译语句。
sql.run`INSERT INTO users VALUES (1, 'Alice')`;
sql.run`INSERT INTO users VALUES (2, 'Bob')`;

// 使用 'get' 方法检索单行。
const name = 'Alice';
const user = sql.get`SELECT * FROM users WHERE name = ${name}`;
console.log(user); // { id: 1, name: 'Alice' }

// 使用 'all' 方法检索所有行。
const allUsers = sql.all`SELECT * FROM users ORDER BY id`;
console.log(allUsers);
// [
//   { id: 1, name: 'Alice' },
//   { id: 2, name: 'Bob' }
// ]
```

### `database.createModule(name, options)`

<!-- YAML
added: v26.11.0
-->

* `name` {string} 虚拟表模块的名称。此名称用于
  `CREATE VIRTUAL TABLE ... USING name` 语句，也用作同名表名称。
* `options` {Object} 模块配置设置。
  * `columns` {Array} 列定义数组。每个元素都是一个对象，具有以下属性：
    * `name` {string} 列的名称。
    * `type` {string} 列声明的类型。必须是
      `'INTEGER'`、`'TEXT'`、`'REAL'`、`'BLOB'` 或 `'ANY'` 之一。
    * `hidden` {boolean} 如果为 `true`，则该列为隐藏列，并作为表值函数用法的参数。**默认值：** `false`。
  * `rows` {Function} 查询虚拟表时调用以生成行的函数。此函数会按定义顺序接收隐藏列（参数）的值。必须返回一个可迭代对象（例如数组或生成器），其中每个元素都是列值数组。
  * `directOnly` {boolean} 如果为 `true`，则虚拟表只能用于顶层 SQL 语句，不能用于触发器或视图中。**默认值：** `false`。
  * `useBigIntArguments` {boolean} 如果为 `true`，传递给 `rows` 的整数参数将转换为 `BigInt`。**默认值：** `false`。

向数据库注册虚拟表模块。此方法是 [`sqlite3_create_module_v2()`][] 的包装器。虚拟表允许 JavaScript 代码为 SQL 表提供底层数据。注册的模块可以通过两种方式使用：

* **同名表**：直接查询模块名称，无需创建表（例如，`SELECT * FROM module_name`）。
* **命名虚拟表**：使用 `CREATE VIRTUAL TABLE t USING module_name` 创建持久化虚拟表。

隐藏列可用于使用表值函数语法向 `rows` 函数传递参数（例如，`SELECT * FROM module_name(param1, param2)`）。

`rows` 产出的值遵循[写入 number 和 BigInt][Writing numbers and BigInts]中的规则。无论列声明的 `type` 为何，{number} 都存储为 `REAL`，{bigint} 都存储为 `INTEGER`。与普通表不同，虚拟表不会对它返回的值应用列亲和性。因此，当列需要按 `INTEGER` 存储时，应产出 {bigint}：

```js
db.createModule('counter', {
  columns: [{ name: 'value', type: 'INTEGER' }],
  *rows() {
    yield [1];   // typeof(value) is 'real'
    yield [2n];  // typeof(value) is 'integer'
  },
});
```

```cjs
const { Database } = require('node:sqlite');

const db = new Database(':memory:');

db.createModule('generate_series', {
  columns: [
    { name: 'value', type: 'INTEGER' },
    { name: 'start', type: 'INTEGER', hidden: true },
    { name: 'stop', type: 'INTEGER', hidden: true },
    { name: 'step', type: 'INTEGER', hidden: true },
  ],
  *rows(start, stop, step) {
    start ??= 0;
    stop ??= 10;
    step ??= 1;
    for (let i = start; i <= stop; i += step) {
      yield [i];
    }
  },
});

console.log(db.prepare('SELECT * FROM generate_series(1, 5, 1)').all());
// 打印： [ { value: 1 }, { value: 2 }, { value: 3 }, { value: 4 }, { value: 5 } ]
```

```mjs
import { Database } from 'node:sqlite';

const db = new Database(':memory:');

db.createModule('generate_series', {
  columns: [
    { name: 'value', type: 'INTEGER' },
    { name: 'start', type: 'INTEGER', hidden: true },
    { name: 'stop', type: 'INTEGER', hidden: true },
    { name: 'step', type: 'INTEGER', hidden: true },
  ],
  *rows(start, stop, step) {
    start ??= 0;
    stop ??= 10;
    step ??= 1;
    for (let i = start; i <= stop; i += step) {
      yield [i];
    }
  },
});

console.log(db.prepare('SELECT * FROM generate_series(1, 5, 1)').all());
// 打印： [ { value: 1 }, { value: 2 }, { value: 3 }, { value: 4 }, { value: 5 } ]
```

### `database.createSession([options])`

<!-- YAML
added:
  - v23.3.0
  - v22.12.0
-->

* `options` {Object} 会话的配置选项。
  * `table` {string} 要跟踪更改的特定表。默认会跟踪所有表的更改。
  * `db` {string} 要跟踪的数据库名称。当通过 [`ATTACH DATABASE`][] 添加了多个数据库时，这很有用。**默认：** `'main'`。
* 返回：{Session} 一个会话句柄。

创建并将会话附加到数据库。此方法是对 [`sqlite3session_create()`][] 和 [`sqlite3session_attach()`][] 的封装。

### `database.applyChangeset(changeset[, options])`

<!-- YAML
added:
  - v23.3.0
  - v22.12.0
-->

* `changeset` {Uint8Array} 二进制 changeset 或 patchset。

* `options` {Object} 用于配置如何应用更改的选项。
  * `filter` {Function} 对于 changeset 中至少包含一项更改的每个表，都会调用 `filter` 回调，并将表名作为第一个参数传入。如果返回值为假值，则不会尝试对该表应用任何更改。否则，如果返回值为真值或未提供 `filter` 回调，则会尝试应用与该表相关的所有更改。
  * `onConflict` {Function} 用于确定如何处理冲突的函数。该函数接收一个参数，其值可以是以下值之一：

    * `SQLITE_CHANGESET_DATA`：`DELETE` 或 `UPDATE` 更改不包含预期的“之前”值。
    * `SQLITE_CHANGESET_NOTFOUND`：不存在与 `DELETE` 或 `UPDATE` 更改的主键匹配的行。
    * `SQLITE_CHANGESET_CONFLICT`：`INSERT` 更改导致主键重复。
    * `SQLITE_CHANGESET_FOREIGN_KEY`：应用更改会违反外键约束。
    * `SQLITE_CHANGESET_CONSTRAINT`：应用更改会违反 `UNIQUE`、`CHECK` 或 `NOT NULL` 约束。

    该函数应返回以下值之一：

    * `SQLITE_CHANGESET_OMIT`：省略冲突的更改。
    * `SQLITE_CHANGESET_REPLACE`：用冲突更改替换现有值（仅适用于 `SQLITE_CHANGESET_DATA` 或 `SQLITE_CHANGESET_CONFLICT` 冲突）。
    * `SQLITE_CHANGESET_ABORT`：发生冲突时中止并回滚数据库。

    如果冲突处理函数中抛出错误，或者处理函数返回其他任何值，应用 changeset 将会中止并回滚数据库。

    **默认值**：返回 `SQLITE_CHANGESET_ABORT` 的函数。

* 返回值：{boolean} changeset 是否在未中止的情况下成功应用。

如果数据库未打开，则会抛出异常。此方法是对 [`sqlite3changeset_apply()`][] 的封装。

```mjs
import { Database } from 'node:sqlite';

const sourceDb = new Database(':memory:');
const targetDb = new Database(':memory:');

sourceDb.exec('CREATE TABLE data(key INTEGER PRIMARY KEY, value TEXT)');
targetDb.exec('CREATE TABLE data(key INTEGER PRIMARY KEY, value TEXT)');

const session = sourceDb.createSession();

using insert = sourceDb.prepare('INSERT INTO data (key, value) VALUES (?, ?)');
insert.run(1, 'hello');
insert.run(2, 'world');

const changeset = session.changeset();
targetDb.applyChangeset(changeset);
// changeset 现在已被应用，targetDb 中包含与 sourceDb 相同的数据。
```

```cjs
const { Database } = require('node:sqlite');

const sourceDb = new Database(':memory:');
const targetDb = new Database(':memory:');

sourceDb.exec('CREATE TABLE data(key INTEGER PRIMARY KEY, value TEXT)');
targetDb.exec('CREATE TABLE data(key INTEGER PRIMARY KEY, value TEXT)');

const session = sourceDb.createSession();

using insert = sourceDb.prepare('INSERT INTO data (key, value) VALUES (?, ?)');
insert.run(1, 'hello');
insert.run(2, 'world');

const changeset = session.changeset();
targetDb.applyChangeset(changeset);
// changeset 现在已被应用，targetDb 中包含与 sourceDb 相同的数据。
```

### `database[Symbol.dispose]()`

<!-- YAML
added:
  - v23.11.0
  - v22.15.0
changes:
 - version: v24.2.0
   pr-url: https://github.com/nodejs/node/pull/58467
   description: 不再是实验性功能。
-->

关闭数据库连接。如果数据库连接已经关闭，则此操作不执行任何操作。

## 类：`Session`

<!-- YAML
added:
  - v23.3.0
  - v22.12.0
-->

### `session.changeset()`

<!-- YAML
added:
  - v23.3.0
  - v22.12.0
-->

* 返回值：{Uint8Array} 可应用于其他数据库的二进制变更集。

检索自变更集创建以来包含所有变更的变更集。可以被多次调用。
如果数据库或会话未打开，则抛出异常。此方法是对 [`sqlite3session_changeset()`][] 的封装。

### `session.patchset()`

<!-- YAML
added:
  - v23.3.0
  - v22.12.0
-->

* 返回值：{Uint8Array} 可应用于其他数据库的二进制补丁集。

与上述方法类似，但生成更紧凑的补丁集。请参阅 SQLite 文档中的 [变更集和补丁集][]。
如果数据库或会话未打开，则抛出异常。此方法是
对 [`sqlite3session_patchset()`][] 的封装。

### `session.close()`

关闭会话。如果数据库或会话未打开，或者会话当前正在生成变更集或补丁集，则会抛出异常。如果在 SQLite 调用的回调中调用此方法，例如授权器回调、用户定义函数或 [`'sqlite.db.query'`][] 订阅者，则会抛出 [`ERR_INVALID_STATE`][] 错误，因为 SQLite 可能仍在使用该会话。此方法是对 [`sqlite3session_delete()`][] 的封装。

### `session[Symbol.dispose]()`

<!-- YAML
added:
  - v24.9.0
-->

关闭会话。如果会话已经关闭，则此操作不执行任何操作。如果会话当前正在生成变更集或补丁集，或者在 SQLite 调用的回调中调用此方法，且符合 [`session.close()`][] 的相同条件，则会抛出 [`ERR_INVALID_STATE`][] 错误。

## 类：`Statement`

<!-- YAML
added: v22.5.0
-->

此类表示单个 [预准备语句][]。此类不能
通过其构造函数实例化。相反，实例是通过
`database.prepare()` 方法创建的。此类暴露的所有 API 均执行
同步。

`StatementSync` 是 `Statement` 的弃用别名，为了与该类先前的名称保持向后兼容而保留。请参阅
[DEP0211](deprecations.md#dep0211-sqlitestatementsync)。

预准备语句是用于创建它的 SQL 的高效二进制表示形式。预准备语句支持参数化，可以使用不同的绑定值多次调用。参数还可以防止 [SQL 注入][] 攻击。因此，处理用户输入时，推荐使用预准备语句，而不是手工编写 SQL 字符串。

### 绑定参数

`all()`、`get()`、`iterate()` 和 `run()` 方法会在执行预处理语句之前，将它们的参数绑定到预处理语句的参数上。参数可以是匿名参数或命名参数。

匿名参数在 SQL 中写作 `?`，并按照传递给方法的参数顺序进行绑定。`?NNN` 形式会将 SQLite 参数索引 `NNN` 分配给占位符。避免混用编号参数和命名参数，因为它们共享参数索引。

```js
db.prepare('SELECT ? AS a, ? AS b').get('x', 42);
// { a: 'x', b: 42 }
db.prepare('SELECT ?2 AS a, ?1 AS b').get('first', 'second');
// { a: 'second', b: 'first' }
```

命名参数在 SQL 中以 `$`、`:` 或 `@` 之一作为前缀。它们从作为第一个参数传入的对象中绑定。如果在 SQL 中重复使用某个名称，则每次出现都会绑定相同的值。

```js
db.prepare('SELECT $a AS a, $b AS b').get({ $a: 1, $b: 2 });
// { a: 1, b: 2 }
db.prepare('SELECT :a AS a').get({ ':a': 1 });
// { a: 1 }
db.prepare('SELECT @a AS a').get({ '@a': 1 });
// { a: 1 }
db.prepare('SELECT $k AS a, $k AS b').get({ k: 7 });
// { a: 7, b: 7 }
```

上一个示例省略了对象键中的前缀字符。默认情况下允许使用不带前缀的名称；其注意事项请参见 [`statement.setAllowBareNamedParameters()`][]。

如果绑定的键不是该语句的参数名称，则会抛出 `ERR_INVALID_STATE` 错误，除非忽略未知的命名参数。请参见 [`statement.setAllowUnknownNamedParameters()`][]。

从未绑定的参数值为 `NULL`，绑定 `undefined` 也会产生相同效果，因此 `{ $a: undefined }` 和 `{}` 等效。由于 `undefined` 不是对象，将其作为 `namedParameters` 传入时，它会被绑定为匿名参数。

有关可绑定的值，请参阅 [JavaScript 与 SQLite 之间的类型转换][]。绑定任何其他值都会抛出 `ERR_INVALID_ARG_TYPE` 错误。

### `statement.all([namedParameters][, ...anonymousParameters])`

<!-- YAML
added: v22.5.0
changes:
  - version: v26.10.0
    pr-url: https://github.com/nodejs/node/pull/65709
    description: Bind `undefined` to `NULL`.
  - version:
     - v26.8.0
     - v24.21.0
    pr-url: https://github.com/nodejs/node/pull/62001
    description: Add support for boolean values in bound parameters.
  - version:
     - v26.8.0
     - v24.21.0
    pr-url: https://github.com/nodejs/node/pull/62061
    description: 为绑定参数添加对 `ArrayBuffer` 和 `SharedArrayBuffer` 对象的支持。
  - version:
    - v23.7.0
    - v22.14.0
    pr-url: https://github.com/nodejs/node/pull/56385
    description: "为 `anonymousParameters` 添加对 `DataView` 和类型化数组对象的支持。"
-->

* `namedParameters` {Object} 用于绑定命名参数的可选对象。此对象的键用于配置映射。
* `...anonymousParameters`
  {undefined|null|number|bigint|boolean|string|Buffer|TypedArray|DataView|ArrayBuffer|SharedArrayBuffer}
  要绑定到匿名参数的零个或多个值。
* 返回值：{Array} 对象数组。每个对象对应于执行预准备语句所返回的一行。每个对象的键和值对应于该行的列名和值。

此方法执行预处理语句，并以对象数组的形式返回所有结果。如果预处理语句不返回任何结果，此方法将返回一个空数组。预处理语句的[参数将使用][] `namedParameters` 和 `anonymousParameters` 中的值进行绑定。参见[绑定参数][]。

### `statement.close()`

<!-- YAML
added:
  - v26.8.0
  - v24.22.0
-->

终结预准备语句。如果语句已经终结，则会抛出异常。如果此语句当前正在执行，则会抛出 [`ERR_INVALID_STATE`][] 错误；当从语句本身触发的回调中调用此方法时，就会发生这种情况，例如用户定义函数、聚合函数或 [`'sqlite.db.query'`][] 订阅者。从这类回调中可以终结同一连接上的空闲语句。此方法是对 [`sqlite3_finalize()`][] 的封装。

### `statement.columnCount`

<!-- YAML
added: v27.0.0-alpha.0.2.0
-->

* 类型：{number} 预处理语句返回的结果集中的列数。

对于不返回数据的语句，例如不带 `RETURNING` 子句的 `INSERT`、`UPDATE` 和 `DELETE`，此属性为 `0`。此属性封装了 [`sqlite3_column_count()`][]。

### `statement.columns()`

<!-- YAML
added:
  - v23.11.0
  - v22.16.0
-->

* 返回：{Array} 对象数组。每个对象对应于预准备语句中的一列，并包含以下属性：
  * `column` {string|null} 源表中未使用别名的列名；如果该列是表达式或子查询的结果，则为 `null`。此属性是 [`sqlite3_column_origin_name()`][] 的结果。
  * `database` {string|null} 源数据库中未使用别名的名称；如果该列是表达式或子查询的结果，则为 `null`。此属性是 [`sqlite3_column_database_name()`][] 的结果。
  * `name` {string} 在 `SELECT` 语句结果集中的列名。此属性是 [`sqlite3_column_name()`][] 的结果。
  * `table` {string|null} 源表中未使用别名的名称；如果该列是表达式或子查询的结果，则为 `null`。此属性是 [`sqlite3_column_table_name()`][] 的结果。
  * `type` {string|null} 列声明的数据类型；如果该列是表达式或子查询的结果，则为 `null`。此属性是 [`sqlite3_column_decltype()`][] 的结果。

此方法用于检索有关预准备语句返回的列的信息。

### `statement.expandedSQL`

<!-- YAML
added: v22.5.0
-->

* 类型：{string} 扩展为包含参数值的源 SQL。

预准备语句的源 SQL 文本，其中参数
占位符已被此预准备语句最近一次执行期间使用的值替换。此属性是
对 [`sqlite3_expanded_sql()`][] 的封装。

### `statement.get([namedParameters][, ...anonymousParameters])`

<!-- YAML
added: v22.5.0
changes:
  - version: v26.10.0
    pr-url: https://github.com/nodejs/node/pull/65709
    description: Bind `undefined` to `NULL`.
  - version:
     - v26.8.0
     - v24.21.0
    pr-url: https://github.com/nodejs/node/pull/62001
    description: Add support for boolean values in bound parameters.
  - version:
     - v26.8.0
     - v24.21.0
    pr-url: https://github.com/nodejs/node/pull/62061
    description: 为绑定参数中的 `ArrayBuffer` 和 `SharedArrayBuffer` 对象添加支持。
  - version:
    - v23.7.0
    - v22.14.0
    pr-url: https://github.com/nodejs/node/pull/56385
    description: "为 `anonymousParameters` 添加对 `DataView` 和类型化数组对象的支持。"
-->

* `namedParameters` {Object} 用于绑定命名参数的可选对象。此对象的键用于配置映射。
* `...anonymousParameters`
  {undefined|null|number|bigint|boolean|string|Buffer|TypedArray|DataView|ArrayBuffer|SharedArrayBuffer}
  要绑定到匿名参数的零个或多个值。
* 返回值：{Object|undefined} 对象，对应于执行预准备语句返回的第一行。该对象的键和值对应于该行的列名和值。如果数据库没有返回任何行，则此方法返回 `undefined`。

此方法执行准备好的语句，并将第一个结果作为对象返回。如果准备好的语句不返回任何结果，则此方法返回 `undefined`。准备好的语句的[参数使用][] `namedParameters` 和 `anonymousParameters` 中的值进行绑定。参见[绑定参数][]。

### `statement.iterate([namedParameters][, ...anonymousParameters])`

<!-- YAML
added:
  - v23.4.0
  - v22.13.0
changes:
  - version: v26.10.0
    pr-url: https://github.com/nodejs/node/pull/65709
    description: Bind `undefined` to `NULL`.
  - version:
     - v26.8.0
     - v24.21.0
    pr-url: https://github.com/nodejs/node/pull/62001
    description: Add support for boolean values in bound parameters.
  - version:
     - v26.8.0
     - v24.21.0
    pr-url: https://github.com/nodejs/node/pull/62061
    description: 添加对绑定参数中 `ArrayBuffer` 和 `SharedArrayBuffer` 对象的支持。
  - version:
    - v23.7.0
    - v22.14.0
    pr-url: https://github.com/nodejs/node/pull/56385
    description: "为 `anonymousParameters` 添加对 `DataView` 和类型化数组对象的支持。"
-->

* `namedParameters` {Object} 用于绑定命名参数的可选对象。此对象的键用于配置映射。
* `...anonymousParameters`
  {undefined|null|number|bigint|boolean|string|Buffer|TypedArray|DataView|ArrayBuffer|SharedArrayBuffer}
  要绑定到匿名参数的零个或多个值。
* 返回值：{Iterator} 对象的可迭代迭代器。每个对象对应于执行预准备语句所返回的一行。每个对象的键和值对应于该行的列名和值。

此方法执行预准备语句，并返回一个由对象组成的迭代器。如果预准备语句不返回任何结果，此方法将返回一个空迭代器。预准备语句的[参数将使用 `namedParameters` 和 `anonymousParameters` 中的值进行绑定][Binding parameters][]。参见
[绑定参数][]。

### `statement.resetStats()`

<!-- YAML
added: v26.8.0
-->

将 [`statement.stat()`][] 报告的每个计数器重置为零，但 `memused` 除外；该计数器报告当前内存使用量，无法重置。此方法是对 [`sqlite3_stmt_status()`][] 的封装，可用于衡量特定工作负载，而不受同一预准备语句此前执行所累积的计数影响。

### `statement.run([namedParameters][, ...anonymousParameters])`

<!-- YAML
added: v22.5.0
changes:
  - version: v26.10.0
    pr-url: https://github.com/nodejs/node/pull/65709
    description: Bind `undefined` to `NULL`.
  - version:
     - v26.8.0
     - v24.21.0
    pr-url: https://github.com/nodejs/node/pull/62001
    description: Add support for boolean values in bound parameters.
  - version:
     - v26.8.0
     - v24.21.0
    pr-url: https://github.com/nodejs/node/pull/62061
    description: 支持绑定参数中的 `ArrayBuffer` 和 `SharedArrayBuffer` 对象。
  - version:
    - v23.7.0
    - v22.14.0
    pr-url: https://github.com/nodejs/node/pull/56385
    description: "为 `anonymousParameters` 添加对 `DataView` 和类型化数组对象的支持。"
-->

* `namedParameters` {Object} 用于绑定命名参数的可选对象。此对象的键用于配置映射。
* `...anonymousParameters`
  {undefined|null|number|bigint|boolean|string|Buffer|TypedArray|DataView|ArrayBuffer|SharedArrayBuffer}
  要绑定到匿名参数的零个或多个值。
* 返回值：{Object}
  * `changes` {number|bigint} 最近完成的 `INSERT`、`UPDATE` 或 `DELETE` 语句所修改、插入或删除的行数。此字段的类型取决于预准备语句的配置，可以是数字或 `BigInt`。此属性是 [`sqlite3_changes64()`][] 的结果。
  * `lastInsertRowid` {number|bigint} 最近插入行的 rowid。此字段的类型取决于预准备语句的配置，可以是数字或 `BigInt`。此属性是 [`sqlite3_last_insert_rowid()`][] 的结果。

此方法执行预处理语句，并返回一个概述所产生更改的对象。预处理语句的[参数使用绑定]，绑定时使用 `namedParameters` 和 `anonymousParameters` 中的值。请参阅[绑定参数][]。

### `statement.setAllowBareNamedParameters(enabled)`

<!-- YAML
added: v22.5.0
-->

* `enabled` {boolean} 启用或禁用对绑定命名参数
  无前缀字符的支持。

SQLite 参数的名称以一个前缀字符开头。不过，除了美元符号之外，
这些前缀字符在用作对象键时还需要额外的引号。

为了提升易用性，`node:sqlite` 默认允许使用裸命名参数，即在
JavaScript 代码中不需要前缀字符。可以使用此方法禁用该行为，
要求绑定时使用前缀字符。允许使用裸命名参数时，需要注意以下几点：

* SQL 中仍然需要前缀字符。
* JavaScript 中仍然允许前缀字符。事实上，前缀名称
  将具有稍好的绑定性能。
* 在同一预准备语句中使用歧义的命名参数，例如 `$k` 和 `@k`，
  将导致异常，因为无法确定如何绑定
  裸名称。

### `statement.setAllowUnknownNamedParameters(enabled)`

<!-- YAML
added:
  - v23.11.0
  - v22.15.0
-->

* `enabled` {boolean} 启用或禁用对未知命名参数的支持。

默认情况下，如果在绑定参数时遇到未知名称，则
抛出异常。此方法允许忽略未知的命名参数。

### `statement.setReturnArrays(enabled)`

<!-- YAML
added:
  - v24.0.0
  - v22.16.0
-->

* `enabled` {boolean} 启用或禁用将查询结果作为数组返回。

启用时，`all()`、`get()` 和 `iterate()` 方法返回的查询结果将作为数组返回，而不是
对象。

### `statement.setReadBigInts(enabled)`

<!-- YAML
added: v22.5.0
-->

* `enabled` {boolean} 启用或禁用读取
  数据库中的 `INTEGER` 字段时使用 `BigInt`。

从数据库读取时，SQLite `INTEGER` 默认映射到 JavaScript
数字。但是，SQLite `INTEGER` 可以存储比
JavaScript 数字能够表示的值更大的值。在这种情况下，此方法可用于
使用 JavaScript `BigInt` 读取 `INTEGER` 数据。此方法对数据库写入操作
没有影响，其中数字和 `BigInt` 始终都受支持。

### `statement.sourceSQL`

<!-- YAML
added: v22.5.0
-->

* 类型：{string} 用于创建此预准备语句的源 SQL。

预准备语句的源 SQL 文本。此属性是
对 [`sqlite3_sql()`][] 的封装。

### `statement[Symbol.dispose]()`

<!-- YAML
added:
  - v26.8.0
  - v24.22.0
-->

终结预准备语句。如果预准备语句已经终结，则此操作不执行任何操作。如果此语句当前正在执行，且符合 [`statement.close()`][] 的相同条件，则会抛出 [`ERR_INVALID_STATE`][] 错误。

### `statement.stat(counter)`

<!-- YAML
added: v26.8.0
-->

* `counter` {string} 要读取的计数器名称。可选值包括：

  * `'fullscanStep'` SQLite 执行全表扫描时在表中向前步进的次数。
  * `'sort'` 排序操作发生的次数。
  * `'autoindex'` 为帮助加快联接而自动创建的临时索引中插入的行数。
  * `'vmStep'` 预准备语句执行的虚拟机操作次数。
  * `'reprepare'` 由于架构变更或绑定参数变更，语句自动重新准备的次数。
  * `'run'` 预准备语句启动的执行周期数。
  * `'filterMiss'` Bloom 过滤器返回结果、导致联接步骤必须照常处理的次数。
  * `'filterHit'` Bloom 过滤器返回未找到结果、导致跳过联接步骤的次数。
  * `'memused'` 用于存储预准备语句的堆内存近似字节数。

* 返回值：{number} 所请求计数器的当前值。

返回 SQLite 为此预编译语句跟踪的一个运行时计数器。此方法是 [`sqlite3_stmt_status()`][] 的封装，不会重置计数器。断言语句不会执行全表扫描（`statement.stat('fullscanStep') === 0`）是防止性能退化的有效检查。

`'filterMiss'` 和 `'filterHit'` 计数器需要 SQLite 3.38.0 或更高版本。使用较旧 SQLite 并通过 `--shared-sqlite` 链接的构建不会公开这些计数器，传入任一名称都会抛出 `ERR_INVALID_ARG_VALUE`。

## 类：`SQLTagStore`

<!-- YAML
added: v24.9.0
-->

此类表示一个用于存储预编译语句的单 LRU（最近最少使用）缓存。

此类的实例是通过 [`database.createTagStore()`][] 方法创建的，而不是使用构造函数。该存储基于提供的 SQL 查询字符串缓存预编译语句。当再次看到相同的查询时，存储会检索缓存的语句并通过参数绑定安全地应用新值，从而防止 SQL 注入等攻击。

缓存有一个默认为 1000 条语句的 `maxSize`，但可以提供自定义大小（例如，`database.createTagStore(100)`）。此类暴露的所有 API 均同步执行。

### `sqlTagStore.all(stringElements[, ...boundParameters])`

<!-- YAML
added: v24.9.0
changes:
  - version: v26.10.0
    pr-url: https://github.com/nodejs/node/pull/65709
    description: 将 `undefined` 绑定到 `NULL`。
  - version:
     - v26.8.0
     - v24.21.0
    pr-url: https://github.com/nodejs/node/pull/62001
    description: 添加对绑定参数中布尔值的支持。
  - version:
     - v26.8.0
     - v24.21.0
    pr-url: https://github.com/nodejs/node/pull/62061
    description: 添加对绑定参数中 `ArrayBuffer` 和 `SharedArrayBuffer` 对象的支持。
-->

* `stringElements` {string\[]} 包含 SQL 查询的模板字面量元素。
* `...boundParameters`
  {undefined|null|number|bigint|boolean|string|Buffer|TypedArray|DataView|ArrayBuffer|SharedArrayBuffer}
  要绑定到模板字符串中占位符的参数值。
* 返回值：{Array} 一个对象数组，表示查询返回的行。

执行给定的 SQL 查询并将所有结果行作为对象数组返回。

此函数旨在用作模板字面量标签，而不是直接调用。

### `sqlTagStore.get(stringElements[, ...boundParameters])`

<!-- YAML
added: v24.9.0
changes:
  - version: v26.10.0
    pr-url: https://github.com/nodejs/node/pull/65709
    description: 将 `undefined` 绑定到 `NULL`。
  - version:
     - v26.8.0
     - v24.21.0
    pr-url: https://github.com/nodejs/node/pull/62001
    description: 添加对绑定参数中布尔值的支持。
  - version:
     - v26.8.0
     - v24.21.0
    pr-url: https://github.com/nodejs/node/pull/62061
    description: 添加对绑定参数中 `ArrayBuffer` 和 `SharedArrayBuffer` 对象的支持。
-->

* `stringElements` {string\[]} 包含 SQL 查询的模板字面量元素。
* `...boundParameters`
  {undefined|null|number|bigint|boolean|string|Buffer|TypedArray|DataView|ArrayBuffer|SharedArrayBuffer}
  要绑定到模板字符串中占位符的参数值。
* 返回值：{Object | undefined} 一个对象，表示查询返回的第一行；如果没有返回行，则为 `undefined`。

执行给定的 SQL 查询并将第一行结果作为对象返回。

此函数旨在用作模板字面量标签，而不是直接调用。

### `sqlTagStore.iterate(stringElements[, ...boundParameters])`

<!-- YAML
added: v24.9.0
changes:
  - version: v26.10.0
    pr-url: https://github.com/nodejs/node/pull/65709
    description: 将 `undefined` 绑定到 `NULL`。
  - version:
     - v26.8.0
     - v24.21.0
    pr-url: https://github.com/nodejs/node/pull/62001
    description: 添加对绑定参数中布尔值的支持。
  - version:
     - v26.8.0
     - v24.21.0
    pr-url: https://github.com/nodejs/node/pull/62061
    description: 添加对绑定参数中 `ArrayBuffer` 和 `SharedArrayBuffer` 对象的支持。
-->

* `stringElements` {string\[]} 包含 SQL 查询的模板字面量元素。
* `...boundParameters`
  {undefined|null|number|bigint|boolean|string|Buffer|TypedArray|DataView|ArrayBuffer|SharedArrayBuffer}
  要绑定到模板字符串中占位符的参数值。
* 返回值：{Iterator} 一个迭代器，生成表示查询返回行的对象。

执行给定的 SQL 查询并返回结果行的迭代器。

此函数旨在用作模板字面量标签，而不是直接调用。

### `sqlTagStore.run(stringElements[, ...boundParameters])`

<!-- YAML
added: v24.9.0
changes:
  - version: v26.10.0
    pr-url: https://github.com/nodejs/node/pull/65709
    description: 将 `undefined` 绑定到 `NULL`。
  - version:
     - v26.8.0
     - v24.21.0
    pr-url: https://github.com/nodejs/node/pull/62001
    description: 添加对绑定参数中布尔值的支持。
  - version:
     - v26.8.0
     - v24.21.0
    pr-url: https://github.com/nodejs/node/pull/62061
    description: 添加对绑定参数中 `ArrayBuffer` 和 `SharedArrayBuffer` 对象的支持。
-->

* `stringElements` {string\[]} 包含 SQL 查询的模板字面量元素。
* `...boundParameters`
  {undefined|null|number|bigint|boolean|string|Buffer|TypedArray|DataView|ArrayBuffer|SharedArrayBuffer}
  要绑定到模板字符串中占位符的参数值。
* 返回值：{Object} 一个对象，包含有关执行的信息，包括 `changes` 和 `lastInsertRowid`。

执行给定的 SQL 查询，预期不返回任何行（例如，INSERT、UPDATE、DELETE）。

此函数旨在用作模板字面量标签，而不是直接调用。

### `sqlTagStore.size`

<!-- YAML
added: v24.9.0
changes:
  - version:
     - v25.5.0
     - v24.13.1
    pr-url: https://github.com/nodejs/node/pull/60246
    description: 从方法更改为 getter。
-->

* 类型：{integer}

一个只读属性，返回缓存中当前预编译语句的数量。

### `sqlTagStore.capacity`

<!-- YAML
added: v24.9.0
-->

* 类型：{integer}

一个只读属性，返回缓存可以容纳的最大预编译语句数量。

### `sqlTagStore.db`

<!-- YAML
added: v24.9.0
-->

* 类型：{Database}

一个只读属性，返回与此 `SQLTagStore` 关联的 `Database` 对象。

### `sqlTagStore.clear()`

<!-- YAML
added: v24.9.0
-->

重置 LRU 缓存，清除所有存储的预编译语句。

## `sqlite.backup(sourceDb, path[, options])`

<!-- YAML
added:
  - v23.8.0
  - v22.16.0
changes:
  - version: v23.10.0
    pr-url: https://github.com/nodejs/node/pull/56991
    description: "`path` 参数现在支持 Buffer 和 URL 对象。"
-->

* `sourceDb` {Database} 要备份的数据库。源数据库必须处于打开状态。
* `path` {string | Buffer | URL} 创建备份的路径。如果文件已存在，则会覆盖其内容。启用[权限模型][Permission Model]时，不支持 {URL} 对象和 [URI 文件名][URI filenames]（以 `file:` 开头的路径），使用时会抛出异常。
* `options` {Object} 备份的可选配置。支持以下属性：
  * `source` {string} 源数据库的名称。可以是 `'main'`（默认主数据库），也可以是通过 [`ATTACH DATABASE`][] 添加的任何其他数据库。**默认值：** `'main'`。
  * `target` {string} 目标数据库的名称。可以是 `'main'`（默认主数据库），也可以是通过 [`ATTACH DATABASE`][] 添加的任何其他数据库。**默认值：** `'main'`。
  * `rate` {integer} 备份过程中每批要传输的正页数。**默认值：** `100`。
  * `progress` {Function} 可选的回调函数，在每个备份步骤后调用。传递给此回调的参数是一个 {Object}，包含 `remainingPages` 和 `totalPages` 属性，用于描述备份操作的当前进度。
* 返回值：{Promise} 一个 Promise，完成时兑现为已备份页面总数；如果发生错误，则拒绝。

此方法进行数据库备份。此方法抽象了 [`sqlite3_backup_init()`][]、[`sqlite3_backup_step()`][] 和 [`sqlite3_backup_finish()`][] 函数。

备份过程中可以正常使用备份的数据库。来自同一连接（即同一个 {Database} 对象）的变更会立即反映在备份中。不过，来自其他连接的变更会导致备份过程重新开始。

```cjs
const { backup, Database } = require('node:sqlite');

(async () => {
  const sourceDb = new Database('source.db');
  const totalPagesTransferred = await backup(sourceDb, 'backup.db', {
    rate: 1, // 一次复制一页。
    progress: ({ totalPages, remainingPages }) => {
      console.log('Backup in progress', { totalPages, remainingPages });
    },
  });

  console.log('Backup completed', totalPagesTransferred);
})();
```

```mjs
import { backup, Database } from 'node:sqlite';

const sourceDb = new Database('source.db');
const totalPagesTransferred = await backup(sourceDb, 'backup.db', {
  rate: 1, // 一次复制一页。
  progress: ({ totalPages, remainingPages }) => {
    console.log('Backup in progress', { totalPages, remainingPages });
  },
});

console.log('Backup completed', totalPagesTransferred);
```

## `sqlite.constants`

<!-- YAML
added:
  - v23.5.0
  - v22.13.0
-->

* 类型：{Object}

一个包含 SQLite 操作常用常量的对象。

### SQLite 常量

以下常量由 `sqlite.constants` 对象导出。

#### 冲突解决常量

以下常量之一可作为传递给 [`database.applyChangeset()`][] 的 `onConflict` 冲突解决处理程序的参数。另请参阅 SQLite 文档中的 [传递给冲突处理程序的常量][]。

<table>
  <tr>
    <th>常量</th>
    <th>描述</th>
  </tr>
  <tr>
    <td><code>SQLITE_CHANGESET_DATA</code></td>
    <td>当处理 DELETE 或 UPDATE 变更时，如果数据库中存在具有所需主键字段的行，但更新修改的一个或多个其他（非主键）字段不包含预期的“之前”值，则使用此常量调用冲突处理程序。</td>
  </tr>
  <tr>
    <td><code>SQLITE_CHANGESET_NOTFOUND</code></td>
    <td>当处理 DELETE 或 UPDATE 变更时，如果数据库中不存在具有所需主键字段的行，则使用此常量调用冲突处理程序。</td>
  </tr>
  <tr>
    <td><code>SQLITE_CHANGESET_CONFLICT</code></td>
    <td>在处理 INSERT 变更时，如果操作会导致主键值重复，则将此常量传递给冲突处理程序。</td>
  </tr>
  <tr>
    <td><code>SQLITE_CHANGESET_CONSTRAINT</code></td>
    <td>如果应用变更时发生任何其他约束冲突（即 UNIQUE、CHECK 或 NOT NULL 约束），则会使用此常量调用冲突处理程序。</td>
  </tr>
  <tr>
    <td><code>SQLITE_CHANGESET_FOREIGN_KEY</code></td>
    <td>如果启用了外键处理，并且应用变更集后数据库处于包含外键冲突的状态，则在提交变更集之前，会恰好使用此常量调用冲突处理程序一次。如果冲突处理程序返回 <code>SQLITE_CHANGESET_OMIT</code>，则会提交这些变更，包括导致外键约束冲突的变更。或者，如果它返回 <code>SQLITE_CHANGESET_ABORT</code>，则会回滚变更集。</td>
  </tr>
</table>

以下常量之一必须由传递给 [`database.applyChangeset()`][] 的 `onConflict` 冲突解决处理程序返回。另请参阅 SQLite 文档中的 [从冲突处理程序返回的常量][]。

<table>
  <tr>
    <th>常量</th>
    <th>描述</th>
  </tr>
  <tr>
    <td><code>SQLITE_CHANGESET_OMIT</code></td>
    <td>省略冲突的更改。</td>
  </tr>
  <tr>
    <td><code>SQLITE_CHANGESET_REPLACE</code></td>
    <td>冲突的更改替换现有值。请注意，仅当冲突类型为 <code>SQLITE_CHANGESET_DATA</code> 或 <code>SQLITE_CHANGESET_CONFLICT</code> 时，才能返回此值。</td>
  </tr>
  <tr>
    <td><code>SQLITE_CHANGESET_ABORT</code></td>
    <td>当更改遇到冲突时中止并回滚数据库。</td>
  </tr>
</table>

#### 授权常量

以下常量与 [`database.setAuthorizer()`][] 方法一起使用。

##### 授权结果代码

以下常量之一必须从传递给 [`database.setAuthorizer()`][] 的授权回调函数返回。

<table>
  <tr>
    <th>常量</th>
    <th>描述</th>
  </tr>
  <tr>
    <td><code>SQLITE_OK</code></td>
    <td>允许操作正常进行。</td>
  </tr>
  <tr>
    <td><code>SQLITE_DENY</code></td>
    <td>拒绝操作并导致返回错误。</td>
  </tr>
  <tr>
    <td><code>SQLITE_IGNORE</code></td>
    <td>忽略操作并继续，就好像从未请求过它一样。</td>
  </tr>
</table>

##### 授权操作代码

以下常量作为第一个参数传递给授权回调函数，以指示正在授权的操作类型。

<table>
  <tr>
    <th>常量</th>
    <th>描述</th>
  </tr>
  <tr>
    <td><code>SQLITE_CREATE_INDEX</code></td>
    <td>创建索引</td>
  </tr>
  <tr>
    <td><code>SQLITE_CREATE_TABLE</code></td>
    <td>创建表</td>
  </tr>
  <tr>
    <td><code>SQLITE_CREATE_TEMP_INDEX</code></td>
    <td>创建临时索引</td>
  </tr>
  <tr>
    <td><code>SQLITE_CREATE_TEMP_TABLE</code></td>
    <td>创建临时表</td>
  </tr>
  <tr>
    <td><code>SQLITE_CREATE_TEMP_TRIGGER</code></td>
    <td>创建临时触发器</td>
  </tr>
  <tr>
    <td><code>SQLITE_CREATE_TEMP_VIEW</code></td>
    <td>创建临时视图</td>
  </tr>
  <tr>
    <td><code>SQLITE_CREATE_TRIGGER</code></td>
    <td>创建触发器</td>
  </tr>
  <tr>
    <td><code>SQLITE_CREATE_VIEW</code></td>
    <td>创建视图</td>
  </tr>
  <tr>
    <td><code>SQLITE_DELETE</code></td>
    <td>从表中删除</td>
  </tr>
  <tr>
    <td><code>SQLITE_DROP_INDEX</code></td>
    <td>删除索引</td>
  </tr>
  <tr>
    <td><code>SQLITE_DROP_TABLE</code></td>
    <td>删除表</td>
  </tr>
  <tr>
    <td><code>SQLITE_DROP_TEMP_INDEX</code></td>
    <td>删除临时索引</td>
  </tr>
  <tr>
    <td><code>SQLITE_DROP_TEMP_TABLE</code></td>
    <td>删除临时表</td>
  </tr>
  <tr>
    <td><code>SQLITE_DROP_TEMP_TRIGGER</code></td>
    <td>删除临时触发器</td>
  </tr>
  <tr>
    <td><code>SQLITE_DROP_TEMP_VIEW</code></td>
    <td>删除临时视图</td>
  </tr>
  <tr>
    <td><code>SQLITE_DROP_TRIGGER</code></td>
    <td>删除触发器</td>
  </tr>
  <tr>
    <td><code>SQLITE_DROP_VIEW</code></td>
    <td>删除视图</td>
  </tr>
  <tr>
    <td><code>SQLITE_INSERT</code></td>
    <td>插入到表中</td>
  </tr>
  <tr>
    <td><code>SQLITE_PRAGMA</code></td>
    <td>执行 PRAGMA 语句</td>
  </tr>
  <tr>
    <td><code>SQLITE_READ</code></td>
    <td>从表中读取</td>
  </tr>
  <tr>
    <td><code>SQLITE_SELECT</code></td>
    <td>执行 SELECT 语句</td>
  </tr>
  <tr>
    <td><code>SQLITE_TRANSACTION</code></td>
    <td>开始、提交或回滚事务</td>
  </tr>
  <tr>
    <td><code>SQLITE_UPDATE</code></td>
    <td>更新表</td>
  </tr>
  <tr>
    <td><code>SQLITE_ATTACH</code></td>
    <td>附加数据库</td>
  </tr>
  <tr>
    <td><code>SQLITE_DETACH</code></td>
    <td>分离数据库</td>
  </tr>
  <tr>
    <td><code>SQLITE_ALTER_TABLE</code></td>
    <td>修改表</td>
  </tr>
  <tr>
    <td><code>SQLITE_REINDEX</code></td>
    <td>重新索引</td>
  </tr>
  <tr>
    <td><code>SQLITE_ANALYZE</code></td>
    <td>分析数据库</td>
  </tr>
  <tr>
    <td><code>SQLITE_CREATE_VTABLE</code></td>
    <td>创建虚拟表</td>
  </tr>
  <tr>
    <td><code>SQLITE_DROP_VTABLE</code></td>
    <td>删除虚拟表</td>
  </tr>
  <tr>
    <td><code>SQLITE_FUNCTION</code></td>
    <td>使用函数</td>
  </tr>
  <tr>
    <td><code>SQLITE_SAVEPOINT</code></td>
    <td>创建、释放或回滚保存点</td>
  </tr>
  <tr>
    <td><code>SQLITE_COPY</code></td>
    <td>复制数据（旧版）</td>
  </tr>
  <tr>
    <td><code>SQLITE_RECURSIVE</code></td>
    <td>递归查询</td>
  </tr>
</table>

[Binding parameters]: #binding-parameters
[Changesets and Patchsets]: https://www.sqlite.org/sessionintro.html#changesets_and_patchsets
[Constants Passed To The Conflict Handler]: https://www.sqlite.org/session/c_changeset_conflict.html
[Constants Returned From The Conflict Handler]: https://www.sqlite.org/session/c_changeset_abort.html
[Limit Constants]: https://www.sqlite.org/c3ref/c_limit_attached.html
[Permission Model]: permissions.md#permission-model
[Run-Time Limits]: https://www.sqlite.org/c3ref/limit.html
[SQL injection]: https://en.wikipedia.org/wiki/SQL_injection
[Type conversion between JavaScript and SQLite]: #type-conversion-between-javascript-and-sqlite
[URI filenames]: https://www.sqlite.org/uri.html
[WAL mode]: https://www.sqlite.org/wal.html
[Writing numbers and BigInts]: #writing-numbers-and-bigints
[`'sqlite.db.query'`]: diagnostics_channel.md#event-sqlitedbquery
[`ATTACH DATABASE`]: https://www.sqlite.org/lang_attach.html
[`ERR_INVALID_STATE`]: errors.md#err_invalid_state
[`ERR_NO_SQLITE`]: errors.md#err_no_sqlite
[`PRAGMA foreign_keys`]: https://www.sqlite.org/pragma.html#pragma_foreign_keys
[`PRAGMA journal_mode`]: https://www.sqlite.org/pragma.html#pragma_journal_mode
[`SQLITE_DBCONFIG_DEFENSIVE`]: https://www.sqlite.org/c3ref/c_dbconfig_defensive.html#sqlitedbconfigdefensive
[`SQLITE_DETERMINISTIC`]: https://www.sqlite.org/c3ref/c_deterministic.html
[`SQLITE_DIRECTONLY`]: https://www.sqlite.org/c3ref/c_deterministic.html
[`SQLITE_MAX_FUNCTION_ARG`]: https://www.sqlite.org/limits.html#max_function_arg
[`SQLITE_PREPARE_PERSISTENT`]: https://sqlite.org/c3ref/c_prepare_dont_log.html#sqlitepreparepersistent
[`SQLTagStore`]: #class-sqltagstore
[`database.applyChangeset()`]: #databaseapplychangesetchangeset-options
[`database.createTagStore()`]: #databasecreatetagstoremaxsize
[`database.serialize()`]: #databaseserializedbname
[`database.setAuthorizer()`]: #databasesetauthorizercallback
[`diagnostics_channel`]: diagnostics_channel.md
[`session.close()`]: #sessionclose
[`sqlite3_backup_finish()`]: https://www.sqlite.org/c3ref/backup_finish.html#sqlite3backupfinish
[`sqlite3_backup_init()`]: https://www.sqlite.org/c3ref/backup_finish.html#sqlite3backupinit
[`sqlite3_backup_step()`]: https://www.sqlite.org/c3ref/backup_finish.html#sqlite3backupstep
[`sqlite3_changes64()`]: https://www.sqlite.org/c3ref/changes.html
[`sqlite3_close_v2()`]: https://www.sqlite.org/c3ref/close.html
[`sqlite3_column_count()`]: https://www.sqlite.org/c3ref/column_count.html
[`sqlite3_column_database_name()`]: https://www.sqlite.org/c3ref/column_database_name.html
[`sqlite3_column_decltype()`]: https://www.sqlite.org/c3ref/column_decltype.html
[`sqlite3_column_name()`]: https://www.sqlite.org/c3ref/column_name.html
[`sqlite3_column_origin_name()`]: https://www.sqlite.org/c3ref/column_database_name.html
[`sqlite3_column_table_name()`]: https://www.sqlite.org/c3ref/column_database_name.html
[`sqlite3_create_function_v2()`]: https://www.sqlite.org/c3ref/create_function.html
[`sqlite3_create_module_v2()`]: https://www.sqlite.org/c3ref/create_module.html
[`sqlite3_create_window_function()`]: https://www.sqlite.org/c3ref/create_function.html
[`sqlite3_db_filename()`]: https://sqlite.org/c3ref/db_filename.html
[`sqlite3_deserialize()`]: https://sqlite.org/c3ref/deserialize.html
[`sqlite3_exec()`]: https://www.sqlite.org/c3ref/exec.html
[`sqlite3_expanded_sql()`]: https://www.sqlite.org/c3ref/expanded_sql.html
[`sqlite3_finalize()`]: https://www.sqlite.org/c3ref/finalize.html
[`sqlite3_get_autocommit()`]: https://sqlite.org/c3ref/get_autocommit.html
[`sqlite3_last_insert_rowid()`]: https://www.sqlite.org/c3ref/last_insert_rowid.html
[`sqlite3_load_extension()`]: https://www.sqlite.org/c3ref/load_extension.html
[`sqlite3_prepare_v3()`]: https://www.sqlite.org/c3ref/prepare.html
[`sqlite3_serialize()`]: https://sqlite.org/c3ref/serialize.html
[`sqlite3_set_authorizer()`]: https://sqlite.org/c3ref/set_authorizer.html
[`sqlite3_sql()`]: https://www.sqlite.org/c3ref/expanded_sql.html
[`sqlite3_stmt_status()`]: https://www.sqlite.org/c3ref/stmt_status.html
[`sqlite3changeset_apply()`]: https://www.sqlite.org/session/sqlite3changeset_apply.html
[`sqlite3session_attach()`]: https://www.sqlite.org/session/sqlite3session_attach.html
[`sqlite3session_changeset()`]: https://www.sqlite.org/session/sqlite3session_changeset.html
[`sqlite3session_create()`]: https://www.sqlite.org/session/sqlite3session_create.html
[`sqlite3session_delete()`]: https://www.sqlite.org/session/sqlite3session_delete.html
[`sqlite3session_patchset()`]: https://www.sqlite.org/session/sqlite3session_patchset.html
[`statement.close()`]: #statementclose
[`statement.setAllowBareNamedParameters()`]: #statementsetallowbarenamedparametersenabled
[`statement.setAllowUnknownNamedParameters()`]: #statementsetallowunknownnamedparametersenabled
[`statement.stat()`]: #statementstatcounter
[busy timeout]: https://sqlite.org/c3ref/busy_timeout.html
[common table expressions]: https://www.sqlite.org/lang_with.html
[connection]: https://www.sqlite.org/c3ref/sqlite3.html
[data types]: https://www.sqlite.org/datatype3.html
[double-quoted string literals]: https://www.sqlite.org/quirks.html#dblquote
[in memory]: https://www.sqlite.org/inmemorydb.html
[parameters are bound]: https://www.sqlite.org/c3ref/bind_blob.html
[prepared statement]: https://www.sqlite.org/c3ref/stmt.html
[safe integer]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/isSafeInteger
[type affinity]: https://www.sqlite.org/datatype3.html#type_affinity
[安全整数]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Number/isSafeInteger
