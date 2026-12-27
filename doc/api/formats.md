# 数据格式

<!--introduced_in=REPLACEME-->

`node:formats/*` 模块将数据交换格式解析为 JavaScript 值。每种格式都有自己的模块、文档章节和稳定性指标。

只能通过 `node:` 方案访问这些模块。

| 模块 | 格式 |
| -------------------- | -------------------------- |
| `node:formats/jsonc` | 支持注释的 JSON（JSONC） |
| `node:formats/yaml` | [YAML 1.2][] |

这些模块用于读取应用信任的数据，例如自身的配置文件。读取来自其他来源的数据时，应用需自行限制输入大小并验证内容。

## JSONC

<!-- YAML
added: REPLACEME
-->

> 稳定性：1.0 - 处于开发初期

<!-- source_link=lib/formats/jsonc.js -->

`node:formats/jsonc` 模块可解析允许注释和尾随逗号的 JSON，常用于配置文件。用 [`--experimental-jsonc`][] 启用：

```mjs
import jsonc from 'node:formats/jsonc';
```

```cjs
const jsonc = require('node:formats/jsonc');
```

加载此模块会发出 `ExperimentalWarning`。

### `jsonc.parse(text[, reviver])`

<!-- YAML
added: REPLACEME
-->

* `text` {string} 要解析的文本。
* `reviver` {Function} 与 [`JSON.parse()`][] 相同。
* 返回：{any}

从 `text` 中移除 `//` 行注释、`/* */` 块注释和尾随逗号，再按 [`JSON.parse()`][] 的方式解析。字符串中的注释标记仍是字符串内容。尾随逗号指值后、闭合括号 `]` 或 `}` 前的逗号，中间可有空白或注释。

被移除的字符会用空格替换，块注释中的换行会保留。因此 `SyntaxError` 报告的位置及传给 `reviver` 的源文本都会与原始 `text` 对应。其他行为与 [`JSON.parse()`][] 相同，包括 `text` 如何转为字符串以及抛出的错误。未闭合的块注释会抛出 `SyntaxError`。

```mjs
import jsonc from 'node:formats/jsonc';

const config = jsonc.parse(`
// Server settings.
{
  "port": 8080,
  /* "host": "0.0.0.0", */
  "tls": true,
}
`);
console.log(config);
// { port: 8080, tls: true }
```

## YAML

<!-- YAML
added: REPLACEME
-->

> 稳定性：1.0 - 处于开发初期

<!-- source_link=lib/formats/yaml.js -->

`node:formats/yaml` 模块将 [YAML 1.2][] 解析为 JavaScript 值。用 [`--experimental-yaml`][] 启用：

```mjs
import yaml from 'node:formats/yaml';
```

```cjs
const yaml = require('node:formats/yaml');
```

加载此模块会发出 `ExperimentalWarning`。

### `yaml.parse(input[, options])`

<!-- YAML
added: REPLACEME
-->

* `input` {string|ArrayBuffer|SharedArrayBuffer|TypedArray|DataView} YAML 文本。二进制输入必须采用 UTF-8。
* `options` {对象}
  * `throwIfInvalid` {boolean} 无效的 YAML 是否抛出错误。为 `false` 时，`parse()` 会返回 `undefined`。**默认值：** `true`。
* 返回：{any} 文档的值。`input` 不包含文档时返回 `null`。

`parse()` 使用 YAML 1.2 的[核心模式][core schema]。普通标量可解析为空值、布尔值、数值或字符串。例如，`yes` 和 `no` 是字符串。使用引号或块形式的标量默认是字符串，除非像 `!!int "42"` 一样通过标签指定其他类型。与 [`JSON.parse()`][] 类似，映射解析成普通对象，序列解析成数组。

无论是否包含 `%YAML` 指令，文档都按 YAML 1.2 规则读取。根据规范，解析器接受 `%YAML 1.1` 指令，但仍按 YAML 1.2 解释。此模块没有 YAML 1.1 兼容模式，`no` 是字符串，`0777` 是十进制数 777。主版本不是 1 的 `%YAML` 指令会抛出错误。

```mjs
import yaml from 'node:formats/yaml';

const config = yaml.parse(`
name: app
ports:
  - 8080
  - 8443
tls: true
`);
console.log(config);
// { name: 'app', ports: [ 8080, 8443 ], tls: true }

console.log(yaml.parse('--- [1, 2]'));
// [ 1, 2 ]
```

指向集合的别名会引用同一个对象。集合可以含指向自身的别名，因此结果可能包含循环引用。

解析器会应用核心标签 `!!str`、`!!int`、`!!float`、`!!bool`、`!!null`、`!!map` 和 `!!seq`。标签须与值匹配，例如 `!!int abc` 会抛出错误。其他标签不改变集合，并将标量转为字符串。例如，`!custom 123` 变成 `'123'`。

映射中的键会成为属性名。标量键使用字符串形式，例如 `null`、`true` 和 `1` 分别变为 `'null'`、`'true'` 和 `'1'`。集合键使用其 JSON 文本，其中 JSON 无法表示的数值使用 `NaN`、`Infinity` 和 `-Infinity`。集合键最多 1,024 个字符，键重复时会抛出错误。

`parse()` 最多读取一份文档。`input` 中有多份文档时无效，例如 `'a\n---\nb'`。

无效 YAML 会抛出 [`ERR_INVALID_YAML`][] `SyntaxError`，并报告按字符计数的行号和列号。解析器拒绝超过 1,000 层的嵌套、字符串输入中的孤立代理项、非有效 UTF-8 的二进制输入，以及制表符和换行以外的 C0 控制字符。DEL、NEL 以外的 C1 控制字符、U+FFFE 和 U+FFFF 仅能出现在带引号的标量中。

设置 `throwIfInvalid: false` 时，解析器返回 `undefined`，无需构建错误对象。有效文档的值不可能为 `undefined`，因此可明确区分两种情况。

```mjs
import yaml from 'node:formats/yaml';

console.log(yaml.parse('a: [1, 2', { throwIfInvalid: false }));
// undefined
```

[YAML 1.2]: https://yaml.org/spec/1.2.2/
[`--experimental-jsonc`]: cli.md#--experimental-jsonc
[`--experimental-yaml`]: cli.md#--experimental-yaml
[`ERR_INVALID_YAML`]: errors.md#err_invalid_yaml
[`JSON.parse()`]: https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/JSON/parse
[core schema]: https://yaml.org/spec/1.2.2/#103-core-schema
