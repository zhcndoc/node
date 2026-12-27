# 测试运行器

<!--introduced_in=v18.0.0-->

<!-- YAML
added:
  - v18.0.0
  - v16.17.0
changes:
  - version: v20.0.0
    pr-url: https://github.com/nodejs/node/pull/46983
    description: 测试运行器现在是稳定的。
-->

> 稳定性：2 - 稳定

<!-- source_link=lib/test.js -->

`node:test` 模块有助于创建 JavaScript 测试。
要访问它：

```mjs
import test from 'node:test';
```

```cjs
const test = require('node:test');
```

此模块仅在 `node:` 方案下可用。

通过 `test` 模块创建的测试由单个函数组成，该函数通过以下三种方式之一进行处理：

1. 一个同步函数，如果抛出异常则视为失败，否则视为通过。
2. 一个返回 `Promise` 的函数，如果 `Promise` 被拒绝则视为失败，如果 `Promise` 被履行则视为通过。
3. 一个接收回调函数的函数。如果回调接收任何真值作为其第一个参数，则测试视为失败。如果将假值作为第一个参数传递给回调，则测试视为通过。如果测试函数接收回调函数并且还返回 `Promise`，则测试将失败。

以下示例说明了如何使用 `test` 模块编写测试。

```js
test('同步通过测试', (t) => {
  // 此测试通过，因为它没有抛出异常。
  assert.strictEqual(1, 1);
});

test('同步失败测试', (t) => {
  // 此测试失败，因为它抛出了异常。
  assert.strictEqual(1, 2);
});

test('异步通过测试', async (t) => {
  // 此测试通过，因为 async 函数返回的 Promise 已结算且未被拒绝。
  assert.strictEqual(1, 1);
});

test('异步失败测试', async (t) => {
  // 此测试失败，因为 async 函数返回的 Promise 被拒绝。
  assert.strictEqual(1, 2);
});

test('使用 Promise 的失败测试', (t) => {
  // Promise 也可以直接使用。
  return new Promise((resolve, reject) => {
    setImmediate(() => {
      reject(new Error('这将导致测试失败'));
    });
  });
});

test('回调通过测试', (t, done) => {
  // done() 是回调函数。当 setImmediate() 运行时，它调用
  // done() 不带参数。
  setImmediate(done);
});

test('回调失败测试', (t, done) => {
  // 当 setImmediate() 运行时，done() 被传入一个 Error 对象且
  // 测试失败。
  setImmediate(() => {
    done(new Error('回调失败'));
  });
});
```

如果任何测试失败，进程退出代码将设置为 `1`。

## 子测试

测试上下文的 `test()` 方法允许创建子测试。
它允许你以层次结构方式组织测试，
你可以在较大的测试内创建嵌套测试。
此方法的行为与顶级 `test()` 函数完全相同。
以下示例演示了创建一个
带有两个子测试的顶级测试。

```js
test('顶级测试', async (t) => {
  await t.test('子测试 1', (t) => {
    assert.strictEqual(1, 1);
  });

  await t.test('子测试 2', (t) => {
    assert.strictEqual(2, 2);
  });
});
```

> **注意：** `beforeEach` 和 `afterEach` 钩子在
> 每个子测试执行之间触发。

在此示例中，使用 `await` 来确保两个子测试都已完成。
这是必要的，因为测试不会等待其子测试
完成，这与在套件内创建的测试不同。
当父测试完成时任何仍未完成的子测试
将被取消并视为失败。任何子测试失败都会导致父
测试失败。

<a id="rerunning-failed-tests"></a>

## 重新运行失败的测试

测试运行器支持将运行状态持久化到文件，方便重跑失败的测试，无需重跑整个测试套件。
使用 [`--test-rerun-failures`][] 命令行选项可指定保存运行状态的文件路径。如果状态文件不存在，测试运行器会创建它。
状态文件是一个 JSON 文件，其中包含运行尝试的数组。
每次运行尝试都用一个对象表示，将成功的测试映射到其通过的尝试。
此映射中用于标识测试的键由测试文件路径及测试定义所在的行号和列号组成。
采用进程隔离运行测试时，如果测试定义在正在运行的测试文件之外，例如定义在多个测试文件共用的辅助模块中，该键会加上正在运行的测试文件路径作为前缀。
如果在同一位置定义的测试运行了多次，例如在函数或循环中运行，该键会附加一个计数值来区分各次运行。
请注意，更改测试执行的顺序或测试的位置可能导致测试运行器将测试视为已在之前的尝试中通过，因此应在测试运行顺序确定时使用 `--test-rerun-failures`。

状态文件示例：

```json
[
  {
    "test.js:10:5": { "passed_on_attempt": 0, "name": "test 1" }
  },
  {
    "test.js:10:5": { "passed_on_attempt": 0, "name": "test 1" },
    "test.js:20:5": { "passed_on_attempt": 1, "name": "test 2" }
  }
]
```

在此示例中，有两次运行尝试，`test.js` 中定义了两个测试，
第一个测试在第一次尝试时成功，第二个测试在第二次尝试时成功。

使用 `--test-rerun-failures` 选项时，测试运行器只运行尚未通过的测试。失败的 `todo` 测试视为尚未通过，也会重跑，尽管其失败不会导致整个测试运行失败。

```bash
node --test-rerun-failures /path/to/state/file
```

[重复运行的测试][repeating tests]会作为一组重新运行。如果该组任一轮曾失败，下次调用时将按当次配置的次数重新执行整组及其全部子测试。全部通过的组会像只执行一次的测试一样计为一项，即使后来更改了重复次数。若要对已通过的组应用新的次数，请开始一次全新运行。

<a id="repeating-tests"></a>

## 重复运行测试

<!-- YAML
added: v27.0.0-alpha.0.5.0
-->

> 稳定性：1.0 - 早期开发

无需复制代码，即可执行同一测试多次。这有助于发现间歇性故障，对服务器之类的共用资源执行重复操作，以及发现状态积累所致的故障。结果只反映这些测试条件下的表现。

重试会重新执行失败测试，直到通过，可能掩盖间歇性故障。重复运行则无论前几次结果如何都会执行每一轮，任一轮失败都会导致本次运行失败。若只需重跑上次失败的测试，参见[重跑失败的测试][rerunning failed tests]。

重复次数指总执行轮数，包含首次执行。可通过 `test()`、`it()`、`suite()`、`describe()`、它们的简写形式，以及 [`context.test()`][] 的 `repeat` 选项设置。可通过 [`--experimental-test-repeat`][] 或 [`run()`][] 的 `repeat` 选项为每项测试设置默认次数。次数必须是 `1` 到 `4294967295` 之间的整数。

```bash
node --test --test-name-pattern='serves requests' --experimental-test-repeat=1000 server.test.js
```

测试的次数按以下顺序确定：测试自己的 `repeat`、最近的外层套件的 `repeat`、命令行或 `run()` 提供的根值，最后是 `1`。套件本身不重复，套件的 `repeat` 只为其测试提供默认值。继承的值相互覆盖，不会相乘。设置 `repeat: 1` 可取消继承的次数。测试执行体会终止继承范围。执行测试期间创建的子测试默认使用 `1`，除非自行设置 `repeat`，或者声明在设置了该选项的套件中。

每一次执行都是同一父项下的普通同级测试：

* 父项的并发限制对各轮执行及普通同级测试均适用。测试自身的 `concurrency` 选项只影响它的子测试。
* 父项的 `before()` 和 `after()` 钩子各执行一次，`beforeEach()` 和 `afterEach()` 钩子则在每次执行时运行。
* 每一轮执行都获得新的 [`TestContext`][]、中止信号、断言计划、模拟跟踪器和子测试集合。模块状态及外部资源仍在各轮执行间共享。
* 某一轮执行失败不会停止其余执行。任何意外失败都会导致本次运行失败，后续通过无法抵消此前的失败。
* 静态标为跳过的测试每轮各产生一个跳过结果。
* 每轮执行在父项的[断言计划][assertion plan]中计为一个子测试。
* 测试文件仅加载一次，只有实际注册的测试会重复执行。

```mjs
import { after, before, describe, it } from 'node:test';
import { createServer } from 'node:http';

describe('server', { repeat: 1000, concurrency: 10 }, () => {
  let server;
  before(() => {
    server = createServer((req, res) => res.end('ok')).listen(0);
  });
  after(() => server.close());

  it('serves requests', async () => {
    const res = await fetch(`http://localhost:${server.address().port}`);
    if (await res.text() !== 'ok') {
      throw new Error('unexpected response');
    }
  });
});
```

```cjs
const { after, before, describe, it } = require('node:test');
const { createServer } = require('node:http');

describe('server', { repeat: 1000, concurrency: 10 }, () => {
  let server;
  before(() => {
    server = createServer((req, res) => res.end('ok')).listen(0);
  });
  after(() => server.close());

  it('serves requests', async () => {
    const res = await fetch(`http://localhost:${server.address().port}`);
    if (await res.text() !== 'ok') {
      throw new Error('unexpected response');
    }
  });
});
```

重复次数大于 `1` 时，内置报告器会在每轮测试名称后添加从 1 开始的 `[index/count]` 后缀，例如 `serves requests [3/1000]`。测试事件包含 `repetition` 对象，自定义报告器可用它对同组执行归类。测试摘要将每轮执行计为一项测试。

测试的所有执行都与同一套快照比较。每轮会从头计算快照断言次数，以前未开启重复功能时录制的快照仍有效。同名不同测试共用的快照，仍按断言的运行顺序分配。

更新快照时，每项测试只执行一次。使用 [`--test-update-snapshots`][] 时，测试和套件的 `repeat` 选项会通过验证，但不会用于重复运行。如果次数从 `1` 以上降为 `1`，测试运行器会输出诊断消息。在更新模式下，[`--experimental-test-repeat`][] 和 [`run()`][] 的 `repeat` 选项都不能大于 `1`。退出更新模式后再次运行，以检测多轮执行结果：

```bash
node --test --test-update-snapshots
node --test --experimental-test-repeat=10
```

## `describe()` 和 `it()` 别名

套件和测试也可以使用 `describe()` 和 `it()`
函数编写。[`describe()`][] 是 [`suite()`][] 的别名，[`it()`][] 是
[`test()`][] 的别名。

```js
describe('某事物', () => {
  it('应该工作', () => {
    assert.strictEqual(1, 1);
  });

  it('应该没问题', () => {
    assert.strictEqual(2, 2);
  });

  describe('嵌套事物', () => {
    it('应该工作', () => {
      assert.strictEqual(3, 3);
    });
  });
});
```

`describe()` 和 `it()` 从 `node:test` 模块导入。

```mjs
import { describe, it } from 'node:test';
```

```cjs
const { describe, it } = require('node:test');
```

## 跳过测试

可以通过向测试传递 `skip` 选项，或通过
调用测试上下文的 `skip()` 方法来跳过单个测试，如下
所示示例。

```js
// 使用了 skip 选项，但未提供消息。
test('skip option', { skip: true }, (t) => {
  // 此代码永远不会执行。
});

// 使用了 skip 选项，并提供了消息。
test('skip option with message', { skip: 'this is skipped' }, (t) => {
  // 此代码永远不会执行。
});

test('skip() method', (t) => {
  // 如果测试包含额外逻辑，也请确保在此处返回。
  t.skip();
});

test('skip() method with message', (t) => {
  // 如果测试包含额外逻辑，也请确保在此处返回。
  t.skip('this is skipped');
});
```

## TODO 测试

可以通过向测试传递 `todo`
选项，或通过调用测试上下文的 `todo()` 方法，将单个测试标记为不稳定或未完成，如下
所示示例。这些测试代表待实现的实现或需要修复的
错误。TODO 测试会被执行，但不被视为测试
失败，因此不会影响进程退出代码。如果测试被标记
为 TODO 和跳过，则 TODO 选项将被忽略。

```js
// 使用了 todo 选项，但未提供消息。
test('todo option', { todo: true }, (t) => {
  // 此代码会被执行，但不被视为失败。
  throw new Error('this does not fail the test');
});

// 使用了 todo 选项，并提供了消息。
test('todo option with message', { todo: 'this is a todo test' }, (t) => {
  // 此代码会被执行。
});

test('todo() method', (t) => {
  t.todo();
});

test('todo() method with message', (t) => {
  t.todo('this is a todo test and is not treated as a failure');
  throw new Error('this does not fail the test');
});
```

## 预期测试失败

<!-- YAML
added:
 - v25.5.0
 - v24.14.0
-->

这会翻转特定测试或套件的通过/失败报告：标记的测试
用例必须抛出异常才能通过，而标记的未抛出异常的测试用例
则失败。

在以下每种情况中，`doTheThing()` 未能返回 `true`，但由于
测试被标记为 `expectFailure`，它们会通过。

```js
it.expectFailure('应该做这件事', () => {
  assert.strictEqual(doTheThing(), true);
});

it('应该做这件事', { expectFailure: true }, () => {
  assert.strictEqual(doTheThing(), true);
});

it('应该做这件事', { expectFailure: '功能尚未实现' }, () => {
  assert.strictEqual(doTheThing(), true);
});
```

如果 `expectFailure` 的值是 {RegExp|Function|Object|Error}
则仅当测试抛出匹配的值时才会通过。
请参阅 [`assert.throws`][] 了解如何处理每种值类型。

以下每个测试都失败了，_尽管_ 被标记为 `expectFailure`
因为失败不匹配特定的 **预期** 失败。

```js
it('由于正则表达式不匹配而失败', {
  expectFailure: /expected message/,
}, () => {
  throw new Error('different message');
});

it('由于对象匹配器不匹配而失败', {
  expectFailure: { code: 'ERR_EXPECTED' },
}, () => {
  const err = new Error('boom');
  err.code = 'ERR_ACTUAL';
  throw err;
});
```

要为 `expectFailure` 提供原因和特定错误，请使用 `{ label, match }`。

```js
it('应以特定错误和原因失败', {
  expectFailure: {
    label: '失败原因',
    match: /error message/,
  },
}, () => {
  assert.strictEqual(doTheThing(), true);
});
```

`skip` 和/或 `todo` 与 `expectFailure` 互斥，`skip` 或 `todo`
在同时应用时将“获胜”（`skip` 胜过两者，`todo` 胜过
`expectFailure`）。

这些测试将被跳过（且不运行）：

```js
it.expectFailure('应该做这件事', { skip: true }, () => {
  assert.strictEqual(doTheThing(), true);
});

it.skip('应该做这件事', { expectFailure: true }, () => {
  assert.strictEqual(doTheThing(), true);
});
```

这些测试将被标记为“todo”（静默错误）：

```js
it.expectFailure('应该做这件事', { todo: true }, () => {
  assert.strictEqual(doTheThing(), true);
});

it.todo('应该做这件事', { expectFailure: true }, () => {
  assert.strictEqual(doTheThing(), true);
});
```

## `only` 测试

为避免 CI 中的独占测试意外排除其他测试，请使用 [`--test-forbid-only`][] 或 [`run()`][] 的 `forbidOnly` 选项。启用后，如果声明测试或套件时设置了 `only: true`，或调用了 `testContext.runOnly(true)`，则运行失败。这也涵盖 `.only()` 简写，并适用于两种隔离模式，包括同时启用 `--test-only` 时。按名称过滤、TODO 标记和预期失败均无法抑制检测到的违规。不会检查从未执行的回调中的声明。

如果 Node.js 使用 [`--test-only`][] 命令行选项启动，或者测试隔离被禁用，则可以通过向应该运行的测试传递 `only` 选项来跳过除选定子集之外的所有测试。当设置了带有 `only` 选项的测试时，所有子测试也会运行。
如果套件设置了 `only` 选项，则运行套件内的所有测试，除非它有设置了 `only` 选项的后代，在这种情况下，只运行那些测试。

当在 `test()`/`it()` 中使用 [子测试][] 时，需要标记所有祖先测试带有 `only` 选项，以便仅运行选定的测试子集。

测试上下文的 `runOnly()` 方法可用于在子测试级别实现相同的行为。未执行的测试将从测试运行器输出中省略。

```js
// 假设 Node.js 是使用 --test-only 命令行选项运行的。
// 套件的 'only' 选项已设置，因此运行这些测试。
test('此测试会运行', { only: true }, async (t) => {
  // 在此测试内，默认运行所有子测试。
  await t.test('运行子测试');

  // 可以更新测试上下文以运行带有 'only' 选项的子测试。
  t.runOnly(true);
  await t.test('此子测试现在被跳过');
  await t.test('此子测试会运行', { only: true });

  // 将上下文切换回以执行所有测试。
  t.runOnly(false);
  await t.test('此子测试现在会运行');

  // 显式不运行这些测试。
  await t.test('跳过的子测试 3', { only: false });
  await t.test('跳过的子测试 4', { skip: true });
});

// 未设置 'only' 选项，因此跳过此测试。
test('此测试不会运行', () => {
  // 此代码未运行。
  throw new Error('fail');
});

describe('一个套件', () => {
  // 已设置 'only' 选项，因此运行此测试。
  it('此测试会运行', { only: true }, () => {
    // 此代码已运行。
  });

  it('此测试不会运行', () => {
    // 此代码未运行。
    throw new Error('fail');
  });
});

describe.only('一个套件', () => {
  // 已设置 'only' 选项，因此运行此测试。
  it('此测试会运行', () => {
    // 此代码已运行。
  });

  it('此测试会运行', () => {
    // 此代码已运行。
  });
});
```

## 按名称过滤测试

[`--test-name-pattern`][] 命令行选项可用于仅运行名称与所提供模式匹配的测试，而 [`--test-skip-pattern`][] 选项可用于跳过名称与所提供模式匹配的测试。测试名称模式会被解释为 JavaScript 正则表达式。`--test-name-pattern` 和 `--test-skip-pattern` 选项可以指定多次，以运行嵌套测试。对于执行的每个测试，任何相应的测试钩子（如 `beforeEach()`）也会运行。未执行的测试将从测试运行器输出中省略。

给定以下测试文件，使用 `--test-name-pattern="test [1-3]"` 选项启动 Node.js 将导致测试运行器执行 `test 1`、`test 2` 和 `test 3`。如果 `test 1` 不匹配测试名称模式，则其子测试将不会执行，即使它们匹配该模式。也可以通过多次传递 `--test-name-pattern` 来执行同一组测试（例如 `--test-name-pattern="test 1"`、`--test-name-pattern="test 2"` 等）。

```js
test('test 1', async (t) => {
  await t.test('test 2');
  await t.test('test 3');
});

test('Test 4', async (t) => {
  await t.test('Test 5');
  await t.test('test 6');
});
```

测试名称模式也可以使用正则表达式字面量指定。这允许使用正则表达式标志。在前面的示例中，使用 `--test-name-pattern="/test [4-5]/i"`（或 `--test-skip-pattern="/test [4-5]/i"`）启动 Node.js 将匹配 `Test 4` 和 `Test 5`，因为该模式不区分大小写。

要使用模式匹配单个测试，你可以使用其所有祖先测试名称作为前缀（用空格分隔），以确保它是唯一的。
例如，给定以下测试文件：

```js
describe('test 1', (t) => {
  it('some test');
});

describe('test 2', (t) => {
  it('some test');
});
```

使用 `--test-name-pattern="test 1 some test"` 启动 Node.js 将仅匹配 `test 1` 中的 `some test`。

测试名称模式不会更改测试运行器执行的文件集。

如果同时提供了 `--test-name-pattern` 和 `--test-skip-pattern`，测试必须满足 **两者** 要求才能执行。

## 测试标签

<!-- YAML
added:
 - v26.2.0
 - v24.19.0
-->

> 稳定性：1.0 - 早期开发

标签为测试和套件提供字符串标记。[`--experimental-test-tag-filter`][] CLI 标志（或 [`run()`][] 的 `testTagFilters` 选项）使用针对这些标签的过滤表达式选择测试。

有了标签，无需将子系统、速度或环境等元数据写进测试名称。

### 编写带标签的测试

向 `test()`、`it()`、`suite()` 或 `describe()` 传入 `tags` 数组。子测试会继承套件的标签。例如，如果套件有 `tags: ['db']`，其中某个测试有 `tags: ['integration']`，则该测试同时具有 `db` 和 `integration` 标签。

```mjs
import { describe, it } from 'node:test';

describe('database', { tags: ['db'] }, () => {
  it('reads a row');                                            // 标签：['db']
  it('writes a row', { tags: ['integration'] });                // 标签：['db', 'integration']
  it('reconnects after disconnect', { tags: ['flaky'] });       // 标签：['db', 'flaky']
});
```

```cjs
const { describe, it } = require('node:test');

describe('database', { tags: ['db'] }, () => {
  it('reads a row');                                            // 标签：['db']
  it('writes a row', { tags: ['integration'] });                // 标签：['db', 'integration']
  it('reconnects after disconnect', { tags: ['flaky'] });       // 标签：['db', 'flaky']
});
```

标签值必须是非空字符串。不得包含空白字符或运算符字符（`&`、`|`、`!`、`(`、`)`、`*`），也不得使用保留字 `'and'`、`'or'` 或 `'not'`（不区分大小写）。匹配标签时不区分大小写，并将标签规范化为小写。同一数组中的重复标签会被移除，保留原始顺序。

钩子（`before`、`after`、`beforeEach`、`afterEach`）不接受 `tags` 选项。它们随所属套件的标签运行。

### 过滤语法

过滤表达式支持：

* 标识符：非空白且非运算符的字符，与标签名匹配（不区分大小写）。
* 标识符内的 `*` 通配符匹配任意字符序列。单独的 `*` 匹配任何带标签的测试。
* 两种等价形式的布尔运算符：
  * `and` / `&&`
  * `or` / `||`
  * `not` / `!`
* 用于分组的括号。

单词运算符（`and`、`or`、`not`）必须以空白分隔。符号运算符（`&&`、`||`、`!`）不要求空白。

#### 运算符优先级

表达式按标准优先级计算：`not > and > or`。二元运算符按从左到右结合。

| 表达式         | 等价分组          |
| -------------- | ----------------- |
| `a or b and c` | `a or (b and c)`  |
| `not a and b`  | `(not a) and b`   |

使用括号改变优先级：

| 表达式                         | 选择                                       |
| ------------------------------ | ---------------------------------------- |
| `(unit or smoke) and not slow` | 标记为 unit 或 smoke 且未标记为 slow 的测试 |
| `db && !flaky` | 标记为 db 且未标记为 flaky 的测试 |
| `*` | 至少有一个标签的所有测试 |

#### 未加标签的测试

未加标签的测试视为具有空标签集。因此：

| 过滤表达式             | 未加标签的测试 | 原因                                           |
| ------------------------ | ------------- | ----------------------------------- |
| `db` | 排除 | 无标签的测试没有匹配的标签 |
| `*` | 排除 | 通配符要求至少有一个标签 |
| `db or unit` | 排除 | 两个标签均不匹配 |
| `not flaky` | 包含 | 测试未标记为 flaky |
| `not flaky and not slow` | 包含 | 测试既未标记为 flaky，也未标记为 slow |
| `db or not flaky` | 包含 | 否定条件匹配 |

例如，`--experimental-test-tag-filter='not flaky'` 会运行所有未标记为 `flaky` 的测试，包括所有未加标签的测试。

#### 组合多个过滤器

多次指定 [`--experimental-test-tag-filter`][]，或给 [`run()`][] 的 `testTagFilters` 传入数组时，表达式会按 `AND` 组合。测试必须满足全部表达式才会运行。标签过滤器也会与 [`--test-name-pattern`][]、[`--test-skip-pattern`][] 和 `.only` 结合使用。

#### 在测试内部读取标签

[`TestContext`][] 对象通过 [`context.tags`][] 将测试的标签公开为冻结的数组。

#### 错误

注册时，无效的标签值会抛出 `ERR_INVALID_ARG_VALUE`。`tags` 值不是数组时抛出 `ERR_INVALID_ARG_TYPE`。CLI 上指定无效的过滤表达式会使测试运行器在运行测试之前出错退出。

## 多余的异步活动

一旦测试函数完成执行，结果会尽快报告，同时保持测试的顺序。然而，测试函数可能会产生比测试本身存活时间更长的异步活动。测试运行器处理此类活动，但不会为了适应它而延迟测试结果的报告。

在以下示例中，一个测试完成时仍有两个 `setImmediate()` 操作未完成。第一个 `setImmediate()` 尝试创建一个新的子测试。因为父测试已经完成并输出了结果，新的子测试会立即标记为失败，并在稍后报告给 {TestsStream}。

第二个 `setImmediate()` 创建一个 `uncaughtException` 事件。源自已完成测试的 `uncaughtException` 和 `unhandledRejection` 事件会被 `test` 模块标记为失败，并由 {TestsStream} 在顶层报告为诊断警告。

```js
test('一个创建异步活动的测试', (t) => {
  setImmediate(() => {
    t.test('太晚创建的子测试', (t) => {
      throw new Error('error1');
    });
  });

  setImmediate(() => {
    throw new Error('error2');
  });

  // 测试在此行之后结束。
});
```

## 监视模式

<!-- YAML
added:
  - v19.2.0
  - v18.13.0
changes:
  - version:
     - v27.0.0-alpha.0.0.0
     - v26.14.0
    pr-url: https://github.com/nodejs/node/pull/66708
    description: Watch mode is now stable.
-->

> 稳定性：2 - 稳定

Node.js 测试运行器支持通过传递 `--watch` 标志以监视模式运行：

```bash
node --test --watch
```

在监视模式下，测试运行器将监视测试文件及其依赖项的更改。检测到更改时，测试运行器将重新运行受更改影响的测试。
测试运行器将持续运行，直到进程终止。

## 全局设置和清理

<!-- YAML
added: v24.0.0
-->

> 稳定性：1.0 - 早期开发

测试运行器支持指定一个模块，该模块将在所有测试执行之前进行评估，并可用于设置测试的全局状态或夹具。这对于准备多个测试所需的资源或设置共享状态很有用。

该模块可以导出以下任何内容：

* 一个 `globalSetup` 函数，在所有测试开始前运行一次
* 一个 `globalTeardown` 函数，在所有测试完成后运行一次

该模块在使用命令行运行测试时使用 `--test-global-setup` 标志指定。

```cjs
// setup-module.js
async function globalSetup() {
  // 设置共享资源、状态或环境
  console.log('全局设置已执行');
  // 运行服务器、创建文件、准备数据库等。
}

async function globalTeardown() {
  // 清理资源、状态或环境
  console.log('全局清理已执行');
  // 关闭服务器、移除文件、断开数据库连接等。
}

module.exports = { globalSetup, globalTeardown };
```

```mjs
// setup-module.mjs
export async function globalSetup() {
  // 设置共享资源、状态或环境
  console.log('全局设置已执行');
  // 运行服务器、创建文件、准备数据库等。
}

export async function globalTeardown() {
  // 清理资源、状态或环境
  console.log('全局清理已执行');
  // 关闭服务器、移除文件、断开数据库连接等。
}
```

如果全局设置函数抛出错误，将不会运行任何测试，进程将以非零退出码退出。
在这种情况下，全局清理函数不会被调用。

## 从命令行运行测试

可以通过传递 [`--test`][] 标志从命令行调用 Node.js 测试运行器：

```bash
node --test
```

默认情况下，Node.js 将运行匹配以下模式的所有文件：

* `**/*.test.{cjs,mjs,js}`
* `**/*-test.{cjs,mjs,js}`
* `**/*_test.{cjs,mjs,js}`
* `**/test-*.{cjs,mjs,js}`
* `**/test.{cjs,mjs,js}`
* `**/test/**/*.{cjs,mjs,js}`

除非提供了 [`--no-strip-types`][]，否则还会匹配以下附加模式：

* `**/*.test.{cts,mts,ts}`
* `**/*-test.{cts,mts,ts}`
* `**/*_test.{cts,mts,ts}`
* `**/test-*.{cts,mts,ts}`
* `**/test.{cts,mts,ts}`
* `**/test/**/*.{cts,mts,ts}`

或者，也可以将一个或多个 glob 模式作为 Node.js 命令的最后参数传入，如下所示。
Glob 模式遵循 [`glob(7)`][] 的行为。
在命令行中，应将 glob 模式括在双引号中，以防止 shell 展开，从而减少跨系统的可移植性问题。

```bash
node --test "**/*.test.js" "**/*.spec.js"
```

### 随机化测试执行顺序

<!-- YAML
added:
 - v26.1.0
 - v24.16.0
-->

> 稳定性：1.0 - 早期开发

测试运行器可以随机化执行顺序，以帮助检测依赖顺序的测试。启用后，运行器会随机化发现的文件以及每个文件中排队的测试。使用 `--test-randomize` 可启用此模式。

```bash
node --test --test-randomize
```

启用随机化后，测试运行器会将本次运行所使用的种子打印为诊断消息：

```text
Randomized test order seed: 12345
```

使用 `--test-random-seed=<number>` 可以确定性地重放相同的随机顺序。提供 `--test-random-seed` 也会启用随机化，因此提供种子时，`--test-randomize` 是可选的：

```bash
node --test --test-random-seed=12345
```

在大多数测试文件中，随机化会自动生效。一个重要的例外是逐个等待子测试的情况。在此模式下，每个子测试只有在前一个子测试完成后才会启动，因此运行器会保留声明顺序，而不会将其随机化。

示例：以下代码按顺序运行，**不会**进行随机化。

```mjs
import test from 'node:test';

test('math', async (t) => {
  for (const name of ['adds', 'subtracts', 'multiplies']) {
    // 依次等待每个子测试会保留声明顺序。
    await t.test(name, async () => {});
  }
});
```

```cjs
const test = require('node:test');

test('math', async (t) => {
  for (const name of ['adds', 'subtracts', 'multiplies']) {
    // 依次等待每个子测试会保留声明顺序。
    await t.test(name, async () => {});
  }
});
```

使用 `describe()`/`it()` 或 `suite()`/`test()` 等套件风格的 API 仍然支持随机化，因为同级测试会一起排队。

示例：以下代码仍然可以进行随机化。

```mjs
import { describe, it } from 'node:test';

describe('math', () => {
  it('adds', () => {});
  it('subtracts', () => {});
  it('multiplies', () => {});
});
```

```cjs
const { describe, it } = require('node:test');

describe('math', () => {
  it('adds', () => {});
  it('subtracts', () => {});
  it('multiplies', () => {});
});
```

`--test-randomize` 和 `--test-random-seed` 不支持与 `--watch` 模式一起使用。

匹配的文件会作为测试文件执行。
有关测试文件执行的更多信息，请参阅[测试运行器执行模型][]部分。

### 测试运行器执行模型

启用进程级测试隔离后，每个匹配的测试文件都会在单独的子进程中执行。任意时刻运行的子进程最大数量由 [`--test-concurrency`][] 标志控制。如果子进程以代码 0 退出，则测试被视为通过。否则，测试被视为失败。测试文件必须能够由 Node.js 执行，但其内部不必使用 `node:test` 模块。

每个测试文件都会按照普通脚本的方式执行。也就是说，如果测试文件本身使用 `node:test` 定义测试，那么所有此类测试都会在单个应用程序线程中执行，而不论 [`test()`][] 的 `concurrency` 选项值为何。

禁用进程级测试隔离后，每个匹配的测试文件都会被导入测试运行器进程。所有测试文件加载完毕后，顶层测试会以 1 的并发度执行。由于所有测试文件都在同一上下文中运行，测试之间可能会以启用隔离时不可能的方式相互影响。例如，如果测试依赖全局状态，那么该状态可能会被源自另一个文件的测试修改。

#### 子进程选项继承

在进程隔离模式下运行测试时（默认模式），生成的子进程会继承父进程的 Node.js 选项，包括[配置文件][]中指定的选项。不过，为了确保测试运行器正常运行，某些标志会被过滤掉：

* `--test` - 为避免递归执行测试而被禁用
* `--experimental-test-coverage` - 由测试运行器管理
* `--experimental-test-repeat`。父进程管理解析后的重复次数，并将其传给子进程
* `--experimental-test-tag-filter` - 筛选表达式由父进程验证并重新发送给子进程
* `--watch` - 监视模式在父进程级别处理
* `--test-reporter` - 报告由父进程管理
* `--test-reporter-destination` - 输出目标由父进程控制
* `--config-file` - 配置文件路径由父进程管理
* `--test-randomize` - 随机化由父进程管理并传递给子进程
* `--test-random-seed` - 随机化种子由父进程管理并传递给子进程

命令行参数、环境变量和配置文件中的所有其他 Node.js 选项都会由子进程继承。

## 收集代码覆盖率

> 稳定性：1 - 实验性

当 Node.js 使用 [`--experimental-test-coverage`][] 命令行标志启动时，会收集代码覆盖率，并在所有测试完成后报告统计数据。如果使用 [`NODE_V8_COVERAGE`][] 环境变量指定代码覆盖率目录，生成的 V8 覆盖率文件将写入该目录。默认情况下，Node.js 核心模块和 `node_modules/` 目录内的文件不包含在覆盖率报告中。但是，可以通过 [`--test-coverage-include`][] 标志显式包含它们。默认情况下，所有匹配的测试文件都从覆盖率报告中排除。可以通过使用 [`--test-coverage-exclude`][] 标志来覆盖排除项。如果启用了覆盖率，覆盖率报告将通过 `'test:coverage'` 事件发送到任何 [测试报告器][]。

可以使用以下注释语法在一系列行上禁用覆盖率：

```js
/* node:coverage disable */
if (anAlwaysFalseCondition) {
  // 此分支中的代码永远不会被执行，但这些行会被忽略以用于
  // 覆盖率目的。'disable' 注释之后的所有行都会被忽略
  // 直到遇到相应的 'enable' 注释。
  console.log('这段代码永远不会被执行');
}
/* node:coverage enable */
```

也可以禁用指定行数的覆盖率。在指定行数之后，覆盖率将自动重新启用。如果未明确提供行数，则忽略单行。

```js
/* node:coverage ignore next */
if (anAlwaysFalseCondition) { console.log('这段代码永远不会被执行'); }

/* node:coverage ignore next 3 */
if (anAlwaysFalseCondition) {
  console.log('这段代码永远不会被执行');
}
```

### 覆盖率报告器

tap 和 spec 报告器将打印覆盖率统计信息的摘要。还有一个 lcov 报告器，它将生成一个 lcov 文件，可用作更详细的覆盖率报告。

```bash
node --test --experimental-test-coverage --test-reporter=lcov --test-reporter-destination=lcov.info
```

* 此报告器不报告任何测试结果。
* 理想情况下，此报告器应与另一个报告器一起使用。

## 模拟

`node:test` 模块支持通过顶层 `mock` 对象在测试期间进行模拟。以下示例创建一个函数的间谍，该函数将两个数字相加。然后使用间谍来断言该函数是否按预期被调用。

```mjs
import assert from 'node:assert';
import { mock, test } from 'node:test';

test('监视函数', () => {
  const sum = mock.fn((a, b) => {
    return a + b;
  });

  assert.strictEqual(sum.mock.callCount(), 0);
  assert.strictEqual(sum(3, 4), 7);
  assert.strictEqual(sum.mock.callCount(), 1);

  const call = sum.mock.calls[0];
  assert.deepStrictEqual(call.arguments, [3, 4]);
  assert.strictEqual(call.result, 7);
  assert.strictEqual(call.error, undefined);

  // 重置全局跟踪的模拟对象。
  mock.reset();
});
```

```cjs
const assert = require('node:assert');
const { mock, test } = require('node:test');

test('监视函数', () => {
  const sum = mock.fn((a, b) => {
    return a + b;
  });

  assert.strictEqual(sum.mock.callCount(), 0);
  assert.strictEqual(sum(3, 4), 7);
  assert.strictEqual(sum.mock.callCount(), 1);

  const call = sum.mock.calls[0];
  assert.deepStrictEqual(call.arguments, [3, 4]);
  assert.strictEqual(call.result, 7);
  assert.strictEqual(call.error, undefined);

  // 重置全局跟踪的模拟对象。
  mock.reset();
});
```

相同的模拟功能也暴露在每个测试的 [`TestContext`][] 对象上。以下示例使用 `TestContext` 上暴露的 API 创建对象方法的间谍。通过测试上下文进行模拟的好处是，一旦测试完成，测试运行器将自动恢复所有模拟的功能。

```js
test('监视对象方法', (t) => {
  const number = {
    value: 5,
    add(a) {
      return this.value + a;
    },
  };

  t.mock.method(number, 'add');
  assert.strictEqual(number.add.mock.callCount(), 0);
  assert.strictEqual(number.add(3), 8);
  assert.strictEqual(number.add.mock.callCount(), 1);

  const call = number.add.mock.calls[0];

  assert.deepStrictEqual(call.arguments, [3]);
  assert.strictEqual(call.result, 8);
  assert.strictEqual(call.target, undefined);
  assert.strictEqual(call.this, number);
});
```

### 计时器

模拟计时器是一种常用于软件测试的技术，用于模拟和控制计时器（如 `setInterval` 和 `setTimeout`）的行为，而无需实际等待指定的时间间隔。

请参阅 [`MockTimers`][] 类以获取方法和功能的完整列表。

这使得开发人员能够为依赖时间的功能编写更可靠和
可预测的测试。

下面的示例展示了如何模拟 `setTimeout`。
使用 `.enable({ apis: ['setTimeout'] });`
它将模拟 [node:timers](./timers.md) 和
[node:timers/promises](./timers.md#timers-promises-api) 模块中的 `setTimeout` 函数，
以及来自 Node.js 全局上下文的函数。

**注意：** 此 API 目前不支持解构函数，例如
`import { setTimeout } from 'node:timers'`。

```mjs
import assert from 'node:assert';
import { mock, test } from 'node:test';

test('模拟 setTimeout，使其同步执行而无需实际等待', () => {
  const fn = mock.fn();

  // 可选地选择要模拟的内容
  mock.timers.enable({ apis: ['setTimeout'] });
  setTimeout(fn, 9999);
  assert.strictEqual(fn.mock.callCount(), 0);

  // 推进时间
  mock.timers.tick(9999);
  assert.strictEqual(fn.mock.callCount(), 1);

  // 重置全局跟踪的模拟对象。
  mock.timers.reset();

  // 如果调用 reset 模拟实例，它也会重置计时器实例
  mock.reset();
});
```

```cjs
const assert = require('node:assert');
const { mock, test } = require('node:test');

test('模拟 setTimeout，使其同步执行而无需实际等待', () => {
  const fn = mock.fn();

  // 可选地选择要模拟的内容
  mock.timers.enable({ apis: ['setTimeout'] });
  setTimeout(fn, 9999);
  assert.strictEqual(fn.mock.callCount(), 0);

  // 推进时间
  mock.timers.tick(9999);
  assert.strictEqual(fn.mock.callCount(), 1);

  // 重置全局跟踪的模拟对象。
  mock.timers.reset();

  // 如果调用 reset 模拟实例，它也会重置计时器实例
  mock.reset();
});
```

相同的模拟功能也暴露在每个测试的 [`TestContext`][] 对象的 mock 属性上。通过测试上下文进行模拟的好处是
一旦测试完成，测试运行器将自动恢复所有模拟的计时器
功能。

```mjs
import assert from 'node:assert';
import { test } from 'node:test';

test('模拟 setTimeout，使其同步执行而无需实际等待', (context) => {
  const fn = context.mock.fn();

  // 可选地选择要模拟的内容
  context.mock.timers.enable({ apis: ['setTimeout'] });
  setTimeout(fn, 9999);
  assert.strictEqual(fn.mock.callCount(), 0);

  // 推进时间
  context.mock.timers.tick(9999);
  assert.strictEqual(fn.mock.callCount(), 1);
});
```

```cjs
const assert = require('node:assert');
const { test } = require('node:test');

test('模拟 setTimeout，使其同步执行而无需实际等待', (context) => {
  const fn = context.mock.fn();

  // 可选地选择要模拟的内容
  context.mock.timers.enable({ apis: ['setTimeout'] });
  setTimeout(fn, 9999);
  assert.strictEqual(fn.mock.callCount(), 0);

  // 推进时间
  context.mock.timers.tick(9999);
  assert.strictEqual(fn.mock.callCount(), 1);
});
```

### 日期

模拟计时器 API 还允许模拟 `Date` 对象。这对于测试依赖时间的功能或模拟内部日历函数（如 `Date.now()`）是一个有用的功能。

日期实现也是 [`MockTimers`][] 类的一部分。请参阅它以获取方法和功能的完整列表。

**注意：** 日期和计时器在一起模拟时是依赖的。这意味着
如果你同时模拟了 `Date` 和 `setTimeout`，推进时间也会
推进模拟的日期，因为它们模拟的是单个内部时钟。

下面的示例展示了如何模拟 `Date` 对象并获取当前
`Date.now()` 值。

```mjs
import assert from 'node:assert';
import { test } from 'node:test';

test('模拟 Date 对象', (context) => {
  // 可选地选择要模拟的内容
  context.mock.timers.enable({ apis: ['Date'] });
  // 如果未指定，初始日期将基于 UNIX 纪元的 0
  assert.strictEqual(Date.now(), 0);

  // 推进时间也会推进日期
  context.mock.timers.tick(9999);
  assert.strictEqual(Date.now(), 9999);
});
```

```cjs
const assert = require('node:assert');
const { test } = require('node:test');

test('模拟 Date 对象', (context) => {
  // 可选地选择要模拟的内容
  context.mock.timers.enable({ apis: ['Date'] });
  // 如果未指定，初始日期将基于 UNIX 纪元的 0
  assert.strictEqual(Date.now(), 0);

  // 推进时间也会推进日期
  context.mock.timers.tick(9999);
  assert.strictEqual(Date.now(), 9999);
});
```

如果没有设置初始纪元，初始日期将基于 Unix 纪元的 0。这是 1970 年 1 月 1 日，00:00:00 UTC。你可以通过向 `.enable()` 方法传递 `now` 属性来设置初始日期。此值将用作模拟 `Date` 对象的初始日期。它可以是正整数，也可以是另一个 Date 对象。

```mjs
import assert from 'node:assert';
import { test } from 'node:test';

test('模拟具有初始时间的 Date 对象', (context) => {
  // 可选地选择要模拟的内容
  context.mock.timers.enable({ apis: ['Date'], now: 100 });
  assert.strictEqual(Date.now(), 100);

  // 推进时间也会推进日期
  context.mock.timers.tick(200);
  assert.strictEqual(Date.now(), 300);
});
```

```cjs
const assert = require('node:assert');
const { test } = require('node:test');

test('模拟具有初始时间的 Date 对象', (context) => {
  // 可选地选择要模拟的内容
  context.mock.timers.enable({ apis: ['Date'], now: 100 });
  assert.strictEqual(Date.now(), 100);

  // 推进时间也会推进日期
  context.mock.timers.tick(200);
  assert.strictEqual(Date.now(), 300);
});
```

你可以使用 `.setTime()` 方法手动将模拟的日期移动到另一个时间。此方法仅接受正整数。

**注意：** 此方法**不会**执行任何在新时间之前过去的模拟计时器。

在下面的示例中，我们为模拟的日期设置了一个新时间。

```mjs
import assert from 'node:assert';
import { test } from 'node:test';

test('设置日期对象的时间', (context) => {
  // 可选地选择要模拟的内容
  context.mock.timers.enable({ apis: ['Date'], now: 100 });
  assert.strictEqual(Date.now(), 100);

  // 推进时间也会推进日期
  context.mock.timers.setTime(1000);
  context.mock.timers.tick(200);
  assert.strictEqual(Date.now(), 1200);
});
```

```cjs
const assert = require('node:assert');
const { test } = require('node:test');

test('设置日期对象的时间', (context) => {
  // 可选地选择要模拟的内容
  context.mock.timers.enable({ apis: ['Date'], now: 100 });
  assert.strictEqual(Date.now(), 100);

  // 推进时间也会推进日期
  context.mock.timers.setTime(1000);
  context.mock.timers.tick(200);
  assert.strictEqual(Date.now(), 1200);
});
```

当你调用 `setTime()` 时，过去安排的计时器**不会**运行。要执行这些计时器，你可以使用 `.tick()` 方法从新时间向前移动。

```mjs
import assert from 'node:assert';
import { test } from 'node:test';

test('setTime 不会执行计时器', (context) => {
  // 可选地选择要模拟的内容
  context.mock.timers.enable({ apis: ['setTimeout', 'Date'] });
  const fn = context.mock.fn();
  setTimeout(fn, 1000);

  context.mock.timers.setTime(800);
  // 计时器未执行，因为时间尚未到达
  assert.strictEqual(fn.mock.callCount(), 0);
  assert.strictEqual(Date.now(), 800);

  context.mock.timers.setTime(1200);
  // 计时器仍然未执行
  assert.strictEqual(fn.mock.callCount(), 0);
  // 推进时间以执行计时器
  context.mock.timers.tick(0);
  assert.strictEqual(fn.mock.callCount(), 1);
  assert.strictEqual(Date.now(), 1200);
});
```

```cjs
const assert = require('node:assert');
const { test } = require('node:test');

test('setTime 不会执行计时器', (context) => {
  // 可选地选择要模拟的内容
  context.mock.timers.enable({ apis: ['setTimeout', 'Date'] });
  const fn = context.mock.fn();
  setTimeout(fn, 1000);

  context.mock.timers.setTime(800);
  // 计时器未执行，因为时间尚未到达
  assert.strictEqual(fn.mock.callCount(), 0);
  assert.strictEqual(Date.now(), 800);

  context.mock.timers.setTime(1200);
  // 计时器仍然未执行
  assert.strictEqual(fn.mock.callCount(), 0);
  // 推进时间以执行计时器
  context.mock.timers.tick(0);
  assert.strictEqual(fn.mock.callCount(), 1);
  assert.strictEqual(Date.now(), 1200);
});
```

使用 `.runAll()` 将执行当前队列中的所有计时器。这也会将模拟的日期推进到最后执行的计时器的时间，就像时间已经过去了一样。

```mjs
import assert from 'node:assert';
import { test } from 'node:test';

test('随着 setTime 推进执行计时器', (context) => {
  // 可选地选择要模拟的内容
  context.mock.timers.enable({ apis: ['setTimeout', 'Date'] });
  const fn = context.mock.fn();
  setTimeout(fn, 1000);
  setTimeout(fn, 2000);
  setTimeout(fn, 3000);

  context.mock.timers.runAll();
  // 所有计时器已执行，因为时间现已到达
  assert.strictEqual(fn.mock.callCount(), 3);
  assert.strictEqual(Date.now(), 3000);
});
```

```cjs
const assert = require('node:assert');
const { test } = require('node:test');

test('随着 setTime 推进执行计时器', (context) => {
  // 可选地选择要模拟的内容
  context.mock.timers.enable({ apis: ['setTimeout', 'Date'] });
  const fn = context.mock.fn();
  setTimeout(fn, 1000);
  setTimeout(fn, 2000);
  setTimeout(fn, 3000);

  context.mock.timers.runAll();
  // 所有计时器已执行，因为时间现已到达
  assert.strictEqual(fn.mock.callCount(), 3);
  assert.strictEqual(Date.now(), 3000);
});
```

## 快照测试

<!-- YAML
added: v22.3.0
changes:
  - version: v23.4.0
    pr-url: https://github.com/nodejs/node/pull/55897
    description: 快照测试不再是实验性功能。
-->

快照测试允许将任意值序列化为字符串值，并与一组已知良好值进行比较。这些已知良好值被称为快照，并存储在快照文件中。快照文件由测试运行器管理，但设计为人类可读以辅助调试。最佳实践是将快照文件与测试文件一起检入版本控制。

快照文件是通过使用 [`--test-update-snapshots`][] 命令行标志启动 Node.js 生成的。每个测试文件都会生成一个单独的快照文件。默认情况下，快照文件与测试文件具有相同的名称，但带有 `.snapshot` 文件扩展名。此行为可以使用 `snapshot.setResolveSnapshotPath()` 函数进行配置。每个快照断言对应于快照文件中的一个导出。

下面显示了一个快照测试示例。第一次执行此测试时，它将失败，因为相应的快照文件不存在。

```js
// test.js
suite('快照测试套件', () => {
  test('快照测试', (t) => {
    t.assert.snapshot({ value1: 1, value2: 2 });
    t.assert.snapshot(5);
  });
});
```

通过使用 `--test-update-snapshots` 运行测试文件来生成快照文件。测试应该通过，并且一个名为 `test.js.snapshot` 的文件将创建在与测试文件相同的目录中。快照文件的内容如下所示。每个快照由测试的全名和一个计数器标识，以区分同一测试中的快照。

```js
exports[`快照测试套件 > 快照测试 1`] = `
{
  "value1": 1,
  "value2": 2
}
`;

exports[`快照测试套件 > 快照测试 2`] = `
5
`;
```

一旦创建了快照文件，再次运行测试而不使用 `--test-update-snapshots` 标志。现在测试应该通过。

## 测试报告器

<!-- YAML
added:
  - v19.6.0
  - v18.15.0
changes:
  - version: v27.0.0-alpha.0.4.0
    pr-url: https://github.com/nodejs/node/pull/68100
    description: Added the `tree` reporter.
  - version: v23.0.0
    pr-url: https://github.com/nodejs/node/pull/54548
    description: The default reporter on non-TTY stdout is changed from `tap` to
                 `spec`, aligning with TTY stdout.
  - version:
    - v19.9.0
    - v18.17.0
    pr-url: https://github.com/nodejs/node/pull/47238
    description: Reporters are now exposed at `node:test/reporters`.
-->

`node:test` 模块支持传递 [`--test-reporter`][] 标志，以便测试运行器使用特定的报告器。

支持以下内置报告器：

* `spec`。`spec` 报告器以便于阅读的格式输出测试结果，并在报告末尾显示错误详情。此为默认报告器。

* `tap`
  `tap` 报告器以 [TAP][] 格式输出测试结果。

* `dot`
  `dot` 报告器以紧凑格式输出测试结果，其中每个通过的测试由一个 `.` 表示，每个失败的测试由一个 `X` 表示。

* `junit`
  `junit` 报告器以 jUnit XML 格式输出测试结果

* `lcov`
  `lcov` 报告器在与 [`--experimental-test-coverage`][] 标志一起使用时输出测试覆盖率。

* `tree`。`tree` 报告器按文件归类测试结果，并在父项下显示每个测试，格式便于阅读。失败测试旁显示错误详情，末尾给出执行摘要、失败测试及文件列表。适合定位大型测试套件中跨文件的失败。

便于人工阅读的报告器（`spec`、`tree` 和 `dot`）的具体输出可能随 Node.js 版本变化，不宜作为程序接口。与自动化工具集成时，可选用该工具支持的 `tap`、`junit` 或 `lcov` 格式。要直接以编程方式获取测试运行器事件，请使用 {TestsStream}。

报告器可通过 `node:test/reporters` 模块获得：

```mjs
import { tap, spec, dot, junit, lcov, tree } from 'node:test/reporters';
```

```cjs
const { tap, spec, dot, junit, lcov, tree } = require('node:test/reporters');
```

### 自定义报告器

[`--test-reporter`][] 可用于指定自定义报告器的路径。自定义报告器是一个导出值的模块，该值被 [stream.compose][] 接受。报告器应转换由 {TestsStream} 发出的事件

使用 {stream.Transform} 的自定义报告器示例：

```mjs
import { Transform } from 'node:stream';

const customReporter = new Transform({
  writableObjectMode: true,
  transform(event, encoding, callback) {
    switch (event.type) {
      case 'test:dequeue':
        callback(null, `test ${event.data.name} dequeued`);
        break;
      case 'test:enqueue':
        callback(null, `test ${event.data.name} enqueued`);
        break;
      case 'test:watch:drained':
        callback(null, 'test watch queue drained');
        break;
      case 'test:watch:restarted':
        callback(null, 'test watch restarted due to file change');
        break;
      case 'test:start':
        callback(null, `test ${event.data.name} started`);
        break;
      case 'test:pass':
        callback(null, `test ${event.data.name} passed`);
        break;
      case 'test:fail':
        callback(null, `test ${event.data.name} failed`);
        break;
      case 'test:plan':
        callback(null, 'test plan');
        break;
      case 'test:diagnostic':
      case 'test:stderr':
      case 'test:stdout':
        callback(null, event.data.message);
        break;
      case 'test:coverage': {
        const { totalLineCount } = event.data.summary.totals;
        callback(null, `总行数：${totalLineCount}\n`);
        break;
      }
    }
  },
});

export default customReporter;
```

```cjs
const { Transform } = require('node:stream');

const customReporter = new Transform({
  writableObjectMode: true,
  transform(event, encoding, callback) {
    switch (event.type) {
      case 'test:dequeue':
        callback(null, `test ${event.data.name} dequeued`);
        break;
      case 'test:enqueue':
        callback(null, `test ${event.data.name} enqueued`);
        break;
      case 'test:watch:drained':
        callback(null, 'test watch queue drained');
        break;
      case 'test:watch:restarted':
        callback(null, 'test watch restarted due to file change');
        break;
      case 'test:start':
        callback(null, `test ${event.data.name} started`);
        break;
      case 'test:pass':
        callback(null, `test ${event.data.name} passed`);
        break;
      case 'test:fail':
        callback(null, `test ${event.data.name} failed`);
        break;
      case 'test:plan':
        callback(null, 'test plan');
        break;
      case 'test:diagnostic':
      case 'test:stderr':
      case 'test:stdout':
        callback(null, event.data.message);
        break;
      case 'test:coverage': {
        const { totalLineCount } = event.data.summary.totals;
        callback(null, `总行数：${totalLineCount}\n`);
        break;
      }
    }
  },
});

module.exports = customReporter;
```

使用生成器函数的自定义报告器示例：

```mjs
export default async function * customReporter(source) {
  for await (const event of source) {
    switch (event.type) {
      case 'test:dequeue':
        yield `test ${event.data.name} dequeued\n`;
        break;
      case 'test:enqueue':
        yield `test ${event.data.name} enqueued\n`;
        break;
      case 'test:watch:drained':
        yield 'test watch queue drained\n';
        break;
      case 'test:watch:restarted':
        yield 'test watch restarted due to file change\n';
        break;
      case 'test:start':
        yield `test ${event.data.name} started\n`;
        break;
      case 'test:pass':
        yield `test ${event.data.name} passed\n`;
        break;
      case 'test:fail':
        yield `test ${event.data.name} failed\n`;
        break;
      case 'test:plan':
        yield 'test plan\n';
        break;
      case 'test:diagnostic':
      case 'test:stderr':
      case 'test:stdout':
        yield `${event.data.message}\n`;
        break;
      case 'test:coverage': {
        const { totalLineCount } = event.data.summary.totals;
        yield `总行数：${totalLineCount}\n`;
        break;
      }
    }
  }
}
```

```cjs
module.exports = async function * customReporter(source) {
  for await (const event of source) {
    switch (event.type) {
      case 'test:dequeue':
        yield `test ${event.data.name} dequeued\n`;
        break;
      case 'test:enqueue':
        yield `test ${event.data.name} enqueued\n`;
        break;
      case 'test:watch:drained':
        yield 'test watch queue drained\n';
        break;
      case 'test:watch:restarted':
        yield 'test watch restarted due to file change\n';
        break;
      case 'test:start':
        yield `test ${event.data.name} started\n`;
        break;
      case 'test:pass':
        yield `test ${event.data.name} passed\n`;
        break;
      case 'test:fail':
        yield `test ${event.data.name} failed\n`;
        break;
      case 'test:plan':
        yield 'test plan\n';
        break;
      case 'test:diagnostic':
      case 'test:stderr':
      case 'test:stdout':
        yield `${event.data.message}\n`;
        break;
      case 'test:coverage': {
        const { totalLineCount } = event.data.summary.totals;
        yield `总行数：${totalLineCount}\n`;
        break;
      }
    }
  }
};
```

提供给 `--test-reporter` 的值应该是一个字符串，类似于 JavaScript 代码中 `import()` 使用的字符串，或者是提供给 [`--import`][] 的值。

### 多个报告器

[`--test-reporter`][] 标志可以指定多次，以多种格式报告测试结果。在这种情况下，需要使用 [`--test-reporter-destination`][] 为每个报告器指定一个目标。目标可以是 `stdout`、`stderr` 或文件路径。报告器和目标根据它们指定的顺序进行配对。

在以下示例中，`spec` 报告器将输出到 `stdout`，而 `dot` 报告器将输出到 `file.txt`：

```bash
node --test-reporter=spec --test-reporter=dot --test-reporter-destination=stdout --test-reporter-destination=file.txt
```

当指定单个报告器时，除非明确提供了目标，否则目标将默认为 `stdout`。

## `run([options])`

<!-- YAML
added:
  - v18.9.0
  - v16.19.0
changes:
  - version: v27.0.0-alpha.0.5.0
    pr-url: https://github.com/nodejs/node/pull/68082
    description: Added the experimental `repeat` option.
  - version:
     - v27.0.0-alpha.0.0.0
     - v26.14.0
    pr-url: https://github.com/nodejs/node/pull/66578
    description: Added the `forbidOnly` option.
  - version:
     - v26.2.0
     - v24.19.0
    pr-url: https://github.com/nodejs/node/pull/63221
    description: Added the `testTagFilters` option.
  - version:
     - v25.6.0
     - v24.14.0
    pr-url: https://github.com/nodejs/node/pull/61367
    description: Add the `env` option.
  - version: v24.7.0
    pr-url: https://github.com/nodejs/node/pull/59443
    description: Added a rerunFailuresFilePath option.
  - version: v23.0.0
    pr-url: https://github.com/nodejs/node/pull/54705
    description: Added the `cwd` option.
  - version:
    - v23.0.0
    - v22.10.0
    pr-url: https://github.com/nodejs/node/pull/53937
    description: Added coverage options.
  - version: v22.8.0
    pr-url: https://github.com/nodejs/node/pull/53927
    description: Added the `isolation` option.
  - version: v22.6.0
    pr-url: https://github.com/nodejs/node/pull/53866
    description: Added the `globPatterns` option.
  - version:
    - v22.0.0
    - v20.14.0
    pr-url: https://github.com/nodejs/node/pull/52038
    description: Added the `forceExit` option.
  - version:
    - v20.1.0
    - v18.17.0
    pr-url: https://github.com/nodejs/node/pull/47628
    description: Add a testNamePatterns option.
-->

* `options` {Object} 用于运行测试的配置选项。支持以下属性：
  * `concurrency` {number|boolean} 如果提供数字，则会有相应数量的测试进程并行运行，每个进程对应一个测试文件。
    如果为 `true`，则会并行运行 `os.availableParallelism() - 1` 个测试文件。
    如果为 `false`，则一次只运行一个测试文件。
    **默认：** `false`。
  * `cwd` {string} 指定测试运行器使用的当前工作目录。
    作为解析文件时的基准路径，效果相当于从该目录[通过命令行运行测试][]。
    **默认：** `process.cwd()`。
  * `files` {Array} 包含要运行的文件列表的数组。
    **默认：** 与[通过命令行运行测试][]相同。
  * `forceExit` {boolean} 配置测试运行器在所有已知测试执行完毕后退出进程，即使事件循环仍会保持活动状态也是如此。**默认：** `false`。
  * `forbidOnly` {boolean} 声明测试或套件时设置了 `only: true`，或调用了 `testContext.runOnly(true)`，则运行失败。请参阅 [`only` 测试](#only-tests)。
    **默认值：** [`--test-forbid-only`][] 的值。
  * `globPatterns` {Array} 包含用于匹配测试文件的 glob 模式列表的数组。此选项不能与 `files` 一起使用。
    **默认：** 与[通过命令行运行测试][]相同。
  * `inspectPort` {number|Function} 设置测试子进程的检查器端口。可以是一个数字，也可以是不接受参数并返回数字的函数。如果提供的是 nullish 值，每个进程都会获得自己的端口，端口从主进程的 `process.debugPort` 开始递增。如果 `isolation` 选项设置为 `'none'`，则会忽略此选项，因为不会生成子进程。**默认：** `undefined`。
  * `isolation` {string} 配置测试隔离类型。如果设置为 `'process'`，每个测试文件都会在单独的子进程中运行。如果设置为 `'none'`，所有测试文件都会在当前进程中运行。**默认：** `'process'`。
  * `only` {boolean} 如果为真值，测试上下文将只运行设置了 `only` 选项的测试
  * `setup` {Function} 接受 `TestsStream` 实例的函数，可用于在运行任何测试之前设置监听器。
    **默认：** `undefined`。
  * `execArgv` {Array} 生成子进程时传递给 `node` 可执行文件的 CLI 标志数组。`isolation` 为 `'none'` 时，此选项无效。
    **默认：** `[]`
  * `argv` {Array} 生成子进程时传递给每个测试文件的 CLI 标志数组。`isolation` 为 `'none'` 时，此选项无效。
    **默认：** `[]`。
  * `signal` {AbortSignal} 允许中止正在进行的测试执行。
  * `testNamePatterns` {string|RegExp|Array} 字符串、RegExp 或 RegExp 数组，可用于仅运行名称与所提供模式匹配的测试。测试名称模式会被解释为 JavaScript 正则表达式。对于执行的每个测试，还会运行相应的测试钩子，例如 `beforeEach()`。
    **默认：** `undefined`。
  * `testSkipPatterns` {string|RegExp|Array} 字符串、RegExp 或 RegExp 数组，可用于排除名称与所提供模式匹配的测试。测试名称模式会被解释为 JavaScript 正则表达式。对于执行的每个测试，还会运行相应的测试钩子，例如 `beforeEach()`。
    **默认：** `undefined`。
  * `testTagFilters` {string|string\[]} 布尔表达式或布尔表达式数组，用于根据测试声明的标签筛选测试。多个表达式按 AND 组合。等同于在命令行中传入 [`--experimental-test-tag-filter`][]。参见[测试标签][]。**默认：** `undefined`。
  * `timeout` {number} 测试执行在多少毫秒后失败。
    如果未指定，子测试将从其父测试继承此值。
    **默认：** `Infinity`。
  * `watch` {boolean} 是否以监视模式运行。**默认：** `false`。
  * `shard` {Object} 在特定分片中运行测试。**默认：** `undefined`。
    * `index` {number} 是介于 1 和 `<total>` 之间的正整数，用于指定要运行的分片索引。此选项为_必需_。
    * `total` {number} 是一个正整数，用于指定将测试文件拆分成的分片总数。此选项为_必需_。
  * `randomize` {boolean} 随机化测试文件和排队测试的执行顺序。此选项不支持与 `watch: true` 一起使用。
    **默认：** `false`。
  * `randomSeed` {number} 随机化执行顺序时使用的种子。设置此选项后，可确定性地重放相同的随机顺序，同时也会启用随机化。该值必须是介于 `0` 和 `4294967295` 之间的整数。
    **默认：** `undefined`。
  * `repeat` {integer} 每项测试默认执行的总次数，包括首次执行。这是实验性选项。测试和套件的 `repeat` 选项优先。更新快照时不得大于 `1`。参见[重复运行测试][repeating tests]。**默认值：** [`--experimental-test-repeat`][] 的值，未设置时为 `1`。
  * `rerunFailuresFilePath` {string} 测试运行器用于存储测试状态的文件路径，以便在下次运行时只重新运行失败的测试。有关详细信息，请参见 \[重新运行失败的测试]\[]。
    **默认：** `undefined`。
  * `coverage` {boolean} 启用[代码覆盖率][]收集。
    **默认：** `false`。
  * `coverageExcludeGlobs` {string|Array} 使用 glob 模式从代码覆盖率中排除特定文件，该模式可匹配绝对和相对文件路径。此属性仅在 `coverage` 设置为 `true` 时适用。如果同时提供 `coverageExcludeGlobs` 和 `coverageIncludeGlobs`，文件必须同时符合**这两项**条件，才能包含在覆盖率报告中。
    **默认：** `undefined`。
  * `coverageIncludeGlobs` {string|Array} 使用 glob 模式将特定文件纳入代码覆盖率，该模式可匹配绝对和相对文件路径。此属性仅在 `coverage` 设置为 `true` 时适用。如果同时提供 `coverageExcludeGlobs` 和 `coverageIncludeGlobs`，文件必须同时符合**这两项**条件，才能包含在覆盖率报告中。
    **默认：** `undefined`。
  * `coverageIncludeAll` {boolean} 将测试运行期间从未加载的源文件也纳入覆盖率报告，并将其覆盖率报告为零。候选文件会在 `cwd` 中搜索，并接受与报告其余部分相同的 `coverageIncludeGlobs` 和 `coverageExcludeGlobs` 筛选。此属性仅在 `coverage` 设置为 `true` 时适用。
    **默认：** `false`。
  * `lineCoverage` {number} 要求达到的最低行覆盖率百分比。如果代码覆盖率未达到指定阈值，进程将以代码 `1` 退出。
    **默认：** `0`。
  * `branchCoverage` {number} 要求达到的最低分支覆盖率百分比。如果代码覆盖率未达到指定阈值，进程将以代码 `1` 退出。
    **默认：** `0`。
  * `functionCoverage` {number} 要求达到的最低函数覆盖率百分比。如果代码覆盖率未达到指定阈值，进程将以代码 `1` 退出。
    **默认：** `0`。
  * `env` {Object} 指定要传递给测试进程的环境变量。此选项不能与 `isolation='none'` 一起使用。这些变量会覆盖主进程中的相应变量，且不会与 `process.env` 合并。
    **默认：** `process.env`。
* 返回值：{TestsStream}

**注意：** `shard` 用于在机器或进程之间水平并行化测试运行，适用于跨不同环境的大规模执行。它与 `watch` 模式不兼容，后者旨在通过在文件更改时自动重新运行测试来实现快速代码迭代。

```mjs
import { tap } from 'node:test/reporters';
import { run } from 'node:test';
import process from 'node:process';
import path from 'node:path';

run({ files: [path.resolve('./tests/test.js')] })
 .on('test:fail', () => {
   process.exitCode = 1;
 })
 .compose(tap)
 .pipe(process.stdout);
```

```cjs
const { tap } = require('node:test/reporters');
const { run } = require('node:test');
const path = require('node:path');

run({ files: [path.resolve('./tests/test.js')] })
 .on('test:fail', () => {
   process.exitCode = 1;
 })
 .compose(tap)
 .pipe(process.stdout);
```

## 测试套件

<!-- YAML
added:
  - v22.0.0
  - v20.13.0
changes:
  - version: v27.0.0-alpha.0.5.0
    pr-url: https://github.com/nodejs/node/pull/68082
    description: Added the experimental `repeat` option.
-->

* `name` {string} 套件的名称，在报告测试结果时显示。**默认：** `fn` 的 `name` 属性；如果 `fn` 没有名称，则为 `'<anonymous>'`。
* `options` {Object} 套件的可选配置项。
  支持与 `test([name][, options][, fn])` 相同的选项。
* `fn` {Function|AsyncFunction} 声明嵌套测试和套件的套件函数。该函数的第一个参数是一个 [`SuiteContext`][] 对象。**默认：** 无操作函数。
* 返回值：{Promise} 立即以 `undefined` 兑现。

`suite()` 函数从 `node:test` 模块导入。

## 跳过套件

<!-- YAML
added:
  - v22.0.0
  - v20.13.0
-->

用于跳过套件的简写。这与 [`suite([name], { skip: true }[, fn])`][suite options] 相同。

## 仅运行此套件

<!-- YAML
added:
  - v22.0.0
  - v20.13.0
-->

用于将套件标记为 `TODO` 的简写。这与 [`suite([name], { todo: true }[, fn])`][suite options] 相同。

## 仅运行此套件

<!-- YAML
added:
  - v22.0.0
  - v20.13.0
-->

用于将套件标记为 `only` 的简写。这与 [`suite([name], { only: true }[, fn])`][suite options] 相同。

## 测试

<!-- YAML
added:
  - v18.0.0
  - v16.17.0
changes:
  - version: v27.0.0-alpha.0.5.0
    pr-url: https://github.com/nodejs/node/pull/68082
    description: Added the experimental `repeat` option.
  - version:
     - v26.2.0
     - v24.19.0
    pr-url: https://github.com/nodejs/node/pull/63221
    description: Added the `tags` option.
  - version:
    - v20.2.0
    - v18.17.0
    pr-url: https://github.com/nodejs/node/pull/47909
    description: Added the `skip`, `todo`, and `only` shorthands.
  - version:
    - v18.8.0
    - v16.18.0
    pr-url: https://github.com/nodejs/node/pull/43554
    description: Add a `signal` option.
  - version:
    - v18.7.0
    - v16.17.0
    pr-url: https://github.com/nodejs/node/pull/43505
    description: Add a `timeout` option.
-->

* `name` {string} 测试的名称，在报告测试结果时显示。**默认值：** `fn` 的 `name` 属性；如果 `fn` 没有名称，则为 `'<anonymous>'`。
* `options` {Object} 测试的配置选项。支持以下属性：
  * `concurrency` {number|boolean} 如果提供的是数字，则会有相应数量的测试异步运行（它们仍由单线程事件循环管理）。
    如果为 `true`，所有已调度的异步测试都会在线程内并发运行。如果为 `false`，则一次只运行一个测试。
    如果未指定，子测试将从其父测试继承此值。
    **默认值：** `false`。
  * `expectFailure` {boolean|string|RegExp|Function|Object|Error} 如果为真值，则表示预期测试失败。如果提供非空字符串，该字符串会作为测试预期失败的原因显示在测试结果中。如果直接提供 {RegExp|Function|Object|Error}（不使用 `{ match: … }` 包装），则只有在抛出的错误匹配时测试才会通过，其行为遵循 [`assert.throws`][]。若要同时提供原因和验证条件，请传入一个包含 `label`（字符串）和 `match`（RegExp、Function、Object 或 Error）的对象。
    **默认值：** `false`。
  * `only` {boolean} 如果为真值，并且测试上下文配置为运行 `only` 测试，则会运行此测试。否则会跳过该测试。
    **默认值：** `false`。
  * `signal` {AbortSignal} 允许中止正在进行的测试。
  * `skip` {boolean|string} 如果为真值，则跳过测试。如果提供字符串，该字符串会作为跳过测试的原因显示在测试结果中。**默认值：** `false`。
  * `tags` {string\[]} 与测试关联的字符串标签数组。
    与 [`--experimental-test-tag-filter`][] 一起使用，以筛选要运行的测试。标签会通过并集从套件继承到嵌套测试。参见[测试标签][]。**默认值：** `[]`。
  * `todo` {boolean|string} 如果为真值，则将测试标记为 `TODO`。如果提供字符串，该字符串会作为测试为 `TODO` 的原因显示在测试结果中。**默认值：** `false`。
  * `timeout` {number} 测试在指定毫秒数后失败。如果未指定，子测试将从其父测试继承此值。
    **默认值：** `Infinity`。
  * `plan` {number} 测试中预期运行的断言和子测试数量。
    如果测试中运行的断言数量与计划中指定的数量不匹配，测试将失败。
    **默认值：** `undefined`。
  * `repeat` {integer} 测试执行的总次数，包括首次执行。这是实验性选项。在套件上使用时，为套件中的测试设置默认次数。参见[重复运行测试][repeating tests]。**默认值：** 最近外层套件的次数、根次数，或 `1`。
  * `fn` {Function|AsyncFunction} 要测试的函数。如果提供，则优先于 `fn` 参数。
  * `name` {string} 测试的名称。如果提供，则优先于 `name` 参数。
* `fn` {Function|AsyncFunction} 要测试的函数。此函数的第一个参数是 [`TestContext`][] 对象。如果测试使用回调，则回调函数作为第二个参数传入。**默认值：** 空操作函数。
* 返回值：{Promise} 测试完成后兑现为 `undefined`；如果测试在套件内运行，则立即兑现。

`test()` 函数是从 `test` 模块导入的一个值。每次调用此函数都会向 {TestsStream} 报告一个测试。

传递给 `fn` 参数的 `TestContext` 对象可用于执行与当前测试相关的操作。示例包括跳过测试、添加额外的诊断信息，或创建子测试。

`test()` 返回一个在测试完成后兑现的 `Promise`。
如果在套件内调用 `test()`，它会立即兑现。
顶层测试的返回值通常可以忽略。
但是，子测试的返回值应当使用，以防止父测试过早结束并取消子测试，如以下示例所示。

```js
test('顶层测试', async (t) => {
  // 如果删除下一行中的 'await'，则下面子测试中的 setTimeout() 将会导致
  // 它的存活时间超过其父测试。一旦父测试完成，它将取消任何未完成的子测试。
  await t.test('运行时间较长的子测试', async (t) => {
    return new Promise((resolve, reject) => {
      setTimeout(resolve, 1000);
    });
  });
});
```

`timeout` 选项可用于在测试执行时间超过 `timeout` 毫秒时使其失败。但是，这不是一种可靠的取消测试机制，因为正在运行的测试可能会阻塞应用程序线程，从而阻止计划中的取消。

## `test.skip([name][, options][, fn])`

跳过测试的简写形式，  
这与 [`test([name], { skip: true }[, fn])`][it options] 相同。

## `test.todo([name][, options][, fn])`

用于将测试标记为 `TODO` 的简写，  
这与 [`test([name], { todo: true }[, fn])`][it options] 相同。

## `test.only([name][, options][, fn])`

用于将测试标记为 `only` 的简写，  
这与 [`test([name], { only: true }[, fn])`][it options] 相同。

## `describe([name][, options][, fn])`

[`suite()`][] 的别名。

`describe()` 函数从 `node:test` 模块导入。

## `describe.skip([name][, options][, fn])`

用于跳过套件的简写。这与
[`describe([name], { skip: true }[, fn])`][describe options] 相同。

## `describe.todo([name][, options][, fn])`

用于将套件标记为 `TODO` 的简写。这与
[`describe([name], { todo: true }[, fn])`][describe options] 相同。

## `describe.only([name][, options][, fn])`

<!-- YAML
added:
  - v19.8.0
  - v18.15.0
-->

用于将套件标记为 `only` 的简写。这与
[`describe([name], { only: true }[, fn])`][describe options] 相同。

## `it([name][, options][, fn])`

<!-- YAML
added:
  - v18.6.0
  - v16.17.0
changes:
  - version:
    - v19.8.0
    - v18.16.0
    pr-url: https://github.com/nodejs/node/pull/46889
    description: "调用 `it()` 现在等同于调用 `test()`。"
-->

[`test()`][] 的别名。

`it()` 函数从 `node:test` 模块导入。

## 仅运行

用于跳过测试的简写，  
这与 [仅][it options] 相同。

## 跳过

用于将测试标记为 已跳过 的简写，  
这与 [跳过][it options] 相同。

## 仅运行（异步）

<!-- YAML
added:
  - v19.8.0
  - v18.15.0
-->

用于将测试标记为 仅运行 的简写，
这与 [仅][it options] 相同。

## 钩子

<!-- YAML
added:
  - v18.8.0
  - v16.18.0
-->

* 钩子 {Function|AsyncFunction} 钩子函数。
  如果钩子使用回调，
  则回调函数作为第二个参数传入。**默认：** 无操作函数。
* 选项 {Object} 钩子的配置项。支持以下属性：
  * signal {AbortSignal} 允许中止正在进行中的钩子。
  * timeout {number} 钩子在多少毫秒后失败。
    如果未指定，子测试会从其父级继承此值。
    **默认：** 0。

此函数创建一个在执行套件之前运行的钩子。

```js
describe('tests', async () => {
  before(() => console.log('即将运行一些测试'));
  it('is a subtest', () => {
    // 这里有一些相关断言
  });
});
```

## `after([fn][, options])`

<!-- YAML
added:
 - v18.8.0
 - v16.18.0
-->

* `fn` {Function|AsyncFunction} 钩子函数。
  如果钩子使用回调，
  则回调函数作为第二个参数传入。**默认值：** 无操作函数。
* `options` {Object} 钩子的配置项。支持以下属性：
  * `signal` {AbortSignal} 允许中止正在进行的钩子。
  * `timeout` {number} 钩子在多少毫秒后失败。
    如果未指定，子测试会从其父级继承此值。
    **默认值：** `Infinity`。

此函数会创建一个在套件执行之后运行的钩子。

```js
describe('tests', async () => {
  after(() => console.log('测试运行结束'));
  it('is a subtest', () => {
    // 这里有一些相关断言
  });
});
```

**注意：** `after` 钩子保证会运行，
即使套件内的测试失败也是如此。

## `beforeEach([fn][, options])`

<!-- YAML
added:
  - v18.8.0
  - v16.18.0
-->

* `fn` {Function|AsyncFunction} 钩子函数。
  如果钩子使用回调，则回调函数会作为第二个参数传入。**默认值：** 无操作函数。
* `options` {Object} 钩子选项。支持以下属性：
  * `signal` {AbortSignal} 允许中止正在进行的钩子。
  * `timeout` {number} 钩子失败前等待的毫秒数。
    如果未指定，子测试会从其父测试继承此值。
    **默认值：** `Infinity`。

此函数创建一个在当前测试套件中的每个测试之前运行的钩子。

```js
describe('tests', async () => {
  beforeEach(() => console.log('A test is about to run'));
  it('is a subtest', () => {
    // 此处有一些相关的断言
  });
});
```

## `afterEach([fn][, options])`

<!-- YAML
added:
  - v18.8.0
  - v16.18.0
-->

* `fn` {Function|AsyncFunction} 钩子函数。
  如果钩子使用回调函数，则该回调函数会作为第二个参数传入。**默认值：** 空操作函数。
* `options` {Object} 钩子配置选项。支持以下属性：
  * `signal` {AbortSignal} 允许中止正在执行的钩子。
  * `timeout` {number} 钩子失败前的毫秒数。
    如果未指定，子测试将从其父测试继承此值。
    **默认值：** `Infinity`。

此函数会创建一个钩子，在当前测试套件中的每项测试之后运行。
即使测试失败，`afterEach()` 钩子也会运行。

```js
describe('tests', async () => {
  afterEach(() => console.log('Test run completed'));
  it('is a subtest', () => {
    // Write related assertions here
  });
});
```

## 断言

<!-- YAML
added:
  - v23.7.0
  - v22.14.0
-->

一个对象，其方法用于配置当前进程中 `node:assert` 对象可用的断言。默认情况下，`node:assert` 中的方法和快照测试函数可用。

可以通过将通用配置代码放入通过 `--import` 或 `--require` 预加载的模块中，将相同的配置应用于所有文件。

### 断言函数

<!-- YAML
added:
  - v23.7.0
  - v22.14.0
-->

使用给定的名称和函数定义一个新的断言函数。如果同名断言已存在，则会被替换。

## 快照

<!-- YAML
added: v22.3.0
-->

一个对象，其方法用于配置当前进程中的默认快照设置。可以通过将通用配置代码放入通过 `--import` 或 `--require` 预加载的模块中，将相同的配置应用于所有文件。

### 默认序列化器

<!-- YAML
added: v22.3.0
-->

* `add` {Array} 作为快照测试默认序列化器使用的同步函数数组。

此函数用于自定义测试运行器使用的默认序列化机制。默认情况下，测试运行器通过对提供的值调用 `util.inspect` 来序列化值。`util.inspect` 在循环结构和支持的数据类型方面确实存在限制。如果需要更强大的序列化机制，应使用此函数。

### 快照文件名

<!-- YAML
added: v22.3.0
-->

* `fn` {Function} 用于计算快照文件位置的函数。
  此函数接收测试文件的路径作为其唯一参数。如果测试未关联文件（例如在 REPL 中），则输入为
  `undefined`。`fn()` 必须返回一个字符串，用于指定快照文件的位置。

此函数用于自定义快照测试所使用的快照文件位置。默认情况下，快照文件的名称与入口文件相同，扩展名为 `.snap`。

## 类：MockTracker

<!-- YAML
added:
  - v19.1.0
  - v18.13.0
-->

`MockTracker` 类用于检查或操纵通过 [`node:test`][] API 创建的 mock 的行为。

### 调用记录

<!-- YAML
added:
  - v19.1.0
  - v18.13.0
-->

* 类型：{Array}

一个 getter，返回用于跟踪对 mock 调用的内部数组副本。数组中的每个条目都是一个具有以下属性的对象。

* `arguments` {Array} 传递给 mock 函数的参数数组。
* `error` {any} 如果被 mock 的函数抛出了错误，则此属性包含抛出的值。**默认值：** `undefined`。
* `result` {any} 被 mock 函数返回的值。
* `stack` {Error} 一个 `Error` 对象，其堆栈可用于确定被 mock 函数调用的调用站点。
* `this` {Function|undefined} 如果被 mock 的函数是构造函数，则此字段包含正在构造的类。否则，它将是
  `undefined`。
* `type` {any} 被 mock 函数的 `this` 值。

### 调用次数

<!-- YAML
added:
  - v19.1.0
  - v18.13.0
-->

* 返回：{integer} 此 mock 被调用的次数。

此函数返回此 mock 被调用的次数。此函数比检查 `calls` 更高效，因为 `calls` 是一个会创建内部调用跟踪数组副本的 getter。

### 重置实现

<!-- YAML
added:
  - v19.1.0
  - v18.13.0
-->

* `implementation` {Function|AsyncFunction} 用作 mock 新实现的函数。

此函数用于更改现有 mock 的行为。

以下示例使用 `MockTracker` 创建一个 mock 函数，调用该 mock 函数，然后将 mock 实现更改为另一个函数。

```js
test('更改 mock 行为', (t) => {
  let cnt = 0;

  function addOne() {
    cnt++;
    return cnt;
  }

  function addTwo() {
    cnt += 2;
    return cnt;
  }

  const fn = t.mock.fn(addOne);

  assert.strictEqual(fn(), 1);
  fn.mock.mockImplementation(addTwo);
  assert.strictEqual(fn(), 3);
  assert.strictEqual(fn(), 5);
});
```

### `ctx.mockImplementationOnce(implementation[, onCall])`

<!-- YAML
added:
  - v19.1.0
  - v18.13.0
-->

* `implementation` {Function|AsyncFunction} 用作由 `onCall` 指定的调用编号的 mock 实现的函数。
* `onCall` {integer} 将使用 `implementation` 的调用编号。如果
  指定的调用已经发生，则抛出异常。
  **默认值：** 下一次调用的编号。

此函数用于仅更改现有 mock 单次调用的行为。一旦 `onCall` 指定的调用发生，mock 将恢复为如果未调用 `mockImplementationOnce()` 时本应具有的行为。

以下示例使用 `t.mock.fn()` 创建一个 mock 函数，调用该 mock 函数，将下一次调用的 mock 实现更改为另一个函数，然后恢复其之前的行为。

```js
test('只更改一次 mock 行为', (t) => {
  let cnt = 0;

  function addOne() {
    cnt++;
    return cnt;
  }

  function addTwo() {
    cnt += 2;
    return cnt;
  }

  const fn = t.mock.fn(addOne);

  assert.strictEqual(fn(), 1);
  fn.mock.mockImplementationOnce(addTwo);
  assert.strictEqual(fn(), 3);
  assert.strictEqual(fn(), 4);
});
```

### `ctx.mockRejectedValue(reason)`

<!-- YAML
added:
 - v27.0.0-alpha.0.0.0
 - v26.14.0
-->

* `reason` {any} 返回的 Promise 拒绝时使用的值。

将模拟的实现改为返回一个以 `reason` 拒绝的 Promise 的函数。这是 `ctx.mockImplementation(() => Promise.reject(reason))` 的简写。

```js
test('mocks a rejected value', async (t) => {
  const fn = t.mock.fn();

  fn.mock.mockRejectedValue(new Error('boom'));
  await assert.rejects(fn(), { message: 'boom' });
});
```

### `ctx.mockResolvedValue(value)`

<!-- YAML
added:
 - v27.0.0-alpha.0.0.0
 - v26.14.0
-->

* `value` {any} 返回的 Promise 兑现时使用的值。

将模拟的实现改为返回一个以 `value` 兑现的 Promise 的函数。这是 `ctx.mockImplementation(() => Promise.resolve(value))` 的简写。

```js
test('mocks a resolved value', async (t) => {
  const fn = t.mock.fn();

  fn.mock.mockResolvedValue(42);
  assert.strictEqual(await fn(), 42);
});
```

### `ctx.mockReturnValue(value)`

<!-- YAML
added:
 - v27.0.0-alpha.0.0.0
 - v26.14.0
-->

* `value` {any} 模拟函数返回的值。

将模拟的实现改为返回 `value` 的函数。这是 `ctx.mockImplementation(() => value)` 的简写。

```js
test('mocks a return value', (t) => {
  const fn = t.mock.fn();

  fn.mock.mockReturnValue(42);
  assert.strictEqual(fn(), 42);
  assert.strictEqual(fn(), 42);
});
```

### `ctx.mockThrownValue(value)`

<!-- YAML
added:
 - v27.0.0-alpha.0.0.0
 - v26.14.0
-->

* `value` {any} 模拟函数抛出的值。

将模拟的实现改为抛出 `value` 的函数。这是 `ctx.mockImplementation(() => { throw value; })` 的简写。

```js
test('mocks a thrown value', (t) => {
  const fn = t.mock.fn();

  fn.mock.mockThrownValue(new Error('boom'));
  assert.throws(fn, { message: 'boom' });
});
```

### `ctx.resetCalls()`

<!-- YAML
added:
  - v19.3.0
  - v18.13.0-->

重置 mock 函数的调用历史。

### `ctx.restore()`

<!-- YAML
added:
  - v19.1.0
  - v18.13.0-->

将 mock 函数实现重置为其原始行为。调用此函数后仍可继续使用 mock。

## 类：`MockModuleContext`

<!-- YAML
added:
  - v22.3.0
  - v20.18.0
-->

> 稳定性：1.0 - 早期开发阶段

`MockModuleContext` 类用于操纵通过 [`MockTracker`][] API 创建的模块 mock 的行为。

### `ctx.restore()`

<!-- YAML
added:
  - v22.3.0
  - v20.18.0
-->

重置被 mock 的模块实现。

## 类：`MockPropertyContext`

<!-- YAML
added:
  - v24.3.0
  - v22.20.0
-->

`MockPropertyContext` 类用于检查或操纵通过 [`MockTracker`][] API 创建的属性 mock 的行为。

### `ctx.accesses`

* 类型：{Array}

一个 getter，返回用于跟踪被 mock 属性访问（get/set）的内部数组副本。数组中的每一项都是一个具有以下属性的对象：

* `type` {string} `'get'` 或 `'set'`，表示访问类型。
* `value` {any} 读取（对于 `'get'`）或写入（对于 `'set'`）的值。
* `stack` {Error} 一个 `Error` 对象，其堆栈可用于确定被 mock 函数的调用位置。

### `ctx.accessCount()`

* 返回：{integer} 属性被访问的次数（读取或写入）。

此函数返回属性被访问的次数。
此函数比检查 `ctx.accesses.length` 更高效，因为
`ctx.accesses` 是一个 getter，它会创建内部访问跟踪数组的副本。

### `ctx.mockImplementation(value)`

* `value` {any} 要设置为被 mock 属性值的新值。

此函数用于更改被 mock 属性 getter 返回的值。

### `ctx.mockImplementationOnce(value[, onAccess])`

* `value` {any} 用作 `onAccess` 指定调用编号的 mock 实现的值。
* `onAccess` {integer} 将使用 `value` 的调用编号。如果
  指定的调用已经发生，则会抛出异常。
  **默认值：** 下一次调用的编号。

此函数用于更改单次现有 mock 的行为。一旦发生 `onAccess` 调用，mock 将恢复为在未调用 `mockImplementationOnce()` 时本应使用的行为。

下面的示例使用 `t.mock.property()` 创建一个 mock 函数，调用该被 mock 属性，将下一次调用的 mock 实现更改为不同的值，然后恢复其先前行为。

```js
test('更改一次 mock 行为', (t) => {
  const obj = { foo: 1 };

  const prop = t.mock.property(obj, 'foo', 5);

  assert.strictEqual(obj.foo, 5);
  prop.mock.mockImplementationOnce(25);
  assert.strictEqual(obj.foo, 25);
  assert.strictEqual(obj.foo, 5);
});
```

#### 注意

为了与其余模拟 API 保持一致，此函数将属性的 get 和 set 都视为访问。如果在相同的访问索引处发生属性 set，那么“once”值会被 set 操作消费，并且被模拟的属性值将被更改为“once”值。如果你打算仅将“once”值用于 get 操作，这可能会导致意外行为。

### `ctx.resetAccesses()`

重置被模拟属性的访问历史。

### `ctx.restore()`

将被模拟属性实现重置为其原始行为。调用此函数后，mock 仍然可以继续使用。

## 类：`MockTracker`

<!-- YAML
added:
  - v19.1.0
  - v18.13.0
-->

`MockTracker` 类用于管理 mock 功能。test runner 模块提供一个顶层的 `mock` 导出，它是一个 `MockTracker` 实例。
每个测试也都有自己的 `MockTracker` 实例，可通过测试上下文的 `mock` 属性访问。

### `mock.fn([original[, implementation]][, options])`

<!-- YAML
added:
  - v19.1.0
  - v18.13.0
-->

* `original` {Function|AsyncFunction} 可选函数，用于在其基础上创建 mock。
  **默认值：** 一个空操作函数。
* `implementation` {Function|AsyncFunction} 可选函数，用作 `original` 的 mock 实现。这对于创建在指定次数内按一种方式运行，然后恢复为 `original` 行为的 mock 很有用。**默认值：** 由 `original` 指定的函数。
* `options` {Object} mock 函数的可选配置项。支持以下属性：
  * `times` {integer} mock 将使用 `implementation` 行为的次数。一旦 mock 函数被调用 `times` 次，它将自动恢复为 `original` 的行为。该值必须是正整数。**默认值：** `Infinity`。
* 返回：{Proxy} 被 mock 的函数。被 mock 的函数包含一个特殊的 `mock` 属性，它是 [`MockFunctionContext`][] 的一个实例，可用于检查和更改被 mock 函数的行为。

此函数用于创建 mock 函数。

下面的示例创建了一个在每次调用时都会递增计数器的 mock 函数。`times` 选项用于修改 mock 行为，使前两次调用每次将计数器增加 2 而不是 1。

```js
test('模拟一个计数函数', (t) => {
  let cnt = 0;

  function addOne() {
    cnt++;
    return cnt;
  }

  function addTwo() {
    cnt += 2;
    return cnt;
  }

  const fn = t.mock.fn(addOne, addTwo, { times: 2 });

  assert.strictEqual(fn(), 2);
  assert.strictEqual(fn(), 4);
  assert.strictEqual(fn(), 5);
  assert.strictEqual(fn(), 6);
});
```

### `mock.method()`

<!-- YAML
added:
  - v19.3.0
  - v18.13.0
-->

此函数是 [`MockTracker.method`][] 的语法糖，其中 `options.getter`
被设为 `true`。

### `mock.method(object, methodName[, implementation[, options]])`

<!-- YAML
added:
  - v19.1.0
  - v18.13.0
-->

* `object` {Object} 要对其方法进行 mock 的对象。
* `methodName` {string|symbol} `object` 上要 mock 的方法标识符。
  如果 `object[methodName]` 不是函数，则会抛出错误。
* `implementation` {Function|AsyncFunction} 可选函数，用作
  `object[methodName]` 的 mock 实现。**默认值：** `object[methodName]` 指定的原始方法。
* `options` {Object} mock 方法的可选配置项。支持以下属性：
  * `getter` {boolean} 如果为 `true`，`object[methodName]` 将被视为 getter。
    此选项不能与 `setter` 选项同时使用。**默认值：** false。
  * `setter` {boolean} 如果为 `true`，`object[methodName]` 将被视为 setter。
    此选项不能与 `getter` 选项同时使用。**默认值：** false。
  * `times` {integer} mock 将使用 `implementation` 行为的次数。一旦被 mock 的方法被调用 `times` 次，它将自动恢复为原始行为。该值必须是正整数。**默认值：** `Infinity`。
* 返回：{Proxy} 被 mock 的方法。被 mock 的方法包含一个特殊的
  `mock` 属性，它是 [`MockFunctionContext`][] 的一个实例，可用于检查和更改被 mock 方法的行为。

此函数用于在现有对象方法上创建 mock。下面的
示例演示如何在现有对象方法上创建 mock。

```js
test('监听一个对象方法', (t) => {
  const number = {
    value: 5,
    subtract(a) {
      return this.value - a;
    },
  };

  t.mock.method(number, 'subtract');
  assert.strictEqual(number.subtract.mock.callCount(), 0);
  assert.strictEqual(number.subtract(3), 2);
  assert.strictEqual(number.subtract.mock.callCount(), 1);

  const call = number.subtract.mock.calls[0];

  assert.deepStrictEqual(call.arguments, [3]);
  assert.strictEqual(call.result, 2);
  assert.strictEqual(call.error, undefined);
  assert.strictEqual(call.target, undefined);
  assert.strictEqual(call.this, number);
});
```

### `mock.module(specifier[, options])`

<!-- YAML
added:
  - v22.3.0
  - v20.18.0
changes:
  - version:
    - v24.0.0
    - v22.17.0
    pr-url: https://github.com/nodejs/node/pull/58007
    description: 支持 JSON 模块。
-->

> 稳定性：1.0 - 早期开发阶段

* `specifier` {string|URL} 标识要模拟的模块的字符串。
* `options` {Object} mock 模块的可选配置项。支持以下属性：
  * `cache` {boolean} 如果为 `false`，每次调用 `require()` 或 `import()` 都会生成一个新的模拟模块。如果为 `true`，后续调用将返回相同的模块 mock，并且该 mock 模块将被插入 CommonJS 缓存。
    **默认值：** false。
  * `exports` {Object} 可选的 mock 导出。如果提供了 `default` 属性，它将被用作 mock 模块的默认导出。其他所有自有可枚举属性都作为具名导出使用。
    **此选项不能与 `defaultExport` 或 `namedExports` 一起使用。**
    * 如果 mock 是 CommonJS 或内置模块，则 `exports.default` 用作 `module.exports` 的值。
    * 如果对 CommonJS 或内置模块的 mock 未提供 `exports.default`，则 `module.exports` 默认为空对象。
    * 如果提供了具名导出且默认导出不是对象，那么当作为 CommonJS 或内置模块使用时，mock 将抛出异常。
  * `defaultExport` {any} 可选值，用作 mock 模块的默认
    导出。如果未提供该值，ESM mock 不包含默认导出。如果 mock 是 CommonJS 或内置模块，则此设置将用作 `module.exports` 的值。如果未提供该值，CJS 和内置
    mock 将使用空对象作为 `module.exports` 的值。
    **此选项不能与 `options.exports` 一起使用。**
    此选项已弃用，并将在未来版本中移除。
    请改用 `options.exports.default`。
  * `namedExports` {Object} 可选对象，其键和值用于
    为 mock 模块创建具名导出。如果 mock 是 CommonJS 或
    内置模块，这些值会被复制到 `module.exports` 上。因此，如果
    mock 是通过具名导出和非对象默认导出创建的，
    当作为 CJS 或内置模块使用时，mock 将抛出异常。
    **此选项不能与 `options.exports` 一起使用。**
    此选项已弃用，并将在未来版本中移除。
    请改用 `options.exports`。
* 返回：{MockModuleContext} 可用于操纵该 mock 的对象。

此函数用于模拟 ECMAScript 模块、CommonJS 模块、JSON 模块和
Node.js 内置模块的导出。在 mock 之前对原始模块的任何引用都不会受到影响。要
启用模块 mock，Node.js 必须使用 [`--experimental-test-module-mocks`][] 命令行标志运行。

**注意**：使用 `module.registerHooks()` 注册的[模块自定义钩子][module customization hooks]会影响传给 `mock.module` 的 `specifier` 的解析。

下面的示例演示如何为模块创建 mock。

```js
test('模拟内置模块在两种模块系统中的行为', async (t) => {
  // 为 'node:readline' 创建一个 mock，并带有一个名为 'foo' 的具名导出，
  // 该导出在原始 'node:readline' 模块中不存在。
  const mock = t.mock.module('node:readline', {
    exports: { foo: () => 42 },
  });

  let esmImpl = await import('node:readline');
  let cjsImpl = require('node:readline');

  // cursorTo() 是原始 'node:readline' 模块的一个导出。
  assert.strictEqual(esmImpl.cursorTo, undefined);
  assert.strictEqual(cjsImpl.cursorTo, undefined);
  assert.strictEqual(esmImpl.foo(), 42);
  assert.strictEqual(cjsImpl.foo(), 42);

  mock.restore();

  // mock 已恢复，因此我们会拿回原始内置模块。
  esmImpl = await import('node:readline');
  cjsImpl = require('node:readline');

  assert.strictEqual(typeof esmImpl.cursorTo, 'function');
  assert.strictEqual(typeof cjsImpl.cursorTo, 'function');
  assert.strictEqual(esmImpl.foo, undefined);
  assert.strictEqual(cjsImpl.foo, undefined);
});
```

### `mock.property(object, propertyName[, value])`

<!-- YAML
added:
  - v24.3.0
  - v22.20.0
-->

* `object` {Object} 要对其值进行 mock 的对象。
* `propertyName` {string|symbol} `object` 上要 mock 的属性标识符。
* `value` {any} 可选值，用作 `object[propertyName]` 的 mock 值。
  **默认值：** 原始属性值。
* 返回：{Proxy} 被 mock 对象的代理。被 mock 对象包含一个
  特殊的 `mock` 属性，它是 [`MockPropertyContext`][] 的一个实例，并且
  可用于检查和更改被 mock 属性的行为。

在对象上的某个属性值创建 mock。这使你可以跟踪并控制对特定属性的访问，
包括它被读取（getter）或写入（setter）的次数，并在 mock 后恢复原始值。

```js
test('模拟一个属性值', (t) => {
  const obj = { foo: 42 };
  const prop = t.mock.property(obj, 'foo', 100);

  assert.strictEqual(obj.foo, 100);
  assert.strictEqual(prop.mock.accessCount(), 1);
  assert.strictEqual(prop.mock.accesses[0].type, 'get');
  assert.strictEqual(prop.mock.accesses[0].value, 100);

  obj.foo = 200;
  assert.strictEqual(prop.mock.accessCount(), 2);
  assert.strictEqual(prop.mock.accesses[1].type, 'set');
  assert.strictEqual(prop.mock.accesses[1].value, 200);

  prop.mock.restore();
  assert.strictEqual(obj.foo, 42);
});
```

### `mock.reset()`

<!-- YAML
added:
  - v19.1.0
  - v18.13.0
-->

此函数会恢复此前由此 `MockTracker` 创建的所有 mock 的默认行为，并将这些 mock 与
`MockTracker` 实例解除关联。一旦解除关联，这些 mock 仍然可以使用，但
`MockTracker` 实例将无法再重置它们的行为或
以其他方式与它们交互。

每个测试完成后，都会在测试上下文的 `MockTracker` 上调用此函数。如果大量使用全局 `MockTracker`，建议手动调用此函数。

### `mock.restoreAll()`

<!-- YAML
added:
  - v19.1.0
  - v18.13.0
-->

此函数会恢复此前由此 `MockTracker` 创建的所有 mock 的默认行为。与 `mock.reset()` 不同，`mock.restoreAll()` 不会
将这些 mock 与 `MockTracker` 实例解除关联。

### `mock.setter(object, methodName[, implementation][, options])`

<!-- YAML
added:
  - v19.3.0
  - v18.13.0
-->

此函数是 [`MockTracker.method`][] 的语法糖，其中 `options.setter`
被设为 `true`。

## 类：`MockTimers`

<!-- YAML
added:
  - v20.4.0
  - v18.19.0
changes:
  - version: v23.1.0
    pr-url: https://github.com/nodejs/node/pull/55398
    description: 模拟定时器现已稳定。
-->

模拟定时器是软件测试中常用的一种技术，用于模拟和控制定时器（例如 `setInterval` 和 `setTimeout`）的行为，而无需实际等待指定的时间间隔。

MockTimers 也可以模拟 `Date` 对象。

[`MockTracker`][] 提供一个顶层的 `timers` 导出，它是一个 `MockTimers` 实例。

### `timers.enable([enableOptions])`

<!-- YAML
added:
  - v20.4.0
  - v18.19.0
changes:
  - version:
    - v21.2.0
    - v20.11.0
    pr-url: https://github.com/nodejs/node/pull/48638
    description: "已将参数更新为包含可用 API 和默认初始纪元的选项对象。"
-->

为指定的计时器启用计时器模拟。

* `enableOptions` {Object} 用于启用计时器模拟的可选配置。支持以下属性：
  * `apis` {Array} 包含要模拟的计时器的可选数组。
    当前支持的计时器值为 `'setInterval'`、`'setTimeout'`、`'setImmediate'`
    和 `'Date'`。**默认值：** `['setInterval', 'setTimeout', 'setImmediate', 'Date']`。
    如果未提供数组，则默认模拟所有与时间相关的 API（`'setInterval'`、`'clearInterval'`、
    `'setTimeout'`、`'clearTimeout'`、`'setImmediate'`、`'clearImmediate'` 和
    `'Date'`）。
  * `now` {number | Date} 表示初始时间的可选数字或 Date 对象，单位为毫秒，用于设置 `Date.now()` 的值。**默认值：** `0`。

**注意：** 为特定计时器启用模拟时，其关联的清除函数也会被隐式模拟。

**注意：** 模拟 `Date` 会影响模拟计时器的行为，因为它们使用相同的内部时钟。

不设置初始时间的使用示例：

```mjs
import { mock } from 'node:test';
mock.timers.enable({ apis: ['setInterval'] });
```

```cjs
const { mock } = require('node:test');
mock.timers.enable({ apis: ['setInterval'] });
```

上面的示例启用了对 `setInterval` 计时器的模拟，并隐式模拟了 `clearInterval` 函数。来自 [node:timers](./timers.md)、[node:timers/promises](./timers.md#timers-promises-api) 和
`globalThis` 的 `setInterval` 和 `clearInterval` 函数将被模拟。

设置初始时间的使用示例：

```mjs
import { mock } from 'node:test';
mock.timers.enable({ apis: ['Date'], now: 1000 });
```

```cjs
const { mock } = require('node:test');
mock.timers.enable({ apis: ['Date'], now: 1000 });
```

使用初始 Date 对象的示例：

```mjs
import { mock } from 'node:test';
mock.timers.enable({ apis: ['Date'], now: new Date() });
```

```cjs
const { mock } = require('node:test');
mock.timers.enable({ apis: ['Date'], now: new Date() });
```

或者，如果调用不带参数的 `mock.timers.enable()`：

所有计时器（`'setInterval'`、`'clearInterval'`、`'setTimeout'`、`'clearTimeout'`、
`'setImmediate'` 和 `'clearImmediate'`）都将被模拟。来自 `node:timers`、`node:timers/promises` 和
`globalThis` 的 `setInterval`、`clearInterval`、`setTimeout`、`clearTimeout`、`setImmediate` 和
`clearImmediate` 函数将被模拟。全局 `Date` 对象也将被模拟。

### `timers.reset()`

<!-- YAML
added:
  - v20.4.0
  - v18.19.0
-->

此函数会恢复此前由该 `MockTimers` 实例创建的所有 mock 的默认行为，并解除这些 mock 与 `MockTracker` 实例之间的关联。

**注意：** 每个测试完成后，都会在测试上下文的 `MockTracker` 上调用此函数。

```mjs
import { mock } from 'node:test';
mock.timers.reset();
```

```cjs
const { mock } = require('node:test');
mock.timers.reset();
```

### `timers[Symbol.dispose]()`

调用 `timers.reset()`。

### `timers.tick([milliseconds])`

<!-- YAML
added:
  - v20.4.0
  - v18.19.0
-->

推进所有已模拟定时器的时间。

* `milliseconds` {number} 要推进的时间量，单位为毫秒。**默认值：** `1`。

**注意：** 这与 Node.js 中 `setTimeout` 的行为不同，后者只接受正数。在 Node.js 中，带负数的 `setTimeout` 仅出于 Web 兼容性原因而被支持。

下面的示例会模拟一个 `setTimeout` 函数，
并通过使用 `.tick` 推进时间来触发所有待处理的定时器。

```mjs
import assert from 'node:assert';
import { test } from 'node:test';

test('mocks setTimeout to be executed synchronously without having to actually wait for it', (context) => {
  const fn = context.mock.fn();

  context.mock.timers.enable({ apis: ['setTimeout'] });

  setTimeout(fn, 9999);

  assert.strictEqual(fn.mock.callCount(), 0);

  // 推进时间
  context.mock.timers.tick(9999);

  assert.strictEqual(fn.mock.callCount(), 1);
});
```

```cjs
const assert = require('node:assert');
const { test } = require('node:test');

test('mocks setTimeout to be executed synchronously without having to actually wait for it', (context) => {
  const fn = context.mock.fn();
  context.mock.timers.enable({ apis: ['setTimeout'] });

  setTimeout(fn, 9999);
  assert.strictEqual(fn.mock.callCount(), 0);

  // 推进时间
  context.mock.timers.tick(9999);

  assert.strictEqual(fn.mock.callCount(), 1);
});
```

此外，`.tick` 可以多次调用

```mjs
import assert from 'node:assert';
import { test } from 'node:test';

test('mocks setTimeout to be executed synchronously without having to actually wait for it', (context) => {
  const fn = context.mock.fn();
  context.mock.timers.enable({ apis: ['setTimeout'] });
  const nineSecs = 9000;
  setTimeout(fn, nineSecs);

  const threeSeconds = 3000;
  context.mock.timers.tick(threeSeconds);
  context.mock.timers.tick(threeSeconds);
  context.mock.timers.tick(threeSeconds);

  assert.strictEqual(fn.mock.callCount(), 1);
});
```

```cjs
const assert = require('node:assert');
const { test } = require('node:test');

test('mocks setTimeout to be executed synchronously without having to actually wait for it', (context) => {
  const fn = context.mock.fn();
  context.mock.timers.enable({ apis: ['setTimeout'] });
  const nineSecs = 9000;
  setTimeout(fn, nineSecs);

  const threeSeconds = 3000;
  context.mock.timers.tick(threeSeconds);
  context.mock.timers.tick(threeSeconds);
  context.mock.timers.tick(threeSeconds);

  assert.strictEqual(fn.mock.callCount(), 1);
});
```

如果在启用模拟时也将 `Date` 设置为被模拟，那么使用 `.tick` 推进时间时，也会推进之后创建的任何 `Date` 对象的时间。

```mjs
import assert from 'node:assert';
import { test } from 'node:test';

test('mocks setTimeout to be executed synchronously without having to actually wait for it', (context) => {
  const fn = context.mock.fn();

  context.mock.timers.enable({ apis: ['setTimeout', 'Date'] });
  setTimeout(fn, 9999);

  assert.strictEqual(fn.mock.callCount(), 0);
  assert.strictEqual(Date.now(), 0);

  // 推进时间
  context.mock.timers.tick(9999);
  assert.strictEqual(fn.mock.callCount(), 1);
  assert.strictEqual(Date.now(), 9999);
});
```

```cjs
const assert = require('node:assert');
const { test } = require('node:test');

test('mocks setTimeout to be executed synchronously without having to actually wait for it', (context) => {
  const fn = context.mock.fn();
  context.mock.timers.enable({ apis: ['setTimeout', 'Date'] });

  setTimeout(fn, 9999);
  assert.strictEqual(fn.mock.callCount(), 0);
  assert.strictEqual(Date.now(), 0);

  // 推进时间
  context.mock.timers.tick(9999);
  assert.strictEqual(fn.mock.callCount(), 1);
  assert.strictEqual(Date.now(), 9999);
});
```

#### 使用清除函数

如前所述，来自定时器的所有清除函数（`clearTimeout`、`clearInterval` 和
`clearImmediate`）都会被隐式模拟。请看下面使用 `setTimeout` 的示例：

```mjs
import assert from 'node:assert';
import { test } from 'node:test';

test('mocks setTimeout to be executed synchronously without having to actually wait for it', (context) => {
  const fn = context.mock.fn();

  // 可选地选择要模拟的内容
  context.mock.timers.enable({ apis: ['setTimeout'] });
  const id = setTimeout(fn, 9999);

  // 也会被隐式模拟
  clearTimeout(id);
  context.mock.timers.tick(9999);

  // 因为那个 setTimeout 已被清除，所以 mock 函数永远不会被调用
  assert.strictEqual(fn.mock.callCount(), 0);
});
```

```cjs
const assert = require('node:assert');
const { test } = require('node:test');

test('mocks setTimeout to be executed synchronously without having to actually wait for it', (context) => {
  const fn = context.mock.fn();

  // 可选地选择要模拟的内容
  context.mock.timers.enable({ apis: ['setTimeout'] });
  const id = setTimeout(fn, 9999);

  // 也会被隐式模拟
  clearTimeout(id);
  context.mock.timers.tick(9999);

  // 因为那个 setTimeout 已被清除，所以 mock 函数永远不会被调用
  assert.strictEqual(fn.mock.callCount(), 0);
});
```

#### 使用 Node.js 定时器模块

启用定时器模拟后，[node:timers](./timers.md)、
[node:timers/promises](./timers.md#timers-promises-api) 模块，
以及 Node.js 全局上下文中的定时器都会被启用：

**注意：** 该 API 目前不支持类似
`import { setTimeout } from 'node:timers'` 这样的解构导入函数。

```mjs
import assert from 'node:assert';
import { test } from 'node:test';
import nodeTimers from 'node:timers';
import nodeTimersPromises from 'node:timers/promises';

test('mocks setTimeout to be executed synchronously without having to actually wait for it', async (context) => {
  const globalTimeoutObjectSpy = context.mock.fn();
  const nodeTimerSpy = context.mock.fn();
  const nodeTimerPromiseSpy = context.mock.fn();

  // 可选地选择要模拟的内容
  context.mock.timers.enable({ apis: ['setTimeout'] });
  setTimeout(globalTimeoutObjectSpy, 9999);
  nodeTimers.setTimeout(nodeTimerSpy, 9999);

  const promise = nodeTimersPromises.setTimeout(9999).then(nodeTimerPromiseSpy);

  // 推进时间
  context.mock.timers.tick(9999);
  assert.strictEqual(globalTimeoutObjectSpy.mock.callCount(), 1);
  assert.strictEqual(nodeTimerSpy.mock.callCount(), 1);
  await promise;
  assert.strictEqual(nodeTimerPromiseSpy.mock.callCount(), 1);
});
```

```cjs
const assert = require('node:assert');
const { test } = require('node:test');
const nodeTimers = require('node:timers');
const nodeTimersPromises = require('node:timers/promises');

test('mocks setTimeout to be executed synchronously without having to actually wait for it', async (context) => {
  const globalTimeoutObjectSpy = context.mock.fn();
  const nodeTimerSpy = context.mock.fn();
  const nodeTimerPromiseSpy = context.mock.fn();

  // 可选地选择要模拟的内容
  context.mock.timers.enable({ apis: ['setTimeout'] });
  setTimeout(globalTimeoutObjectSpy, 9999);
  nodeTimers.setTimeout(nodeTimerSpy, 9999);

  const promise = nodeTimersPromises.setTimeout(9999).then(nodeTimerPromiseSpy);

  // 推进时间
  context.mock.timers.tick(9999);
  assert.strictEqual(globalTimeoutObjectSpy.mock.callCount(), 1);
  assert.strictEqual(nodeTimerSpy.mock.callCount(), 1);
  await promise;
  assert.strictEqual(nodeTimerPromiseSpy.mock.callCount(), 1);
});
```

在 Node.js 中，[node:timers/promises](./timers.md#timers-promises-api) 中的 `setInterval`
是一个 `AsyncGenerator`，此 API 也支持它：

```mjs
import assert from 'node:assert';
import { test } from 'node:test';
import nodeTimersPromises from 'node:timers/promises';
test('should tick five times testing a real use case', async (context) => {
  context.mock.timers.enable({ apis: ['setInterval'] });

  const expectedIterations = 3;
  const interval = 1000;
  const startedAt = Date.now();
  async function run() {
    const times = [];
    for await (const time of nodeTimersPromises.setInterval(interval, startedAt)) {
      times.push(time);
      if (times.length === expectedIterations) break;
    }
    return times;
  }

  const r = run();
  context.mock.timers.tick(interval);
  context.mock.timers.tick(interval);
  context.mock.timers.tick(interval);

  const timeResults = await r;
  assert.strictEqual(timeResults.length, expectedIterations);
  for (let it = 1; it < expectedIterations; it++) {
    assert.strictEqual(timeResults[it - 1], startedAt + (interval * it));
  }
});
```

```cjs
const assert = require('node:assert');
const { test } = require('node:test');
const nodeTimersPromises = require('node:timers/promises');
test('should tick five times testing a real use case', async (context) => {
  context.mock.timers.enable({ apis: ['setInterval'] });

  const expectedIterations = 3;
  const interval = 1000;
  const startedAt = Date.now();
  async function run() {
    const times = [];
    for await (const time of nodeTimersPromises.setInterval(interval, startedAt)) {
      times.push(time);
      if (times.length === expectedIterations) break;
    }
    return times;
  }

  const r = run();
  context.mock.timers.tick(interval);
  context.mock.timers.tick(interval);
  context.mock.timers.tick(interval);

  const timeResults = await r;
  assert.strictEqual(timeResults.length, expectedIterations);
  for (let it = 1; it < expectedIterations; it++) {
    assert.strictEqual(timeResults[it - 1], startedAt + (interval * it));
  }
});
```

### `timers.runAll()`

<!-- YAML
added:
  - v20.4.0
  - v18.19.0
-->

立即触发所有待处理的 mock 定时器。如果 `Date` 对象也被模拟，它还会将 `Date` 对象推进到最远的定时器时间。

下面的示例会立即触发所有待处理的定时器，
从而使它们无需延迟即可执行。

```mjs
import assert from 'node:assert';
import { test } from 'node:test';

test('runAll functions following the given order', (context) => {
  context.mock.timers.enable({ apis: ['setTimeout', 'Date'] });
  const results = [];
  setTimeout(() => results.push(1), 9999);

  // 请注意，如果两个定时器具有相同的超时时间，
  // 其执行顺序是有保证的
  setTimeout(() => results.push(3), 8888);
  setTimeout(() => results.push(2), 8888);

  assert.deepStrictEqual(results, []);

  context.mock.timers.runAll();
  assert.deepStrictEqual(results, [3, 2, 1]);
  // Date 对象也会被推进到最远的定时器时间
  assert.strictEqual(Date.now(), 9999);
});
```

```cjs
const assert = require('node:assert');
const { test } = require('node:test');

test('runAll functions following the given order', (context) => {
  context.mock.timers.enable({ apis: ['setTimeout', 'Date'] });
  const results = [];
  setTimeout(() => results.push(1), 9999);

  // 请注意，如果两个定时器具有相同的超时时间，
  // 其执行顺序是有保证的
  setTimeout(() => results.push(3), 8888);
  setTimeout(() => results.push(2), 8888);

  assert.deepStrictEqual(results, []);

  context.mock.timers.runAll();
  assert.deepStrictEqual(results, [3, 2, 1]);
  // Date 对象也会被推进到最远的定时器时间
  assert.strictEqual(Date.now(), 9999);
});
```

**注意：** `runAll()` 函数专门用于在定时器模拟上下文中触发定时器。
它对真实系统时钟或模拟环境之外的实际定时器没有任何影响。

### `timers.setTime(milliseconds)`

<!-- YAML
added:
  - v21.2.0
  - v20.11.0
-->

设置当前 Unix 时间戳，它将作为任何被模拟的 `Date` 对象的参考时间。

```mjs
import assert from 'node:assert';
import { test } from 'node:test';

test('runAll functions following the given order', (context) => {
  const now = Date.now();
  const setTime = 1000;
  // Date.now 未被模拟
  assert.deepStrictEqual(Date.now(), now);

  context.mock.timers.enable({ apis: ['Date'] });
  context.mock.timers.setTime(setTime);
  // Date.now 现在是 1000
  assert.strictEqual(Date.now(), setTime);
});
```

```cjs
const assert = require('node:assert');
const { test } = require('node:test');

test('setTime replaces current time', (context) => {
  const now = Date.now();
  const setTime = 1000;
  // Date.now 未被模拟
  assert.deepStrictEqual(Date.now(), now);

  context.mock.timers.enable({ apis: ['Date'] });
  context.mock.timers.setTime(setTime);
  // Date.now 现在是 1000
  assert.strictEqual(Date.now(), setTime);
});
```

#### Date 与定时器协同工作

Date 和定时器对象是相互依赖的。如果你使用 `setTime()` 将当前时间传递给一个被模拟的 `Date` 对象，那么使用 `setTimeout` 和 `setInterval` 设置的定时器将**不会**受到影响。

但是，`tick` 方法**会**推进被模拟的 `Date` 对象。

```mjs
import assert from 'node:assert';
import { test } from 'node:test';

test('runAll functions following the given order', (context) => {
  context.mock.timers.enable({ apis: ['setTimeout', 'Date'] });
  const results = [];
  setTimeout(() => results.push(1), 9999);

  assert.deepStrictEqual(results, []);
  context.mock.timers.setTime(12000);
  assert.deepStrictEqual(results, []);
  // Date 已推进，但定时器并未移动
  assert.strictEqual(Date.now(), 12000);
});
```

```cjs
const assert = require('node:assert');
const { test } = require('node:test');

test('runAll functions following the given order', (context) => {
  context.mock.timers.enable({ apis: ['setTimeout', 'Date'] });
  const results = [];
  setTimeout(() => results.push(1), 9999);

  assert.deepStrictEqual(results, []);
  context.mock.timers.setTime(12000);
  assert.deepStrictEqual(results, []);
  // Date 已推进，但定时器并未移动
  assert.strictEqual(Date.now(), 12000);
});
```

## 类：`TestsStream`

<!-- YAML
added:
  - v18.9.0
  - v16.19.0
changes:
  - version: v27.0.0-alpha.0.5.0
    pr-url: https://github.com/nodejs/node/pull/68082
    description: Added the experimental `repetition` property to events of repeated test executions.
  - version:
     - v26.6.0
     - v24.20.0
    pr-url: https://github.com/nodejs/node/pull/64309
    description: Added `entryFile` to events forwarded from child processes
                 when tests run with process isolation.
  - version:
     - v26.3.0
     - v24.19.0
    pr-url: https://github.com/nodejs/node/pull/63435
    description: Added `parentId` to test events that carry a `testId`.
  - version:
    - v20.0.0
    - v19.9.0
    - v18.17.0
    pr-url: https://github.com/nodejs/node/pull/47094
    description: added type to test:pass and test:fail events for when the test is a suite.
-->

* 继承自 {Readable}

成功调用 [`run()`][] 方法将返回一个新的 {TestsStream} 对象，流式传输一系列代表测试执行的事件。
`TestsStream` 将按测试定义的顺序发出事件。

某些事件保证按测试定义的顺序发出，而其他事件则按测试执行的顺序发出。

下表按作用域总结了所有事件。

测试作用域事件会在每个测试或套件中发出一次。它们中的大多数成对出现：一个按声明顺序的事件，会被缓冲，以便事件按测试定义的顺序发出；以及一个或多个对应的按执行顺序的事件，会在测试执行时立即发出。

| 声明顺序（缓冲）           | 执行顺序（立即）                                  |
| ------------------------------ | ----------------------------------------------------- |
| [`'test:start'`][]         | [`'test:enqueue'`][] 后跟 [`'test:dequeue'`][]    |
| [`'test:pass'`][]          | [`'test:complete'`][]（`details.passed` 为 `true`） |
| [`'test:fail'`][]          | [`'test:complete'`][]（`details.passed` 为 `false`） |
| [`'test:plan'`][]              |                                                       |
| [`'test:diagnostic'`][]        |                                                       |
|                                | [`'test:log'`][]                                      |

[`'test:log'`][] 特意只按执行顺序发出：它是 [`'test:diagnostic'`][] 的缓冲报告的实时对应项。

文件作用域和全局事件总是会立即按执行顺序发出。

文件作用域事件会在每个测试文件中发出一次：

| 事件                 | 说明                                           |
| -------------------- | ---------------------------------------------- |
| [`'test:stderr'`][]  | 仅在传入 `--test` 标志时发出。                |
| [`'test:stdout'`][]  | 仅在传入 `--test` 标志时发出。                |
| [`'test:summary'`][] | 每个文件一次，仅在使用进程隔离时发出。         |

全局事件会在每次测试运行中发出一次：

| 事件                       | 说明                               |
| ---------------------------- | ------------------------------------ |
| [`'test:summary'`][]       | 最终的累计摘要。                   |
| [`'test:coverage'`][]      | 仅在启用代码覆盖率时。             |
| [`'test:interrupted'`][]    | 仅在运行接收到 `SIGINT` 时。       |
| [`'test:watch:drained'`][]  | 仅限监视模式。                     |
| [`'test:watch:restarted'`][] | 仅限监视模式。                    |

根测试也会在运行结束时发出 [`'test:plan'`][] 和 [`'test:diagnostic'`][] 事件，报告整次运行的汇总数据。此类 [`'test:diagnostic'`][] 事件的 `kind` 属性为 `'summary'`。

### 事件生命周期

上面的表格对事件进行了分组；下图则将它们放置在时间线上。声明顺序事件构成主干线，并经过缓冲，以便报告器看到它们时与源代码中的顺序一致；而每个执行顺序的对应事件都会在实际工作发生时立即发出。特别是，[`'test:start'`][] 标记测试开始_报告_自身及其子测试状态的时刻，而不是其主体开始执行的时刻；主体开始执行的时刻是 [`'test:dequeue'`][]。

```text
                     node:test reporter event lifecycle
   main spine = DECLARATION order (buffered; matches source order)
   right side = EXECUTION order (emitted immediately); ◄ marks each twin

  LEAF TEST
  ─────────
   ┌──────────────┐                   test:enqueue
   │ test:start   │ ◄──── twins ────  (queued for execution;
   └──────────────┘                    type: 'suite' | 'test')
        │  begins REPORTING           test:dequeue
        │  (not the start of          (about to run; emitted right
        │   the test body)             before the test body runs)
        │
        │     [ between the twins, on the execution timeline, the test
        │       body runs: context.log() emits test:log live, and
        │       test:stdout / test:stderr stream with --test ]
        │
        ▼
   ┌───────────────────────┐
   │ test:pass │ test:fail │ ◄──── twin ────  test:complete
   └───────────────────────┘   result         (details.passed says which)
        │
        ▼
   test:diagnostic    the test's own context.diagnostic() messages,
                      buffered while it runs, flushed after its result


  SUITE / PARENT TEST   (each subtest is the whole LEAF flow above)
  ───────────────────
   test:start ─► [ full flow of each subtest ... ] ─►
        test:plan (count = subtests) ─► test:pass │ test:fail ─►
        test:diagnostic


  RUN-LEVEL FINALE   (root, after all top-level tests)
  ────────────────
   test:plan         top-level count
        │
        ▼
   test:diagnostic   x N   tests, suites, pass, fail, cancelled,
        │                  skipped, todo, duration_ms (+ coverage errors)
        ▼
   test:coverage     only if coverage is enabled
        │
        ▼
   test:summary  ─►  stream ends


  INTERRUPTION   (SIGINT, e.g. Ctrl+C, while tests are still running)
  ────────────
   test:interrupted   the innermost tests still running at that moment
        │             (not emitted if none were running)
        ▼
   the run exits immediately — the buffered spine never flushes, so
   neither the finale above nor those tests' own results are emitted
```

### 事件：`'test:coverage'`

* `data` {Object}
  * `summary` {Object} 一个包含覆盖率报告的对象。
    * `files` {Array} 一个包含各个文件覆盖率报告的数组。每个报告都是一个具有以下架构的对象：
      * `path` {string} 文件的绝对路径。
      * `totalLineCount` {number} 总行数。
      * `totalBranchCount` {number} 总分支数。
      * `totalFunctionCount` {number} 总函数数。
      * `coveredLineCount` {number} 已覆盖的行数。
      * `coveredBranchCount` {number} 已覆盖的分支数。
      * `coveredFunctionCount` {number} 已覆盖的函数数。
      * `coveredLinePercent` {number} 已覆盖行的百分比。
      * `coveredBranchPercent` {number} 已覆盖分支的百分比。
      * `coveredFunctionPercent` {number} 已覆盖函数的百分比。
      * `functions` {Array} 一个代表函数覆盖率的函数数组。
        * `name` {string} 函数名称。
        * `line` {number} 函数定义所在的行号。
        * `count` {number} 函数被调用的次数。
      * `branches` {Array} 一个代表分支覆盖率的分支数组。
        * `line` {number} 分支定义所在的行号。
        * `count` {number} 分支被采用的次数。
      * `lines` {Array} 一个代表行号及其被覆盖次数的行数组。
        * `line` {number} 行号。
        * `count` {number} 该行被覆盖的次数。
    * `thresholds` {Object} 一个包含每种覆盖率类型是否达到阈值的对象。
      * `function` {number} 函数覆盖率阈值。
      * `branch` {number} 分支覆盖率阈值。
      * `line` {number} 行覆盖率阈值。
    * `totals` {Object} 一个包含所有文件覆盖率摘要的对象。
      * `totalLineCount` {number} 总行数。
      * `totalBranchCount` {number} 总分支数。
      * `totalFunctionCount` {number} 总函数数。
      * `coveredLineCount` {number} 已覆盖的行数。
      * `coveredBranchCount` {number} 已覆盖的分支数。
      * `coveredFunctionCount` {number} 已覆盖的函数数。
      * `coveredLinePercent` {number} 已覆盖行的百分比。
      * `coveredBranchPercent` {number} 已覆盖分支的百分比。
      * `coveredFunctionPercent` {number} 已覆盖函数的百分比。
    * `workingDirectory` {string} 开始代码覆盖率时的工作目录。如果测试更改了 Node.js 进程的工作目录，这对于显示相对路径名很有用。
  * `nesting` {number} 测试的嵌套级别。

当启用代码覆盖率且所有测试完成后发出。

### 事件：`'test:complete'`

* `data` {Object}
  * `column` {number|undefined} 定义测试所在的列号，如果测试是通过 REPL 运行的，则为 `undefined`。
  * `details` {Object} 额外的执行元数据。
    * `passed` {boolean} 测试是否通过。
    * `duration_ms` {number} 测试持续时间，单位为毫秒。
    * `error` {Error|undefined} 如果测试未通过，则为一个封装了测试抛出错误的错误对象。
      * `cause` {Error} 测试实际抛出的错误。
    * `type` {string|undefined} 测试的类型，用于表示这是否是一个测试套件。
  * `entryFile` {string|undefined} 作为触发此事件的子进程入口点执行的测试文件路径。
    仅在测试使用进程隔离运行时存在。当测试定义在由入口文件导入的模块中时，可能与 `file` 不同。
  * `file` {string|undefined} 测试文件的路径，如果测试是通过 REPL 运行的，则为 `undefined`。
  * `line` {number|undefined} 定义测试所在的行号，如果测试是通过 REPL 运行的，则为 `undefined`。
  * `name` {string} 测试名称。
  * `nesting` {number} 测试的嵌套层级。
  * `parentId` {number|undefined} 包含该测试的 `testId`，顶层测试则为 `undefined`。用于在同一嵌套层级的并发兄弟测试交错执行时，让自定义报告器跟踪继承关系。
  * `repetition` {Object|undefined} 仅当测试是次数大于 `1` 的[重复测试][repeating tests]的一轮执行时提供。此属性为实验性。
    * `groupId` {number} 组内首次执行的 `testId`。同一声明在同一父项下的每轮执行共用该值。与 `testId` 一样，这个值仅在测试文件所在的进程中唯一。
    * `index` {number} 本轮执行的索引，从 0 开始。
    * `count` {number} 组内总执行次数。
  * `tags` {string\[]} 测试及其祖先套件上声明的、已展平并转为小写的标签，按声明顺序排列。未标记的测试为空。
    参见 [Test tags][]。
  * `testId` {number} 此测试实例的数字标识符，在测试文件的进程内唯一。
    在同一测试实例的所有事件中保持一致，便于自定义报告器可靠关联。
  * `testNumber` {number} 测试的序号。
  * `todo` {string|boolean|undefined} 当调用 [`context.todo`][] 时存在。
  * `skip` {string|boolean|undefined} 当调用 [`context.skip`][] 时存在。

当测试完成执行时发出。
此事件的发出顺序与测试定义的顺序不一致。
对应的声明顺序事件是 `'test:pass'` 和 `'test:fail'`。

### 事件：`'test:dequeue'`

* `data` {Object}
  * `column` {number|undefined} 定义测试的列号；如果测试是通过 REPL 运行的，则为 `undefined`。
  * `entryFile` {string|undefined} 作为触发此事件的子进程入口点而执行的测试文件路径。仅在测试使用进程隔离运行时存在。当测试定义在由入口文件导入的模块中时，可能与 `file` 不同。
  * `file` {string|undefined} 测试文件路径；如果测试是通过 REPL 运行的，则为 `undefined`。
  * `line` {number|undefined} 定义测试所在的行号；如果测试是通过 REPL 运行的，则为 `undefined`。
  * `name` {string} 测试名称。
  * `nesting` {number} 测试的嵌套层级。
  * `parentId` {number|undefined} 所包含测试的 `testId`；顶层测试为 `undefined`。用于在同一嵌套层级的并发同级测试交错执行时，让自定义报告器跟踪继承关系。
  * `repetition` {Object|undefined} 仅当测试是次数大于 `1` 的[重复测试][repeating tests]的一轮执行时提供。此属性为实验性。
    * `groupId` {number} 组内首次执行的 `testId`。同一声明在同一父项下的每轮执行共用该值。与 `testId` 一样，这个值仅在测试文件所在的进程中唯一。
    * `index` {number} 本轮执行的索引，从 0 开始。
    * `count` {number} 组内总执行次数。
  * `tags` {string\[]} 在测试及其祖先套件上声明的、展开后并小写化的标签，按声明顺序排列。未标记的测试为空。参见 [Test tags][]。
  * `testId` {number} 此测试实例的数字标识符，在测试文件的进程内唯一。对于同一测试实例，在所有事件中保持一致，使自定义报告器能够可靠地关联。
  * `type` {string} 测试类型。可以是 `'suite'` 或 `'test'`。

当测试出队时发出，即在执行之前。
此事件不保证按测试定义的顺序发出。对应的声明顺序事件是 `'test:start'`。

### 事件：`'test:diagnostic'`

* `data` {Object}
  * `column` {number|undefined} 定义测试的列号，或者如果测试是通过 REPL 运行的，则为 `undefined`。
  * `entryFile` {string|undefined} 作为触发此事件的子进程入口点执行的测试文件路径。
    仅在测试使用进程隔离运行时存在。如果测试定义在入口文件导入的模块中，可能与 `file` 不同。
  * `file` {string|undefined} 测试文件的路径，如果测试是通过 REPL 运行的，则为 `undefined`。
  * `kind` {string|undefined} 诊断消息类型。普通消息（包括通过 [`context.diagnostic`][] 报告的消息）为 `undefined`。可能的值如下：
    * `'summary'`。根测试在运行结束时报告的一个汇总指标，可为 `tests`、`suites`、`pass`、`fail`、`cancelled`、`skipped`、`todo` 或 `duration_ms`。[`'test:summary'`][] 事件还以结构化形式提供了这些信息。
  * `line` {number|undefined} 定义测试的行号，或者如果测试是通过 REPL 运行的，则为 `undefined`。
  * `message` {string} 诊断消息。
  * `nesting` {number} 测试的嵌套层级。
  * `level` {string} 诊断消息的严重级别。
    可能的值有：
    * `'info'`：信息性消息。
    * `'warn'`：警告。
    * `'error'`：错误。

当调用 [`context.diagnostic`][] 时发出。
此事件保证按测试定义的顺序发出。

### 事件：`'test:enqueue'`

* `data` {Object}
  * `column` {number|undefined} 定义测试所在的列号；如果测试是通过 REPL 运行的，则为 `undefined`。
  * `entryFile` {string|undefined} 作为触发此事件的子进程入口点执行的测试文件路径。仅在测试以进程隔离方式运行时存在。若测试定义在由入口文件导入的模块中，则可能与 `file` 不同。
  * `file` {string|undefined} 测试文件的路径；如果测试是通过 REPL 运行的，则为 `undefined`。
  * `line` {number|undefined} 定义测试所在的行号；如果测试是通过 REPL 运行的，则为 `undefined`。
  * `name` {string} 测试名称。
  * `nesting` {number} 测试的嵌套层级。
  * `parentId` {number|undefined} 外层测试的 `testId`；顶层测试为 `undefined`。当同一嵌套层级的并发同级测试交错执行时，可帮助自定义报告器跟踪来源关系。
  * `repetition` {Object|undefined} 仅当测试是次数大于 `1` 的[重复测试][repeating tests]的一轮执行时提供。此属性为实验性。
    * `groupId` {number} 组内首次执行的 `testId`。同一声明在同一父项下的每轮执行共用该值。与 `testId` 一样，这个值仅在测试文件所在的进程中唯一。
    * `index` {number} 本轮执行的索引，从 0 开始。
    * `count` {number} 组内总执行次数。
  * `tags` {string\[]} 按声明顺序展开并转为小写后的标签，包含测试及其祖先套件上声明的标签。未标记的测试为空。另见 [Test tags][]。
  * `testId` {number} 此测试实例的数值标识符，在该测试文件的进程内唯一。对同一测试实例的所有事件保持一致，便于自定义报告器可靠关联。
  * `type` {string} 测试类型。为 `'suite'` 或 `'test'`。

当测试入队等待执行时发出。

### 事件：`'test:fail'`

* `data` {Object}
  * `column` {number|undefined} 测试定义所在的列号，或者
    如果测试是通过 REPL 运行的，则为 `undefined`。
  * `details` {Object} 额外的执行元数据。
    * `duration_ms` {number} 测试持续的毫秒数。
    * `error` {Error} 对测试抛出的错误进行包装的错误。
      * `cause` {Error} 测试实际抛出的错误。
    * `type` {string|undefined} 测试的类型，用于表示
      这是否是一个测试套件。
    * `attempt` {number|undefined} 测试运行的尝试次数，
      仅在使用 [`--test-rerun-failures`][] 标志时存在。
  * `entryFile` {string|undefined} 作为发出此事件的子进程入口点
    执行的测试文件路径。
    仅在测试使用进程隔离运行时存在。当测试定义在由入口文件导入的模块中时，它可能与 `file` 不同。
  * `file` {string|undefined} 测试文件的路径，
    如果测试是通过 REPL 运行的，则为 `undefined`。
  * `line` {number|undefined} 测试定义所在的行号，或者
    如果测试是通过 REPL 运行的，则为 `undefined`。
  * `name` {string} 测试名称。
  * `nesting` {number} 测试的嵌套层级。
  * `parentId` {number|undefined} 包含该测试的 `testId`，或者
    对于顶层测试为 `undefined`。当同一嵌套层级的并发同级测试交错执行时，允许自定义报告器跟踪其来源关系。
  * `repetition` {Object|undefined} 仅当测试是次数大于 `1` 的[重复测试][repeating tests]的一轮执行时提供。此属性为实验性。
    * `groupId` {number} 组内首次执行的 `testId`。同一声明在同一父项下的每轮执行共用该值。与 `testId` 一样，这个值仅在测试文件所在的进程中唯一。
    * `index` {number} 本轮执行的索引，从 0 开始。
    * `count` {number} 组内总执行次数。
  * `tags` {string\[]} 在测试及其祖先套件上声明的、展开并转为小写的标签，按声明顺序排列。未打标签的测试为空。
    参见 [测试标签][]。
  * `testId` {number} 该测试实例的数字标识符，在测试文件的进程内唯一。
    对同一测试实例的所有事件保持一致，从而使自定义报告器能够可靠地关联。
  * `testNumber` {number} 测试的序号。
  * `todo` {string|boolean|undefined} 当调用 [`context.todo`][] 时存在
  * `skip` {string|boolean|undefined} 当调用 [`context.skip`][] 时存在

当测试失败时发出。
此事件保证按测试定义的顺序发出。
对应的执行顺序事件是 `'test:complete'`

### 事件：`'test:interrupted'`

<!-- YAML
added:
 - v25.7.0
 - v24.15.0
-->

* `data` {Object}
  * `tests` {Array} 一个包含有关被中断测试信息的对象数组。
    * `column` {number|undefined} 测试定义所在的列号，如果测试是通过 REPL 运行的，则为 `undefined`。
    * `file` {string|undefined} 测试文件的路径，如果测试是通过 REPL 运行的，则为 `undefined`。
    * `line` {number|undefined} 测试定义所在的行号，如果测试是通过 REPL 运行的，则为 `undefined`。
    * `name` {string} 测试名称。
    * `nesting` {number} 测试的嵌套级别。
    * `repetition` {Object|undefined} 仅当测试是次数大于 `1` 的[重复测试][repeating tests]的一轮执行时提供。此属性为实验性。
      * `groupId` {number} 组内首次执行的 `testId`。同一声明在同一父项下的每轮执行共用该值。与 `testId` 一样，这个值仅在测试文件所在的进程中唯一。
      * `index` {number} 本轮执行的索引，从 0 开始。
      * `count` {number} 组内总执行次数。

当测试运行器被 `SIGINT` 信号中断时发出（例如，按下 <kbd>Ctrl</kbd>+<kbd>C</kbd> 时）。该事件包含有关中断时正在运行的测试的信息。

当使用进程隔离（默认）时，测试名称将是文件路径，因为父运行器只知道文件级别的测试。当使用 `--test-isolation=none` 时，将显示实际的测试名称。

### 事件：`'test:log'`

<!-- YAML
added:
 - v26.6.0
 - v24.20.0
-->

* `data` {Object}
  * `column` {number|undefined} 定义测试所在的列号；如果测试是通过 REPL 运行的，则为 `undefined`。
  * `data` {any} 传递给 [`context.log`][] 的结构化载荷；如果未提供，则为 `undefined`。测试运行器不会解释此值。
  * `entryFile` {string|undefined} 作为触发此事件的子进程入口点执行的测试文件路径。仅在测试使用进程隔离运行时存在。如果测试定义在由入口文件导入的模块中，它可能与 `file` 不同。
  * `file` {string|undefined} 测试文件的路径；如果测试是通过 REPL 运行的，则为 `undefined`。
  * `line` {number|undefined} 定义测试所在的行号；如果测试是通过 REPL 运行的，则为 `undefined`。
  * `message` {string} 日志消息。
  * `name` {string} 测试名称。
  * `nesting` {number} 测试的嵌套层级。
  * `parentId` {number|undefined} 外层测试的 `testId`；顶层测试为 `undefined`。
  * `repetition` {Object|undefined} 仅当测试是次数大于 `1` 的[重复测试][repeating tests]的一轮执行时提供。此属性为实验性。
    * `groupId` {number} 组内首次执行的 `testId`。同一声明在同一父项下的每轮执行共用该值。与 `testId` 一样，这个值仅在测试文件所在的进程中唯一。
    * `index` {number} 本轮执行的索引，从 0 开始。
    * `count` {number} 组内总执行次数。
  * `testId` {number} 生成该日志消息的测试实例的数字标识符。

当调用 [`context.log`][] 时触发。不同于 [`'test:diagnostic'`][], 此事件会立即按测试执行顺序触发，因此适合用于以无缓冲方式渲染测试输出的报告器。

### 事件：`'test:pass'`

* `data` {Object}
  * `column` {number|undefined} 定义测试所在的列号；如果测试是通过 REPL 运行的，则为 `undefined`。
  * `details` {Object} 额外的执行元数据。
    * `duration_ms` {number} 测试持续的毫秒数。
    * `type` {string|undefined} 测试的类型，用于表示这是否为一个测试套件。
    * `attempt` {number|undefined} 测试运行的尝试次数，仅在使用 [`--test-rerun-failures`][] 标志时存在。
    * `passed_on_attempt` {number|undefined} 测试通过时所处的尝试次数，仅在使用 [`--test-rerun-failures`][] 标志时存在。
  * `entryFile` {string|undefined} 作为触发此事件的子进程入口点而执行的测试文件路径。仅在测试通过进程隔离运行时存在。当测试定义在由入口文件导入的模块中时，它可能与 `file` 不同。
  * `file` {string|undefined} 测试文件的路径；如果测试是通过 REPL 运行的，则为 `undefined`。
  * `line` {number|undefined} 定义测试所在的行号；如果测试是通过 REPL 运行的，则为 `undefined`。
  * `name` {string} 测试名称。
  * `nesting` {number} 测试的嵌套层级。
  * `parentId` {number|undefined} 包含该测试的父测试的 `testId`；对于顶层测试为 `undefined`。可让自定义报告器在同一嵌套层级的并发同级测试交错执行时跟踪其血缘关系。
  * `repetition` {Object|undefined} 仅当测试是次数大于 `1` 的[重复测试][repeating tests]的一轮执行时提供。此属性为实验性。
    * `groupId` {number} 组内首次执行的 `testId`。同一声明在同一父项下的每轮执行共用该值。与 `testId` 一样，这个值仅在测试文件所在的进程中唯一。
    * `index` {number} 本轮执行的索引，从 0 开始。
    * `count` {number} 组内总执行次数。
  * `tags` {string\[]} 在测试及其祖先套件上声明的、展平后的小写标签，按声明顺序排列。未加标签的测试为空。参见 [测试标签][]。
  * `testId` {number} 此测试实例的数值标识符，在测试文件的进程内唯一。对于同一测试实例，在所有事件中保持一致，便于自定义报告器进行可靠关联。
  * `testNumber` {number} 测试的序号。
  * `todo` {string|boolean|undefined} 当调用 [`context.todo`][] 时存在
  * `skip` {string|boolean|undefined} 当调用 [`context.skip`][] 时存在

当测试通过时发出。
此事件保证按测试定义的顺序发出。
对应的执行顺序事件是 `'test:complete'`。

### 事件：`'test:plan'`

* `data` {Object}
  * `column` {number|undefined} 定义测试所在的列号，或者
    如果测试是通过 REPL 运行的，则为 `undefined`。
  * `entryFile` {string|undefined} 作为发出此事件的子进程入口点执行的测试文件路径。
    仅在测试以进程隔离方式运行时存在。当测试定义在由入口文件导入的模块中时，它可能与
    `file` 不同。
  * `file` {string|undefined} 测试文件的路径，
    如果测试是通过 REPL 运行的，则为 `undefined`。
  * `line` {number|undefined} 定义测试所在的行号，或者
    如果测试是通过 REPL 运行的，则为 `undefined`。
  * `nesting` {number} 测试的嵌套级别。
  * `count` {number} 已运行的子测试数量。

当给定测试的所有子测试完成后发出。
此事件保证按测试定义的顺序发出。

### 事件：`'test:start'`

* `data` {Object}
  * `column` {number|undefined} 定义测试的列号，或者
    如果测试是通过 REPL 运行的，则为 `undefined`。
  * `entryFile` {string|undefined} 作为触发此事件的子进程入口点而执行的测试文件路径。
    仅在测试以进程隔离方式运行时存在。当测试定义在由入口文件导入的模块中时，它可能与 `file` 不同。
  * `file` {string|undefined} 测试文件的路径，
    如果测试是通过 REPL 运行的，则为 `undefined`。
  * `line` {number|undefined} 定义测试的行号，或者
    如果测试是通过 REPL 运行的，则为 `undefined`。
  * `name` {string} 测试名称。
  * `nesting` {number} 测试的嵌套层级。
  * `parentId` {number|undefined} 包含该测试的父测试的 `testId`，或者
    顶层测试为 `undefined`。即使同一嵌套层级的并发兄弟测试交错执行，也能帮助自定义报告器跟踪谱系。
  * `repetition` {Object|undefined} 仅当测试是次数大于 `1` 的[重复测试][repeating tests]的一轮执行时提供。此属性为实验性。
    * `groupId` {number} 组内首次执行的 `testId`。同一声明在同一父项下的每轮执行共用该值。与 `testId` 一样，这个值仅在测试文件所在的进程中唯一。
    * `index` {number} 本轮执行的索引，从 0 开始。
    * `count` {number} 组内总执行次数。
  * `tags` {string\[]} 在测试及其祖先套件上声明的、展平并转换为小写的标签，按声明顺序排列。未加标签的测试为空。
    参见 [测试标签][]。
  * `testId` {number} 此测试实例的数字标识符，在测试文件的进程内唯一。
    对同一测试实例的所有事件保持一致，使自定义报告器能够可靠关联。

当测试开始报告其自身及其子测试的状态时发出。
此事件保证按测试定义的顺序发出。
对应的执行顺序事件是 `'test:dequeue'`。

### 事件：`'test:stderr'`

* `data` {Object}
  * `entryFile` {string|undefined} 作为触发此事件的子进程入口点而执行的测试文件路径。
    仅在测试以进程隔离方式运行时存在。
  * `file` {string} 测试文件的路径。
  * `message` {string} 写入 `stderr` 的消息。

当运行中的测试写入 `stderr` 时发出。
仅当传递了 `--test` 标志时才会发出此事件。
此事件不保证按测试定义的顺序发出。

### 事件：`'test:stdout'`

* `data` {Object}
  * `entryFile` {string|undefined} 作为触发此事件的子进程入口点而执行的测试文件路径。仅当测试以进程隔离方式运行时存在。
  * `file` {string} 测试文件的路径。
  * `message` {string} 写入 `stdout` 的消息。

当正在运行的测试向 `stdout` 写入内容时触发。
仅当传入 `--test` 标志时才会触发此事件。
不保证此事件按照测试定义的顺序触发。

### 事件：`'test:summary'`

* `data` {Object}
  * `counts` {Object} 一个包含各种测试结果计数的对象。
    * `cancelled` {number} 已取消测试的总数。
    * `failed` {number} 失败测试的总数。
    * `passed` {number} 通过测试的总数。
    * `skipped` {number} 跳过测试的总数。
    * `suites` {number} 运行的套件总数。
    * `tests` {number} 运行的测试总数，不包括套件。
    * `todo` {number} TODO 测试的总数。
    * `topLevel` {number} 顶层测试和套件的总数。
  * `duration_ms` {number} 测试运行持续时间（毫秒）。
  * `file` {string|undefined} 生成摘要的测试文件路径。如果摘要对应多个文件，则此值为 `undefined`。
  * `success` {boolean} 指示测试运行是否被视为成功。如果发生任何错误条件，例如测试失败或未达到覆盖率阈值，此值将设置为 `false`。

当测试运行完成时发出。此事件包含与完成的测试运行相关的指标，有助于确定测试运行是通过还是失败。如果使用进程级测试隔离，除了最终的累计摘要外，还会为每个测试文件生成一个 `'test:summary'` 事件。

### 事件：`'test:watch:drained'`

当监视模式下没有更多测试排队等待执行时发出。

### 事件：`'test:watch:restarted'`

当监视模式下由于文件更改而重新启动一个或多个测试时发出。

## `getTestContext()`

<!-- YAML
added:
 - v26.1.0
 - v24.19.0
-->

* 返回值：{TestContext|SuiteContext|undefined}

返回与当前正在执行的测试或套件关联的 [`TestContext`][] 或 [`SuiteContext`][] 对象，如果在测试或套件之外调用，则返回 `undefined`。此函数可用于从测试或套件函数内部或其中的任何异步操作中访问上下文信息。

```mjs
import { getTestContext } from 'node:test';

test('示例测试', async () => {
  const ctx = getTestContext();
  console.log(`正在运行测试：${ctx.name}`);
});

describe('示例套件', () => {
  const ctx = getTestContext();
  console.log(`正在运行套件：${ctx.name}`);
});
```

当从测试中调用时，返回 [`TestContext`][]。
当从套件中调用时，返回 [`SuiteContext`][]。

如果在测试或套件之外调用（例如，在模块的顶层或在执行完成后的 setTimeout 回调中），此函数返回 `undefined`。

当从钩子（before、beforeEach、after、afterEach）内部调用时，此函数返回与该钩子关联的测试或套件的上下文。

## 测试埋点与 OpenTelemetry

<!-- YAML
added:
 - v26.1.0
 - v24.16.0
-->

测试运行器通过 Node.js
[`diagnostics_channel`][] 模块发布测试执行事件，使集成与 OpenTelemetry 等可观测性工具成为可能，而无需对测试运行器本身进行更改。

### 跟踪事件

测试运行器发布事件到 `'node.test'` 跟踪通道。订阅者
可以使用 [`TracingChannel`][] API 来绑定上下文或执行自定义跟踪。

#### 通道：`'tracing:node.test:start'`

* `data` {Object}
  * `name` {string} 测试名称。
  * `nesting` {number} 测试的嵌套级别。
  * `file` {string|undefined} 测试文件的路径，或在 REPL 中运行时为 `undefined`。
  * `type` {string} 测试类型。`'test'` 或 `'suite'`。

当测试或套件开始执行时发出。测试的范围包括其所有 before、beforeEach 和 afterEach 钩子以及测试主体。

#### 通道：`'tracing:node.test:end'`

* `data` {Object}
  * `name` {string} 测试名称。
  * `nesting` {number} 测试的嵌套级别。
  * `file` {string|undefined} 测试文件的路径，或在 REPL 中运行时为 `undefined`。
  * `type` {string} 测试类型。`'test'` 或 `'suite'`。

当测试或套件完成执行时发出。

#### 通道：`'tracing:node.test:error'`

* `data` {Object}
  * `name` {string} 测试名称。
  * `nesting` {number} 测试的嵌套级别。
  * `file` {string|undefined} 测试文件的路径，或在 REPL 中运行时为 `undefined`。
  * `type` {string} 测试类型。`'test'` 或 `'suite'`。
  * `error` {Error} 抛出的错误。

当测试或套件抛出错误时发出。

### 使用 `bindStore()` 进行上下文传播

通过将 `AsyncLocalStorage` 实例绑定，测试跟踪通道可用于在测试执行期间传播上下文。这允许上下文在测试函数以及测试中的所有异步操作中自动可用。

```mjs
import dc from 'node:diagnostics_channel';
import { AsyncLocalStorage } from 'node:async_hooks';

const testStorage = new AsyncLocalStorage();
const testChannel = dc.tracingChannel('node.test');

// 将上下文绑定到测试执行 — 返回的值成为存储
testChannel.start.bindStore(testStorage, (data) => {
  return { testName: data.name, startTime: Date.now() };
});

// 可选地处理错误和清理
testChannel.error.subscribe((data) => {
  const store = testStorage.getStore();
  console.log(`测试 "${data.name}" 在 ${Date.now() - store.startTime}ms 后失败`);
});

testChannel.end.subscribe((data) => {
  const store = testStorage.getStore();
  console.log(`测试 "${data.name}" 在 ${Date.now() - store.startTime}ms 内完成`);
});
```

使用 `bindStore()` 时，将自动将提供的上下文传播到测试函数和测试中的所有异步操作，而无需在测试代码中进行任何其他检测。

## 类：`TestContext`

<!-- YAML
added:
  - v18.0.0
  - v16.17.0
changes:
  - version:
    - v20.1.0
    - v18.17.0
    pr-url: https://github.com/nodejs/node/pull/47586
    description: "`before` 函数已添加到 TestContext。"
-->

`TestContext` 的实例会传递给每个测试函数，以便与测试运行器交互。但是，`TestContext` 构造函数并未作为 API 的一部分暴露。

### `context.before([fn][, options])`

<!-- YAML
added:
  - v20.1.0
  - v18.17.0
-->

* `fn` {Function|AsyncFunction} 钩子函数。此函数的第一个参数是 [`TestContext`][] 对象。如果钩子使用回调函数，则回调函数会作为第二个参数传入。**默认值：** 空操作函数。
* `options` {Object} 钩子的配置选项。支持以下属性：
  * `signal` {AbortSignal} 允许中止正在进行的钩子。
  * `timeout` {number} 钩子失败前等待的毫秒数。如果未指定，子测试将从其父测试继承此值。**默认值：** `Infinity`。

此函数注册一个钩子，该钩子会在当前测试的任何子测试之前运行。

### `context.beforeEach([fn][, options])`

<!-- YAML
added:
  - v18.8.0
  - v16.18.0
-->

* `fn` {Function|AsyncFunction} 钩子函数。此函数的第一个参数是 [`TestContext`][] 对象。如果钩子使用回调，则回调函数作为第二个参数传递。**默认值：** 一个空操作函数。
* `options` {Object} 钩子的配置选项。支持以下属性：
  * `signal` {AbortSignal} 允许中止进行中的钩子。
  * `timeout` {number} 钩子将在多少毫秒后失败。如果未指定，子测试将从其父级继承此值。**默认值：** `Infinity`。

此函数注册一个钩子，该钩子会在当前测试的每个子测试之前运行。

```js
test('顶级测试', async (t) => {
  t.beforeEach((t) => t.diagnostic(`即将运行 ${t.name}`));
  await t.test(
    '这是一个子测试',
    (t) => {
      // 在此处进行相关的断言
    },
  );
});
```

### `context.after([fn][, options])`

<!-- YAML
added:
  - v19.3.0
  - v18.13.0
-->

* `fn` {Function|AsyncFunction} 钩子函数。此函数的第一个参数是 [`TestContext`][] 对象。如果钩子使用回调，则回调函数作为第二个参数传递。**默认值：** 一个空操作函数。
* `options` {Object} 钩子的配置选项。支持以下属性：
  * `signal` {AbortSignal} 允许中止进行中的钩子。
  * `timeout` {number} 钩子将在多少毫秒后失败。如果未指定，子测试将从其父级继承此值。**默认值：** `Infinity`。

此函数注册一个在当前测试完成后运行的钩子。

```js
test('顶级测试', (t) => {
  t.after((t) => t.diagnostic(`已完成运行 ${t.name}`));
  // 此处进行相关的断言
});
```

### `context.afterEach([fn][, options])`

<!-- YAML
added:
  - v18.8.0
  - v16.18.0
-->

* `fn` {Function|AsyncFunction} 钩子函数。此函数的第一个参数是 [`TestContext`][] 对象。如果钩子使用回调，则回调函数会作为第二个参数传入。**默认值：** 无操作函数。
* `options` {Object} 钩子的配置选项。支持以下属性：
  * `signal` {AbortSignal} 允许中止正在进行的钩子。
  * `timeout` {number} 钩子失败前等待的毫秒数。如果未指定，子测试将从其父测试继承此值。**默认值：** `Infinity`。

此函数注册一个钩子，该钩子会在当前测试的每个子测试之后运行。

```js
test('顶级测试', async (t) => {
  t.afterEach((t) => t.diagnostic(`已完成运行 ${t.name}`));
  await t.test(
    '这是一个子测试',
    (t) => {
      // 此处进行相关的断言
    },
  );
});
```

### `context.assert`

<!-- YAML
added:
  - v22.2.0
  - v20.15.0
-->

一个包含绑定到 `context` 的断言方法的对象。`node:assert` 模块中的顶层函数在此处暴露，用于创建测试计划。

```js
test('test', (t) => {
  t.plan(1);
  t.assert.strictEqual(true, true);
});
```

#### `context.assert.callCount(fn, times[, message])`

<!-- YAML
added:
 - v26.12.0
 - v24.23.0
-->

* `fn` {Function} 由测试运行器的模拟 API 创建的模拟函数。
* `times` {integer} 预期调用次数。
* `message` {string} 可选的错误消息。

断言模拟函数 `fn` 恰好被调用了 `times` 次。

```js
test('mock was called twice', (t) => {
  const fn = t.mock.fn();
  fn();
  fn();
  t.assert.callCount(fn, 2);
});
```

#### `context.assert.called(fn[, message])`

<!-- YAML
added:
 - v26.12.0
 - v24.23.0
-->

* `fn` {Function} 由测试运行器的模拟 API 创建的模拟函数。
* `message` {string} 可选的错误消息。

断言模拟函数 `fn` 至少被调用过一次。

```js
test('mock was called', (t) => {
  const fn = t.mock.fn();
  fn();
  t.assert.called(fn);
});
```

#### `context.assert.fileSnapshot(value, path[, options])`

<!-- YAML
added:
  - v23.7.0
  - v22.14.0
-->

* `value` {any} 要序列化为字符串的值。如果 Node.js 是使用 [`--test-update-snapshots`][] 标志启动的，则序列化的值将写入 `path`。否则，序列化的值将与现有快照文件的内容进行比较。
* `path` {string} 写入序列化 `value` 的文件。
* `options` {Object} 可选配置选项。支持以下属性：
  * `serializers` {Array} 用于将 `value` 序列化为字符串的同步函数数组。`value` 作为唯一参数传递给第一个序列化器函数。每个序列化器的返回值作为输入传递给下一个序列化器。一旦所有序列化器运行完毕，结果值将被强制转换为字符串。**默认值：** 如果未提供序列化器，则使用测试运行器的默认序列化器。

此函数将 `value` 序列化并将其写入由 `path` 指定的文件。

```js
test('使用默认序列化的快照测试', (t) => {
  t.assert.fileSnapshot({ value1: 1, value2: 2 }, './snapshots/snapshot.json');
});
```

此函数与 `context.assert.snapshot()` 的区别如下：

* 快照文件路径由用户显式提供。
* 每个快照文件仅限于单个快照值。
* 测试运行器不执行额外的转义。

这些差异使得快照文件能够更好地支持诸如语法高亮之类的功能。

#### `context.assert.lastCalledWith(fn[, ...args])`

<!-- YAML
added:
 - v26.12.0
 - v24.23.0
-->

* `fn` {Function} 由测试运行器的模拟 API 创建的模拟函数。
* `...args` {any} 预期参数。

断言最近一次调用模拟函数 `fn` 时收到的参数与 `args` 深度严格相等，采用与 [`assert.deepStrictEqual()`][] 相同的比较方式。

```js
test('mock was last called with arguments', (t) => {
  const fn = t.mock.fn();
  fn(1);
  fn(2);
  t.assert.lastCalledWith(fn, 2);
});
```

#### `context.assert.nthCalledWith(fn, n[, ...args])`

<!-- YAML
added:
 - v26.12.0
 - v24.23.0
-->

* `fn` {Function} 由测试运行器的模拟 API 创建的模拟函数。
* `n` {integer} 要检查的调用索引，从 1 开始。
* `...args` {any} 预期参数。

断言模拟函数 `fn` 第 `n` 次调用收到的参数与 `args` 深度严格相等，采用与 [`assert.deepStrictEqual()`][] 相同的比较方式。`n` 从 `1` 开始，因此 `t.assert.nthCalledWith(fn, 1)` 检查的是 `fn.mock.calls[0]`。

```js
test('mock was called with arguments on the second call', (t) => {
  const fn = t.mock.fn();
  fn(1);
  fn(2);
  t.assert.nthCalledWith(fn, 2, 2);
});
```

#### `context.assert.snapshot(value[, options])`

<!-- YAML
added v22.3.0
-->

* `value` {any} 要序列化为字符串的值。如果 Node.js 是使用 [`--test-update-snapshots`][] 标志启动的，则序列化的值将写入快照文件。否则，序列化的值将与现有快照文件中的相应值进行比较。
* `options` {Object} 可选配置选项。支持以下属性：
  * `serializers` {Array} 用于将 `value` 序列化为字符串的同步函数数组。`value` 作为唯一参数传递给第一个序列化器函数。每个序列化器的返回值作为输入传递给下一个序列化器。一旦所有序列化器运行完毕，结果值将被强制转换为字符串。**默认值：** 如果未提供序列化器，则使用测试运行器的默认序列化器。

此函数实现快照测试的断言。

```js
test('使用默认序列化的快照测试', (t) => {
  t.assert.snapshot({ value1: 1, value2: 2 });
});

test('使用自定义序列化的快照测试', (t) => {
  t.assert.snapshot({ value3: 3, value4: 4 }, {
    serializers: [(value) => JSON.stringify(value)],
  });
});
```

### `context.diagnostic(message)`

<!-- YAML
added:
  - v18.0.0
  - v16.17.0
-->

* `message` {string} 要报告的消息。

此函数用于将诊断信息写入输出。任何诊断信息都包含在测试结果的末尾。此函数不返回值。

```js
test('顶级测试', (t) => {
  t.diagnostic('一条诊断消息');
});
```

### `context.log(message[, data])`

<!-- YAML
added:
 - v26.6.0
 - v24.20.0
-->

* `message` {string} 要报告的消息。
* `data` {any} 可选的结构化负载，附加到消息上。测试运行器会原样传递它。在使用进程隔离运行测试时，该值必须与 [HTML 结构化克隆算法][] 兼容。

此函数用于向输出写入日志消息。与 [`context.diagnostic`][] 不同，生成的 [`'test:log'`][] 事件会立即发出，按照测试执行的顺序进行，而不是缓冲到测试报告结果时才发出。此函数不返回值。

```js
test('top level test', (t) => {
  t.log('fetched user', { userId: 42 });
  t.log('retrying flaky endpoint', { attempt: 3 });
});
```

### `context.filePath`

<!-- YAML
added:
  - v22.6.0
  - v20.16.0
-->

创建当前测试的测试文件的绝对路径。如果测试文件导入生成测试的其他模块，则导入的测试将返回根测试文件的路径。

### `context.fullName`

<!-- YAML
added:
  - v22.3.0
  - v20.16.0
-->

测试及其每个祖先的名称，由 `>` 分隔。

### `context.name`

<!-- YAML
added:
  - v18.8.0
  - v16.18.0
-->

测试名称。

### `context.passed`

<!-- YAML
added:
  - v21.7.0
  - v20.12.0
-->

* 类型：{boolean} 在测试执行之前为 `false`，例如在 `beforeEach` 钩子中。

指示测试是否成功。

### `context.error`

<!-- YAML
added:
  - v21.7.0
  - v20.12.0
-->

* 类型：{Error|null}

测试/用例的失败原因；已包装并可通过 `context.error.cause` 访问。

### `context.attempt`

<!-- YAML
added: v25.0.0
-->

* 类型：{number}

测试的尝试次数。此值基于零，因此第一次尝试是 `0`，第二次尝试是 `1`，依此类推。此属性与 `--test-rerun-failures` 选项结合使用很有用，可用于确定测试当前正在运行第几次尝试。

### `context.tags`

<!-- YAML
added:
 - v26.2.0
 - v24.19.0
-->

> 稳定性：1.0 - 早期开发

* 类型：{string\[]}

展平后的由小写标签组成的数组，按声明顺序排列，包括从祖先套件继承的所有标签。如果测试没有标签，则为空。请参阅[测试标签][]。

### `context.workerId`

<!-- YAML
added:
 - v25.8.0
 - v24.15.0
-->

* 类型：{number|undefined}

运行当前测试文件的 Worker 的唯一标识符。此值派生自 `NODE_TEST_WORKER_ID` 环境变量。使用 `--test-isolation=process`（默认值）运行测试时，每个测试文件都会在单独的子进程中运行，并分配一个从 1 到 N 的 Worker ID，其中 N 是并发 Worker 的数量。同时运行的两个测试文件不会共享同一个 Worker ID。一个测试文件结束后，其 Worker ID 会被下一个启动的测试文件复用。使用 `--test-isolation=none` 运行时，所有测试都在同一进程中运行，Worker ID 始终为 1。在测试上下文之外运行时，此值为 `undefined`。

此属性可用于在并发测试文件之间分割资源（如数据库连接或服务器端口）：

```mjs
import { test } from 'node:test';
import process from 'node:process';

test('数据库操作', async (t) => {
  // 可通过 context 获取 Worker ID
  console.log(`正在 worker ${t.workerId} 中运行`);

  // 或通过环境变量（在导入时可用）
  const workerId = process.env.NODE_TEST_WORKER_ID;
  // 使用 workerId 为每个 worker 分配独立的资源
});
```

### 断言计划

<!-- YAML
added:
  - v22.2.0
  - v20.15.0
changes:
  - version:
    - v23.9.0
    - v22.15.0
    pr-url: https://github.com/nodejs/node/pull/56765
    description: "添加 `options` 参数。"
  - version:
    - v23.4.0
    - v22.13.0
    pr-url: https://github.com/nodejs/node/pull/55895
    description: 此函数不再是实验性功能。
-->

* `count` {number} 预期运行的断言和子测试的数量。
* `options` {Object} 计划的附加选项。
  * `wait` {boolean|number} 计划的等待时间：
    * 如果为 `true`，计划将无限期等待所有断言和子测试运行。
    * 如果为 `false`，计划将在测试函数完成后立即进行检查，而不等待任何挂起的断言或子测试。在此检查之后完成的任何断言或子测试都不会计入计划。
    * 如果为数字，则指定在等待预期断言和子测试匹配时的最大等待时间（毫秒）。如果达到超时，测试将失败。**默认值：** `false`。

此函数用于设置测试内预期运行的断言和子测试的数量。如果运行的断言和子测试数量与预期计数不匹配，测试将失败。

> 注意：为了确保断言被追踪，必须使用 `t.assert` 而不是直接使用 `assert`。

```js
test('顶级测试', (t) => {
  t.plan(2);
  t.assert.ok('some relevant assertion here');
  t.test('subtest', () => {});
});
```

当使用异步代码时，`plan` 函数可用于确保运行正确数量的断言：

```js
test('使用流进行计划', (t, done) => {
  function* generate() {
    yield 'a';
    yield 'b';
    yield 'c';
  }
  const expected = ['a', 'b', 'c'];
  t.plan(expected.length);
  const stream = Readable.from(generate());
  stream.on('data', (chunk) => {
    t.assert.strictEqual(chunk, expected.shift());
  });

  stream.on('end', () => {
    done();
  });
});
```

当使用 `wait` 选项时，你可以控制测试等待预期断言的时间。例如，设置最大等待时间可确保测试在指定的时间范围内等待异步断言完成：

```js
test('wait 为 2000 的计划会等待异步断言', (t) => {
  t.plan(1, { wait: 2000 }); // 最多等待 2 秒以便断言完成。

  const asyncActivity = () => {
    setTimeout(() => {
      t.assert.ok(true, '异步断言在等待时间内完成');
    }, 1000); // 在 1 秒后完成，在 2 秒的等待时间内。
  };

  asyncActivity(); // 测试将通过，因为断言及时完成。
});
```

注意：如果指定了 `wait` 超时，它仅在测试函数执行完成后才开始倒计时。

### `context.runOnly(shouldRunOnlyTests)`

<!-- YAML
added:
  - v18.0.0
  - v16.17.0
-->

* `shouldRunOnlyTests` {boolean} 是否只运行带有 `only` 选项的测试。

如果 `shouldRunOnlyTests` 为真值，测试上下文将只运行设置了 `only` 选项的测试。否则，将运行所有测试。如果 Node.js 启动时未使用 [`--test-only`][] 命令行选项，则此函数不执行任何操作。

```js
test('顶级测试', (t) => {
  // 测试上下文可设置为运行带有 'only' 选项的子测试。
  t.runOnly(true);
  return Promise.all([
    t.test('此子测试现在将被跳过'),
    t.test('此子测试将运行', { only: true }),
  ]);
});
```

### `context.signal`

<!-- YAML
added:
  - v18.7.0
  - v16.17.0
-->

* 类型：{AbortSignal}

当测试被中止时，可用于中止测试子任务。

```js
test('顶级测试', async (t) => {
  await fetch('some/uri', { signal: t.signal });
});
```

### `context.skip([message])`

<!-- YAML
added:
  - v18.0.0
  - v16.17.0
-->

* `message` {string} 可选的跳过消息。

此函数会让测试输出表明测试已被跳过。如果提供了 `message`，则会将其包含在输出中。调用 `skip()` 不会终止测试函数的执行。此函数不返回值。

```js
test('顶级测试', (t) => {
  // 如果测试包含额外逻辑，也请确保在此处返回。
  t.skip('此处被跳过');
});
```

### `context.todo([message])`

<!-- YAML
added:
  - v18.0.0
  - v16.17.0
-->

* `message` {string} 可选的 `TODO` 消息。

此函数向测试的输出添加 `TODO` 指令。如果提供了 `message`，则将其包含在输出中。调用 `todo()` 不会终止测试函数的执行。此函数不返回值。

```js
test('顶级测试', (t) => {
  // 此测试被标记为 `TODO`
  t.todo('这是一个待办事项');
});
```

### `context.test([name][, options][, fn])`

<!-- YAML
added:
  - v18.0.0
  - v16.17.0
changes:
  - version: v27.0.0-alpha.0.5.0
    pr-url: https://github.com/nodejs/node/pull/68082
    description: Added the experimental `repeat` option.
  - version:
     - v26.2.0
     - v24.19.0
    pr-url: https://github.com/nodejs/node/pull/63221
    description: Added the `tags` option.
  - version:
    - v18.8.0
    - v16.18.0
    pr-url: https://github.com/nodejs/node/pull/43554
    description: Add a `signal` option.
  - version:
    - v18.7.0
    - v16.17.0
    pr-url: https://github.com/nodejs/node/pull/43505
    description: Add a `timeout` option.
-->

* `name` {string} 子测试的名称，在报告测试结果时显示。**默认值：** `fn` 的 `name` 属性，若 `fn` 没有名称，则为 `'<anonymous>'`。
* `options` {Object} 子测试的配置选项。支持以下属性：
  * `concurrency` {number|boolean|null} 如果提供数字，则会异步运行这么多个测试（它们仍由单线程事件循环管理）。
    如果为 `true`，则会并行运行所有子测试。
    如果为 `false`，则一次只运行一个测试。
    如果未指定，子测试将从其父级继承此值。
    **默认值：** `null`。
  * `only` {boolean} 如果为真值，并且测试上下文配置为运行 `only` 测试，则此测试将运行。否则，测试将被跳过。
    **默认值：** `false`。
  * `signal` {AbortSignal} 允许中止进行中的测试。
  * `skip` {boolean|string} 如果为真值，则测试被跳过。如果提供字符串，则该字符串会作为跳过该测试的原因显示在测试结果中。**默认值：** `false`。
  * `tags` {string\[]} 与子测试关联的字符串标签数组。
    与 [`--experimental-test-tag-filter`][] 一起使用，用于筛选要运行的测试。标签通过并集从父测试或套件继承。参见 [测试标签][]。**默认值：** `[]`。
  * `todo` {boolean|string} 如果为真值，则测试标记为 `TODO`。如果提供字符串，则该字符串会作为测试为何为 `TODO` 的原因显示在测试结果中。**默认值：** `false`。
  * `timeout` {number} 测试在多少毫秒后失败。
    如果未指定，子测试将从其父级继承此值。
    **默认值：** `Infinity`。
  * `plan` {number} 测试中预期运行的断言和子测试数量。
    如果测试中运行的断言数量与计划中指定的数量不匹配，测试将失败。
    **默认值：** `undefined`。
  * `repeat` {integer} 测试执行的总次数，包括首次执行。这是实验性选项。在套件上使用时，为套件中的测试设置默认次数。参见[重复运行测试][repeating tests]。**默认值：** 最近外层套件的次数、根次数，或 `1`。
* `fn` {Function|AsyncFunction} 被测试的函数。此函数的第一个参数是一个 [`TestContext`][] 对象。如果测试使用回调，则回调函数作为第二个参数传递。**默认值：** 一个空操作函数。
* 返回值：{Promise} 在测试完成后解析为 `undefined`。

此函数用于在当前测试下创建子测试。此函数的行为与顶层 [`test()`][] 函数相同。

```js
test('顶级测试', async (t) => {
  await t.test(
    '这是一个子测试',
    { only: false, skip: false, concurrency: 1, todo: false, plan: 1 },
    (t) => {
      t.assert.ok('这里有一些相关的断言');
    },
  );
});
```

### `context.waitFor(condition[, options])`

<!-- YAML
added:
  - v23.7.0
  - v22.14.0
-->

* `condition` {Function|AsyncFunction} 一个谓词函数，将定期调用，直到成功完成或配置的轮询超时。成功完成的定义是未抛出异常或未拒绝。此函数不接受任何参数，并且可以返回任意值。
* `options` {Object} 轮询操作的可选配置对象。支持以下属性：
  * `interval` {number} 在 `condition` 调用失败后、重试前等待的毫秒数。**默认值：** `50`。
  * `timeout` {number} 轮询超时时间，以毫秒为单位。如果在此时间过去之前 `condition` 尚未成功完成，则会发生错误。**默认值：** `1000`。
* 返回：{Promise} 以 `condition` 返回的值完成。

此方法会轮询 `condition` 函数，直到其成功完成或操作超时。

## 类：`SuiteContext`

<!-- YAML
added:
  - v18.7.0
  - v16.17.0
-->

`SuiteContext` 的实例会被传递给每个套件函数，以便与测试运行器交互。但是，`SuiteContext` 构造函数并未作为 API 的一部分公开。

### `context.filePath`

<!-- YAML
added:
  - v22.6.0
-->

创建当前套件的测试文件的绝对路径。如果测试文件导入了生成套件的其他模块，导入的套件将返回根测试文件的路径。

### `context.fullName`

<!-- YAML
added:
  - v22.3.0
  - v20.16.0
-->

套件及其每个祖先的名称，由 `>` 分隔。

### `context.name`

<!-- YAML
added:
  - v18.8.0
  - v16.18.0
-->

套件的名称。

### `context.signal`

<!-- YAML
added:
  - v18.7.0
  - v16.17.0
-->

* 类型：{AbortSignal}

当测试被中止时，可用于中止测试子任务。

### `context.passed`

<!-- YAML
added:
 - v26.1.0
 - v24.16.0
-->

* 类型：{boolean}

指示套件及其所有子测试是否已通过。

### `context.attempt`

<!-- YAML
added:
 - v26.1.0
 - v24.16.0
-->

* 类型：{number}

套件的尝试次数。该值从零开始，因此第一次尝试是 `0`，第二次尝试是 `1`，依此类推。此属性与 `--test-rerun-failures` 选项结合使用很有用，可确定当前运行的尝试次数。

### `context.tags`

<!-- YAML
added: v27.0.0-alpha.0.2.0
-->

> 稳定性：1.0 - 早期开发

* 类型：{string\[]}

冻结的数组，按声明顺序包含套件展平后的小写标签，包括从祖先套件继承的标签。当套件没有标签时为空。请参阅[测试标签][Test tags]。

### `context.workerId`

<!-- YAML
added: v27.0.0-alpha.0.2.0
-->

* 类型：{number|undefined}

运行当前测试文件的 Worker 的唯一标识符。此值派生自 `NODE_TEST_WORKER_ID` 环境变量，未在测试上下文中运行时为 `undefined`。

### `context.diagnostic(message)`

<!-- YAML
added:
 - v26.1.0
 - v24.16.0
-->

* `message` {string} 要输出的诊断消息。

输出诊断消息。这通常用于记录关于当前套件或其测试的信息。

```js
test.describe('my suite', (suite) => {
  suite.diagnostic('套件诊断消息');
});
```

### `context.log(message[, data])`

<!-- YAML
added:
 - v26.6.0
 - v24.20.0
-->

* `message` {string} 要报告的消息。
* `data` {any} 可选的结构化载荷，附加到消息上。测试运行器会原样传递它。

向输出写入日志消息。生成的 [`'test:log'`][] 事件会立即发出，顺序与测试执行顺序一致。

```js
test.describe('my suite', (suite) => {
  suite.log('套件日志消息');
});
```

[HTML structured clone algorithm]: https://developer.mozilla.org/en-US/docs/Web/API/Web_Workers_API/Structured_clone_algorithm
[TAP]: https://testanything.org/
[测试标签]: #test-tags
[`'test:complete'`]: #event-testcomplete
[`'test:coverage'`]: #event-testcoverage
[`'test:dequeue'`]: #event-testdequeue
[`'test:diagnostic'`]: #event-testdiagnostic
[`'test:enqueue'`]: #event-testenqueue
[`'test:fail'`]: #event-testfail
[`'test:interrupted'`]: #event-testinterrupted
[`'test:log'`]: #event-testlog
[`'test:pass'`]: #event-testpass
[`'test:plan'`]: #event-testplan
[`'test:start'`]: #event-teststart
[`'test:stderr'`]: #event-teststderr
[`'test:stdout'`]: #event-teststdout
[`'test:summary'`]: #event-testsummary
[`'test:watch:drained'`]: #event-testwatchdrained
[`'test:watch:restarted'`]: #event-testwatchrestarted
[`--experimental-test-coverage`]: cli.md#--experimental-test-coverage
[`--experimental-test-module-mocks`]: cli.md#--experimental-test-module-mocks
[`--experimental-test-repeat`]: cli.md#--experimental-test-repeat
[`--experimental-test-tag-filter`]: cli.md#--experimental-test-tag-filterexpr
[`--import`]: cli.md#--importmodule
[`--no-strip-types`]: cli.md#--no-strip-types
[`--test-concurrency`]: cli.md#--test-concurrency
[`--test-coverage-exclude`]: cli.md#--test-coverage-exclude
[`--test-coverage-include`]: cli.md#--test-coverage-include
[`--test-forbid-only`]: cli.md#--test-forbid-only
[`--test-name-pattern`]: cli.md#--test-name-pattern
[`--test-only`]: cli.md#--test-only
[`--test-reporter-destination`]: cli.md#--test-reporter-destination
[`--test-reporter`]: cli.md#--test-reporter
[`--test-rerun-failures`]: cli.md#--test-rerun-failures
[`--test-skip-pattern`]: cli.md#--test-skip-pattern
[`--test-update-snapshots`]: cli.md#--test-update-snapshots
[`--test`]: cli.md#--test
[`MockFunctionContext`]: #class-mockfunctioncontext
[`MockPropertyContext`]: #class-mockpropertycontext
[`MockTimers`]: #class-mocktimers
[`MockTracker.method`]: #mockmethodobject-methodname-implementation-options
[`MockTracker`]: #class-mocktracker
[`NODE_V8_COVERAGE`]: cli.md#node_v8_coveragedir
[`SuiteContext`]: #class-suitecontext
[`TestContext`]: #class-testcontext
[`TracingChannel`]: diagnostics_channel.md#class-tracingchannel
[`assert.deepStrictEqual()`]: assert.md#assertdeepstrictequalactual-expected-message
[`assert.throws`]: assert.md#assertthrowsfn-error-message
[`context.diagnostic`]: #contextdiagnosticmessage
[`context.log`]: #contextlogmessage-data
[`context.skip`]: #contextskipmessage
[`context.tags`]: #contexttags
[`context.test()`]: #contexttestname-options-fn
[`context.todo`]: #contexttodomessage
[`describe()`]: #describename-options-fn
[`diagnostics_channel`]: diagnostics_channel.md
[`glob(7)`]: https://man7.org/linux/man-pages/man7/glob.7.html
[`it()`]: #itname-options-fn
[`run()`]: #runoptions
[`suite()`]: #suitename-options-fn
[`test()`]: #testname-options-fn
[assertion plan]: #contextplancountoptions
[代码覆盖率]: #collecting-code-coverage
[configuration files]: cli.md#--config-filepath---config-file
[describe 选项]: #describename-options-fn
[it 选项]: #testname-options-fn
[模块自定义钩子]: module.md#customization-hooks
[repeating tests]: #repeating-tests
[rerunning failed tests]: #rerunning-failed-tests
[从命令行运行测试]: #running-tests-from-the-command-line
[stream.compose]: stream.md#streamcomposestreams
[子测试]: #subtests
[套件选项]: #suitename-options-fn
[测试报告器]: #test-reporters
[测试运行器执行模型]: #test-runner-execution-model
