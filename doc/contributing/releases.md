# Node.js 发布流程

本文档描述了 Node.js 发布流程的技术细节。
本文档的受众是那些已被 Node.js 技术指导委员会（TSC）授权在 <https://nodejs.org/> 上托管官方 Node.js 发布构建的人员，他们负责创建、推广和签名这些构建。

## 目录

* [谁可以发布？](#谁可以发布)
  * [1. Jenkins 发布访问权限](#1-jenkins-发布访问权限)
  * [2. <nodejs.org> 访问权限](#2-nodejsorg-访问权限)
  * [3. 公开列出的 GPG 密钥](#3-公开列出的-gpg-密钥)
* [如何创建发布](#如何创建发布)
  * [0. 发布前步骤](#0-发布前步骤)
  * [1. 更新暂存分支](#1-更新暂存分支)
  * [2. 为发布创建新分支](#2-为发布创建新分支)
  * [3. 更新 `src/node_version.h`](#3-更新-srcnode_versionh)
  * [4. 更新变更日志](#4-更新变更日志)
  * [5. 创建发布提交](#5-创建发布提交)
  * [6. 在 GitHub 上提议发布](#6-在-github-上提议发布)
  * [7. 确保发布分支稳定](#7-确保发布分支稳定)
    * [7.1 更新发布 _(可选)_](#71-更新发布-可选)
  * [8. 生成 nightly 构建 _(可选)_](#8-生成-nightly-构建-可选)
  * [9. 生成发布构建](#9-生成发布构建)
  * [10. 测试构建](#10-测试构建)
  * [11. 标记和签名发布提交](#11-标记和签名发布提交)
  * [12. 为下一次发布做准备](#12-为下一次发布做准备)
  * [13. 将发布提交 cherry-pick 到 `main`](#13-将发布提交-cherry-pick-到-main)
  * [14. 推送发布标签](#14-推送发布标签)
  * [15. 推广和签名发布构建](#15-推广和签名发布构建)
  * [16. 检查发布](#16-检查发布)
  * [17. 在 GitHub 上创建发布](#17-在-github-上创建发布)
  * [18. 创建博客文章](#18-创建博客文章)
  * [19. 公告](#19-公告)
  * [20. 庆祝](#20-庆祝)
* [LTS 发布](#lts-发布)
* [主版本发布](#主版本发布)。

## 谁可以发布？

能够通过将提交添加到 GitHub 中的分支来“准备”发布的个人，与能够将发布“推广”到 nodejs.org 的个人之间存在区别。

[backporters 团队](https://github.com/orgs/nodejs/teams/backporters)（受限链接）的成员可以将内容合并到 staging 分支，并准备发布，包括创建本文档后面将会讨论的 proposal 分支。

发布推广权限由 Node.js TSC 授予。准备好发布后，需要该权限才能推广发布。如果你是第一次参与发布准备工作，那么作为 backporters 团队成员，你可以完成大部分步骤，并请已经完成授权的其他人代表你推广发布。一旦 TSC 授权某人成为发布人员，该个人需要具备以下权限才能自行推广发布：

### 1. Jenkins 发布访问权限

发布流程中应使用四个相关的 Jenkins job：

**a.** **测试运行：**
**[node-test-pull-request](https://ci.nodejs.org/job/node-test-pull-request/)** 用于进行最终的全面测试运行，以确保当前的 _HEAD_ 稳定。

**b.** **CitGM：**
**[citgm-smoker](https://ci.nodejs.org/job/citgm-smoker/)** 用于运行 [CitGM](https://github.com/nodejs/citgm/) 工具，该工具会针对一组预定义的社区模块测试 Node.js 的构建版本。这在发布过程中用于确保 CitGM 所测试的常用模块在新的 Node.js 版本下没有功能回归，从而影响用户。

**c.** **Nightly 构建：**（可选）
**[iojs+release](https://ci-release.nodejs.org/job/iojs+release/)** 可用于在需要公开测试版本时，为当前的 _HEAD_ 创建 nightly 发布。通过此 job 触发的构建会直接发布到 <https://nodejs.org/download/nightly/>，并可供公开下载。

**d.** **发布构建：**
**[iojs+release](https://ci-release.nodejs.org/job/iojs+release/)** 会完成构建所有必需发布产物的全部工作。发布文件在准备好之后，推广是一个手动步骤（见下文）。

[Node.js 构建团队](https://github.com/nodejs/build) 能够向 TSC 授权的个人提供此访问权限。

### 2. \<nodejs.org> 访问权限

`nodejs.org` 主机上的 _dist_ 用户控制着 <https://nodejs.org/download/> 中可用的资源。<https://nodejs.org/dist/> 是 <https://nodejs.org/download/release/> 的别名。

Jenkins 发布构建工作程序以 _staging_ 用户身份将它们的工件上传到 Web 服务器。_dist_ 用户可以将这些资源移至公开可访问位置，而 _staging_ 用户则不能。

Nightly 构建由服务器上以 _dist_ 用户身份运行的 cron 任务自动推广。

发布构建需要个人使用作为 _dist_ 用户访问该服务器的 SSH 权限进行手动推广。[Node.js 构建团队](https://github.com/nodejs/build) 能够向 TSC 授权的个人提供此访问权限。

### 3. 公开列出的 GPG 密钥

每个推广的构建、nightly 和发布都会生成一个 `SHASUMS256.txt` 文件。此外，对于发布，此文件将由负责该发布的个人签名。为了能够验证下载的二进制文件，公众应该能够检查 `SHASUMS256.txt` 文件是否已由被授权创建发布的人签名。

如果你目前还没有密钥，那么你应该使用 `gpg --full-generate-key` 创建一个强度合适的密钥。默认选项（当前为“ECC sign and encrypt”和“Curve 25519”）是不错的选择，并且与 [GOVERNANCE.md 文件中的 ssh 密钥建议](https://github.com/nodejs/Release/blob/main/GOVERNANCE.md#ssh-key-guidance) 一致。

公钥应可从已知的第三方 keyserver 获取。推荐使用位于 <https://keys.openpgp.org/> 的 OpenPGP keyserver。使用 [submission](https://keys.openpgp.org/upload) 表单提交新的公钥，并确保验证关联的电子邮件。你需要先对你的密钥进行 ASCII 装甲导出：

```bash
gpg --armor --export email@server.com > ~/nodekey.asc
```

可以通过以下方式获取密钥：

```bash
gpg --keyserver hkps://keys.openpgp.org --recv-keys <FINGERPRINT>
```

您使用的密钥可能是现有密钥的子密钥。

如果你还想将你的密钥上传到常用的 Ubuntu keyserver，可以使用：

```bash
gpg --keyserver keyserver.ubuntu.com --send-keys <FINGERPRINT>
```

然后通过将上面 `--recv-keys` 操作中的服务器名称切换为 Ubuntu keyserver 来检查它。更多信息请参阅 [Ubuntu GPG howto wiki page](https://help.ubuntu.com/community/GnuPrivacyGuardHowto)。

此外，Node.js GitHub README.md 文件中应列出获得发布授权的个人的完整 GPG 密钥指纹。

> `nodejs/node` 中除 `main` 和 `actions/*` 之外的分支上的所有提交都必须进行签名，
> > 否则，推送到这些分支的操作将被 Node.js 项目强制执行的 GitHub 规则拒绝。
> > 在 `node` 文件夹中运行：`git config commit.gpgsign true`，或者在 Git 操作中使用
> > `-S` 标志（本文档中的示例会明确包含 `-S`）

虽然 GitHub 允许使用 ssh 密钥对单个提交进行签名，
但这里不涉及这种方式，因为这不能让你对发布进行签名，所以你
需要在 GitHub 中设置一个 GPG 签名密钥。

## 如何创建发布

说明：

* 下面列出的日期以 _“YYYY-MM-DD”_ 格式表示，应为发布的日期，**按 UTC 计算**。使用 `date -u +'%Y-%m-%d'` 来查找该日期。
* 下面列出的版本字符串以 _“vx.y.z”_ 或 _“x.y.z”_ 格式表示。请替换为发布版本。
* 示例将使用虚构的发布版本 `1.2.3`。
* 在准备 _安全发布_ 时，请遵循详细信息部分中的安全步骤。

### 0. 发布前步骤

在准备 Node.js 发布之前，必须至少提前一个工作日通知构建工作组预计的发布日期。与构建团队协调至关重要，以确保 CI 工作正常、发布文件已发布，并且发布博客文章可在项目网站上找到。

最好通过在 [构建问题跟踪器][] 上打开一个问题来联系构建团队。

### 1. 更新暂存分支

在本地检出暂存分支。

```bash
git remote update
git checkout v1.x-staging
git reset --hard upstream/v1.x-staging
```

如果暂存分支相对于 `main` 未更新，请将其中的相关 PR 和提交引入。

遍历带有 `vN.x` 标签的 PR。例如 [带有 `v8.x` 标签的 PR](https://github.com/nodejs/node/pulls?q=is%3Apr+is%3Aopen+sort%3Aupdated-desc+label%3Av8.x) 和 `baking-for-lts` 标签（如果正在准备 LTS 系列的发布）。

对于每个 PR：

* 运行或检查 CI 是否通过。
* 检查批准（您可以自己批准）。
* 检查提交元数据是否未从 `main` 提交更改。
* 如果存在合并冲突，请要求 PR 作者进行 rebase。
  简单的冲突可以在合并时解决。
* 如果存在 `baking-for-lts`，请检查 PR 是否已准备好合并。
  如果已准备好，请删除 `baking-for-lts` 标签。

合并 PR 时，请在每个提交中添加 `Backport-PR-URL:` 行。使用 `Landed in ...` 关闭反向移植 PR。将原始 PR 上的标签从 `backport-requested-vN.x` 更新为 `backported-to-vN.x`。

您可以在使用 `git node land` 合并时，通过使用 `--backport` 自动添加 `Backport-PR-URL` 元数据：

```bash
git node land -S --backport $PR-NUMBER
```

要确定相关的提交，请使用
[`branch-diff`](https://github.com/nodejs/branch-diff)。该工具可在 npm 上找到，应全局安装或使用 `npx` 运行。它依赖于我们的提交元数据，以及诸如 `semver-minor` 和 `semver-major` 之类的 GitHub 标签。一个缺点是，当 `PR-URL` 元数据意外地从提交中省略时，该提交将显示出来，因为它不确定是否是重复项。

一次 `branch-diff` 运行可能会消耗大量配额，用户
[默认每小时限制为 5000 次](https://docs.github.com/en/rest/using-the-rest-api/rate-limits-for-the-rest-api?apiVersion=2026-03-10)。
一次运行 `branch-diff` 使用其中约 1000 次并不罕见。因此，建议在运行 branch-diff 时将输出重定向到文件，然后再对其进行处理。如果已安装并配置 GitHub CLI，可以使用 `gh rate_limit` 检查当前使用量；也可以使用
[此链接](https://docs.github.com/en/rest/rate-limit/rate-limit?apiVersion=2026-03-10)
中的 curl 命令，并进行身份验证，例如：

```bash
curl -H "Authorization: token $YOURGITHUBTOKEN" -X GET https://api.github.com/rate_limit
```

对于 v1.x 上可在小版本发布中合并的提交列表：

```bash
N=1 sh -c 'branch-diff v$N.x-staging upstream/main --exclude-label=semver-major,dont-land-on-v$N.x,backport-requested-v$N.x,backport-blocked-v$N.x,backport-open-v$N.x,backported-to-v$N.x --filter-release --format=simple'
```

如果目标分支是 LTS 线路，您还应排除
`baking-for-lts`，并使用至少在预计发布日前两周发布的 Current 版本。
在此示例中，我们使用 25.5.0 作为准备 Node.js 24 发布的基准版本：

```bash
N=24 sh -c 'branch-diff v$N.x-staging v26.5.0 --exclude-label=semver-major,dont-land-on-v$N.x,backport-requested-v$N.x,backport-blocked-v$N.x,backport-open-v$N.x,backported-to-v$N.x,baking-for-lts --filter-release --format=simple'
```

先前已发布的提交和版本号不需要 cherry-pick。

仔细审查提交列表：

* 检查错误（不正确的 `PR-URL`）
* 检查 semver 状态 - 带有 `semver-minor` 或 `semver-major` 标签的提交仅应在适合所制作发布类型时 cherry-pick。
* 如果您认为风险较高且更改应等待一段时间，请添加 `baking-for-lts` 标签。

当您准备好 cherry-pick 提交时，可以使用以下命令进行自动化。

由于这与之前的 branch-diff 输出略有不同——它只包含提交 SHA，并且顺序为还原顺序——您可能需要在直接将其通过管道传递给 `git cherry-pick` 之前保存它，以防操作无法顺利完成。

```bash
N=1 sh -c 'branch-diff v$N.x-staging upstream/main --exclude-label=semver-major,dont-land-on-v$N.x,backport-requested-v$N.x,backport-blocked-v$N.x,backport-open-v$N.x,backported-to-v$N.x --filter-release --format=sha --reverse' | xargs git cherry-pick -S
```

如果目标分支是 LTS 系列，您还应排除 `baking-for-lts`：

```bash
N=1 sh -c 'branch-diff v$N.x-staging upstream/main --exclude-label=semver-major,dont-land-on-v$N.x,backport-requested-v$N.x,backport-blocked-v$N.x,backport-open-v$N.x,backported-to-v$N.x,baking-for-lts --filter-release --format=sha --reverse' | xargs git cherry-pick -S
```

<sup>对于补丁发布，请确保将 `semver-minor` 标签添加到 `exclude-label` 中</sup>

在 cherry-pick 提交时，如果存在简单的冲突，您可以解决它们。否则，请在原始 PR 中添加 `backport-requested-vN.x` 标签，并发布一条评论说明它无法干净地合并，需要一个反向移植 PR。您可以将 PR 的所有者指向 "[反向移植到发布分支](https://github.com/nodejs/node/blob/HEAD/doc/contributing/backporting-to-release-lines.md)" 指南。

如果在此步骤中 cherry-pick 了提交，请检查测试是否仍然通过。

```bash
make test
```

然后，推送到暂存分支以保持其最新。

```bash
git push upstream v1.x-staging
```

<details>
<summary>安全发布</summary>

带有私有补丁的安全发布需要在 `nodejs-private` GitHub 组织中准备。

添加 `nodejs-private` 远程：

```bash
git remote add private git@github.com:nodejs-private/node-private.git
```

对于安全发布，我们通常只包含安全补丁。
由于 `vN.x-staging` 分支上可能已存在提交，因此最好检出 `vN.x` 分支并在提案分支中直接构建发布。

```console
$ git checkout vN.x
$ git reset --hard upstream/vN.x
```

要包含的补丁列表应在 `nodejs-private` 的“下一个安全发布”问题中列出。如果不确定，请咨询安全发布负责人。

要使用 `git node land` 工具在 `nodejs-private` 组织中合并 Pull Request，需要指定 Pull Request 的完整 URL，并确保为私有仓库提供具有读取权限的 GitHub token。如果已知，还应在提交元数据中额外包含 `CVE-ID: CVE-XXXX-XXXXX`。请确保对结果提交进行签名，并推送到私有仓库而不是公开仓库。

</details>

### 2. 为发布创建新分支

> \[!TIP] 一旦暂存分支更新，您就可以使用
> [`create-release-proposal`][] 操作来生成提案。

```bash
gh workflow run "Create Release Proposal" -f release-line=N -f release-date=YYYY-MM-DD
```

如果您更喜欢在本地运行，可以运行
`git node release --prepare`：

```bash
git node release -S --prepare x.y.z
```

来自动化直到步骤 6 的其余步骤，或者您可以按照以下步骤手动执行。

***

创建一个名为 `vx.y.z-proposal` 的新分支，基于相应的暂存分支。

```bash
git checkout -b v1.2.3-proposal upstream/v1.x-staging
```

您也可以运行：

```bash
git node release -S --prepare --security=../security-release
```

`--security` 标志接受指向 `security-release` 仓库克隆的路径（或直接指向 `vulnerabilities.json` 文件）。系统会根据你所在发布系列的每个条目中的 `affectedVersions` 映射自动选择要 cherry-pick 的报告和依赖项更新，并从同一文件中添加匹配的 `CVE-ID` 尾注。

示例：

```bash
git checkout v20.x
git node release -S --prepare --security=../security-release
```

来自动化直到步骤 6 的其余步骤，或者您可以按照以下步骤手动执行。对于 semver-minor，您可以使用 `--newVersion` 参数显式传递新版本：

```bash
git node release -S --prepare --security=../security-release --newVersion 20.20.0
```

<details>
<summary>安全发布</summary>

在执行安全发布时，`vN.x.x-proposal` 分支应基于 `vN.x` 创建。

```console
$ git checkout -b v1.2.3-proposal upstream/v1.x
git cherry-pick  ...  # 将 nodejs-private PR 提交直接 cherry-pick 到提案中
```

确保将 CVE 修复标记为 `notable-change` 在 nodejs-private 仓库中。
这将确保它们包含在 CHANGELOG 的“值得注意的更改”部分中。

</details>

### 3. 更新 `src/node_version.h`

_（如果你使用的是 `create-release-proposal` 或 `git node release --prepare`，这一步会自动完成）_

使用以下宏来设置拟发布版本，这些宏已经在 `src/node_version.h` 中定义：

```c
#define NODE_MAJOR_VERSION x
#define NODE_MINOR_VERSION y
#define NODE_PATCH_VERSION z

// And for alpha releases:
#define NODE_ALPHA_MAJOR_VERSION a
#define NODE_ALPHA_MINOR_VERSION b
#define NODE_ALPHA_PATCH_VERSION c
```

将 `NODE_VERSION_IS_RELEASE` 宏值设置为 `1`。这将导致构建生成一个不带尾随预发布标签的版本字符串：

```c
#define NODE_VERSION_IS_RELEASE 1
```

<details>
<summary>主版本发布</summary>

移除 `NODE_ALPHA_MAJOR_VERSION`、`NODE_ALPHA_MINOR_VERSION` 和
`NODE_ALPHA_PATCH_VERSION` 宏。

</details>

### 4. 更新变更日志

_(如果您使用 `create-release-proposal` 或 `git node release --prepare`，此步骤将自动完成)_

#### 步骤 1：收集格式化的变更列表

收集自上次发布以来的提交格式化列表。使用
[`changelog-maker`](https://github.com/nodejs/changelog-maker) 执行此操作：

```bash
changelog-maker --group --format=markdown
```

`changelog-maker` 会计算自上次标记以来的提交数，如果仓库中的上次标记不在当前分支上，您可能需要提供
`--start-ref` 参数：

```bash
changelog-maker --group --format=markdown --filter-release --start-ref v1.2.2
```

`--filter-release` 将从上一个发布的发布提交中移除。

#### 步骤 2：更新相应的 doc/changelogs/CHANGELOG\_\*.md 文件

每个主要 Node.js 发布系列都有一个单独的 `CHANGELOG_Vx.md` 文件。
这些文件位于 `doc/changelogs/` 目录中。收集格式化的更改列表后，必须将其添加到发布分支中相应变更日志文件的顶部（例如，Node.js v4 的发布将添加到
`/doc/changelogs/CHANGELOG_V4.md`）。

**请勿将变更日志条目添加到根 `CHANGELOG.md` 文件中。**

新条目应采用以下形式：

```markdown
<a id="x.y.x"></a>
## YYYY-MM-DD, Version x.y.z (Release Type), @releaser

### Notable changes

* 在此处列出值得注意的更改
* ...

### Commits

* 在此处包含自上次发布以来的完整提交列表。请勿包含“Working on X.Y.Z+1”提交。
```

发布类型应为 Alpha、Current 或 LTS，取决于正在创建哪种发布。Node.js 27 之前的发布系列还有 Maintenance 阶段。

默认情况下，`### Notable changes` 部分应填充发布中带有 `notable-change` 或 `semver-minor` 标签的提交。一些 `semver-minor` 功能可能被发布者确定，或被其他贡献者指示，不适合列为值得注意的。最终决定权在于发布者。

您可以使用 `branch-diff` 来获取带有 `notable-change` 标签的提交列表：

```bash
branch-diff upstream/v1.x v1.2.3-proposal --require-label=notable-change --plaintext
```

确保 `<a>` 标签以及两个标题没有任何缩进。

<details>
<summary>安全发布</summary>

对于安全发布，有必要包含更详细的信息，包括已修复哪些漏洞，以及任何用于恢复到旧行为的回滚标志或变通方法。

您可以参考以下模板作为指南：

```markdown
<a id="x.y.x"></a>
## YYYY-MM-DD, Version x.y.z (Release Type), @releaser

这是一个安全发布。

### Notable changes

* <CVE 标题> (High|Medium|Low)(CVE-XXXX-XXXXX)
* ...

### Commits

* 在此处包含自上次发布以来的完整提交列表。请勿包含“Working on X.Y.Z+1”提交。
```

或者，参考 [之前的安全发布变更日志条目](https://github.com/nodejs/node/blob/main/doc/changelogs/CHANGELOG_V17.md#2022-01-10-version-1731-current-bethgriggs) 中的一个，以了解结构和详细程度。

对于每个修复，请根据您的判断决定是否需要副标题来更详细地描述修复。大部分信息应可从“发布后”公告（应在 `nodejs-private` 中提供）中提取。如果 CVE 在多个发布系列中得到修复，请尝试协调其他发布的变更日志内容，以使描述一致。

</details>

在根 `CHANGELOG.md` 文件顶部，有一个索引表，其中包含每个主要 Node.js 发布系列的所有发布。需要将新发布的链接添加到其中。遵循现有示例，并确保将发布添加到列表的 _顶部_。每个发布系列中最新的发布在索引中以 **粗体** 显示。更新索引时，请务必相应地更新显示，删除先前发布的粗体样式。

运行 `make format-md` 以确保 `CHANGELOG_Vx.md` 和 `CHANGELOG.md` 文件格式正确。

#### 步骤 3：更新文档中的任何 REPLACEME 和 DEP00XX 标签

如果此版本包含新的 API，则有必要将其文档标注为首次添加于此版本。相关提交应已包含 `REPLACEME` 标签（参见 [编写文档](./api-documentation.md#writing-documentation)）。

```bash
grep REPLACEME doc/api/*.md
```

上述命令将检查这些标签是否存在，并显示需要更新的文件。然后，您可以使用 `sed` 或 `perl` 通过以下命令之一进行替换。在这些示例中，`$VERSION` 必须以 `v` 为前缀：

```bash
sed -i "s/REPLACEME/$VERSION/g" doc/api/*.md
```

对于 macOS，需要指定扩展名。

```bash
sed -i "" "s/REPLACEME/$VERSION/g" doc/api/*.md
```

或

```bash
perl -pi -e "s/REPLACEME/$VERSION/g" doc/api/*.md
```

如果此版本包含任何新的弃用，则有必要确保它们分配了正确的静态弃用代码。这些代码列在文档中（参见 `doc/api/deprecations.md`）以及源代码中的 `DEP00XX`。该代码必须分配一个编号（例如 `DEP0012`）。此分配应在 PR 合并时完成，但在运行发布构建时会进行检查。

### 5. 创建发布提交

_(如果您正在使用 `create-release-proposal` 或 `git node release --prepare`，此步骤将自动完成)_

`CHANGELOG.md`、`doc/changelogs/CHANGELOG_Vx.md`、`src/node_version.h` 和
`REPLACEME` 的更改应作为最终提交，并在发布时被标记。
将这些内容提交到 git 时，请使用以下消息格式：

```text
YYYY-MM-DD，版本 x.y.z（发布类型）

值得注意的更改：

* 将值得注意的更改列表复制到此处，重新格式化为纯文本

PR-URL：待定
```

<details>
<summary>安全发布</summary>

对于安全发布，请在提交消息开头加上短语
`这是一次安全发布。`，以便
[分发索引器](https://github.com/nodejs/nodejs-dist-indexer) 可以将其识别为安全发布：

```text
YYYY-MM-DD，版本 x.y.z（发布类型）

这是一次安全发布。

值得注意的更改：

* 将值得注意的更改列表复制到此处，重新格式化为纯文本

PR-URL：待定
```

**注意**：确保将提案分支推送到 nodejs-private 仓库。
否则，您将在安全发布之前泄露提交。

</details>

### 6. 在 GitHub 上提议发布

_(如果您使用 `create-release-proposal` 或 `git node release --prepare`，这一步将自动完成)_

将发布分支推送到 `nodejs/node`，而不是推送到您自己的 fork。这样可以在必要时更轻松地在发布团队成员之间传递发布分支。

创建一个指向正确发布系列的拉取请求。例如，一个
`v5.3.0-proposal` PR 应指向 `v5.x`，而不是 `main`。将 CHANGELOG
修改粘贴到 PR 的正文中，以便协作者可以看到正在更改的内容。这些 PR 应保持打开状态至少 24 小时，并且可以随着新提交的合并而更新。如果粘贴到拉取请求中的 CHANGELOG 太长以至于减慢了 GitHub UI，请考虑将提交粘贴到 `<details>` 标签中或在后续评论中。

如果使用 `<details>` 标签，请使用以下格式：

```markdown
<details>
<summary>提交</summary>

* 完整的提交列表...
</details>
```

如果您需要有关任何提交的额外信息，此 PR 是一个很好的提及相关贡献者的地方。

打开 PR 后，更新发布提交以包含 `PR-URL` 元数据，并强制推送提案。

<details>
<summary>安全发布</summary>

如果存在私有安全补丁，请记住在 `nodejs-private` GitHub 仓库中推送并打开提案。

</details>

### 7. 确保发布分支稳定

运行 **[`node-test-pull-request`](https://ci.nodejs.org/job/node-test-pull-request/)**
测试以确保构建稳定且 HEAD 提交已准备好发布。

如果发布包含对 `deps/v8` 的更改，还应运行 **[`node-test-commit-v8-linux`](https://ci.nodejs.org/job/node-test-commit-v8-linux/)**
测试。

执行一些烟雾测试。为此目的有一个
**[`citgm-smoker`](https://ci.nodejs.org/job/citgm-smoker/)** CI 作业。使用基础 `vx.x` 分支作为参考运行一次，然后使用提案分支运行，以检查是否可能引入了新的回归到生态系统中。

使用 `ncu-ci`，结合来自 `citgm-smoker` 作业的两个构建编号，来
比较基础 `vx.x` 运行（10）和新的提案分支（11）。

```bash
npm i -g @node-core/utils
ncu-ci citgm 10 11
```

CitGM 测试的许多模块并不完全
可靠，因此比较结果中显示的差异不会立刻成为
担忧的原因。

#### 7.1 更新发布 _(可选)_

有时，由于多种原因，发布可能会推迟到第二天：

* CI 不稳定
* CI 完成时间晚

发生这种情况时，需要根据新的目标日期更新 CHANGELOG\_Vx 和提交元数据。

但是，如果自上次 CI 执行以来仅更改了变更日志/提交消息，则无需重新运行 CI、V8 或 CITGM 工作流。
PR 仍然需要一次干净的 GitHub 操作运行，并且原始 CI、V8 和 CITGM 运行应在可见的评论中。

在某些情况下，需要删除或调整提交，请考虑使用以下方法：

1. 更新暂存

```bash
git checkout v1.x-staging
git rebase -i $HASH_PREVIOUS_BAD_COMMIT
# ... 删除或编辑不良提交
git push -f upstream v1.x-staging
```

2. 将提案 rebase 到更新的暂存分支之上

```bash
git checkout v1.2.3-proposal
git checkout -b v1.2.3-proposal-tmp
git checkout v1.2.3-proposal

git reset --hard upstream/v1.x-staging
git cherry-pick v1.2.3-proposal-tmp
```

注意 `tmp` 分支仅用于保存发布提交。

3. 重新运行 `changelog-maker` 并更新 CHANGELOG\_Vx 以包含新的
   Git SHA。如果适用，请记住更新提交消息。

### 8. 生成 nightly 构建 _(可选)_

如果需要生成测试发布以供他人试用安装程序或特定构建，请使用
**[iojs+release](https://ci-release.nodejs.org/job/iojs+release/)** 生成 nightly 构建，并等待其在 <https://nodejs.org/download/nightly/> 中发布。遵循说明并输入正确的提交 SHA 长度、日期字符串，并为“disttype”选择“nightly”。

如果最近对 macOS 或 Windows 安装程序进行了相关工作，则尤其推荐此操作，因为 CI 无法以任何方式对其进行测试。

<details>
<summary>安全发布</summary>

请勿生成发布候选构建。

</details>

### 9. 生成发布构建

使用 **[iojs+release](https://ci-release.nodejs.org/job/iojs+release/)** 生成发布工件。输入要从中构建的提交，并为“disttype”选择“release”。

每个工作程序的工件都会上传到 Jenkins，如果需要进一步测试，则可以使用。特别是，如果对 macOS 或 Windows 安装程序有任何疑虑，请利用此机会进行测试。单击进入各个工作程序以查找工件。

所有发布工作程序都应成功（并且是绿色的，而不是红色的）。不应推广有失败的发布，因为很可能存在需要调查的问题。

在推广之前，您可以根据需要多次重建发布。

如果您在 Windows 上遇到错误并需要重新开始，请注意，除非等待最多 2 分钟让链接器停止（来自之前的作业），否则您将立即失败。即，如果一个构建在开始编译后失败，该工作程序仍将有一个链接器进程运行几分钟，这将阻止 Jenkins 清除工作区以启动新的构建。这没什么大不了的，只是有点麻烦，因为它会导致您重新开始时又一次构建失败！

### 10. 测试构建

Jenkins 会收集构建的工件，允许您下载并安装新构建。确保构建看起来正确。检查版本号，并执行一些基本检查以确认构建一切正常，然后再继续。使用以下列表作为基准：

* `process.version` 符合预期
* `process.release` 符合预期
* `process.versions` 符合预期（例如，`openssl` 或 `llhttp` 版本
  必须在预期的更新版本中）
* npm 版本（检查是否与我们期望的匹配）
* 对构建的二进制文件运行测试套件（可选）
  * 记得在运行测试之前使用 `make build-addons`
  * 删除 `config.gypi` 文件

```bash
./tools/test.py --shell ~/Downloads/node-v18.5.0-linux-x64/bin/node
```

### 11. 标记和签名发布提交

一旦您对生成的构建感到满意，您可以运行 `git node release --promote`：

```bash
git node release -S --promote https://github.com/nodejs/node/pull/XXXX
```

来自动化直到步骤 16 的其余步骤，或者您可以按照以下步骤手动执行。

<details>
<summary>安全发布</summary>

对于安全发布，NCU 应配置为针对公共仓库，而不是托管提案的私有仓库。使用 `--fetch-from` 参数传递要从中获取提案的上游。

推广多个发布时，可以传递多个 URL：

```bash
git node release -S --promote \
  --fetch-from git@github.com:nodejs-private/node-private.git \
  https://github.com/nodejs-private/node-private/pull/XXXX \
  https://github.com/nodejs-private/node-private/pull/XXXX
```

</details>

***

创建新标签：通过等到此阶段才创建标签，如果出现问题或需要其他提交，您可以丢弃拟议的发布。
一旦您创建了标签并将其推送到 GitHub，您 _**不得**_ 删除并重新标记。如果您在标记后犯了错误，您将不得不进行版本升级并重新开始，并将该标签／版本视为已丢失。

标签摘要具有可预测的格式。查看最近的标签以了解：

```bash
git tag -v v6.0.0
```

消息应类似于
`2016-04-26 Node.js v6.0.0 (Current) Release`。

安装 `git-secure-tag` npm 模块：

```bash
npm install -g git-secure-tag
```

> 确保在 git 设置中禁用 `--follow-tags`，方法是：`git config push.followTags false`

如果您的私钥受密码保护，您可能需要运行：

```bash
export GPG_TTY=$(tty)
```

在创建标签之前。

要创建标签，请使用以下命令：

```bash
git secure-tag <vx.y.z> <commit-sha> -sm "YYYY-MM-DD Node.js vx.y.z (<release-type>) Release"
```

<sup>commit-sha 是发布提交。您可以轻松地通过运行 `git rev-parse HEAD` 来获取它</sup>

`release-type` 为 “Alpha”、“Current” 或 “LTS”。对于 LTS 发布，还应包含发布代号。

```text
2019-10-22 Node.js v10.17.0 'Dubnium' (LTS) Release
```

对于 Alpha 发布，标签名包含完整的预发布版本号（参阅 [Alpha 发布](#alpha-releases-october-to-april)）：

```text
2026-10-28 Node.js v27.0.0-alpha.0.0.0 (Alpha) Release
```

标签 **必须** 使用您在项目 README 中列出的 GPG 密钥进行签名。

**注意**：此时请勿将标签推送到远程。

### 12. 为下一次发布做准备

在发布提案分支上，再次编辑 `src/node_version.h` 并：

* 将 `NODE_PATCH_VERSION`（或 alpha 发布的 `NODE_ALPHA_PATCH_VERSION`）递增一位。
* 将 `NODE_VERSION_IS_RELEASE` 改回 `0`。

使用以下提交消息格式提交此更改：

```text
正在处理 vx.y.z # 其中 'z' 是递增的补丁号

PR-URL: <您的发布提案 PR 的完整 URL>
```

对于 Alpha 发布，请使用完整的预发布版本号，例如 `Working on v27.0.0-alpha.1.0.1`。

这会将分支设置为生成带有下一个版本号 _和_ 预发布标签的 nightly 构建。

将您的发布提案分支合并到您正在发布的稳定分支中，然后将相应的暂存分支在其之上进行 rebase。

```bash
git checkout v1.x
git merge --ff-only v1.2.3-proposal
git push upstream v1.x
git checkout v1.x-staging
git rebase v1.x
git push upstream v1.x-staging
```

<details>
<summary>安全发布</summary>

对于安全发布，您还可以提前开始将发布合并到 `nodejs-private`
GitHub 组织中，方法与上述步骤相同：

```bash
git checkout v1.x
git merge --ff-only v1.2.3-proposal
git push private v1.x
git checkout v1.x-staging
git rebase v1.x
git push private v1.x-staging
```

一旦所有发布者都准备就绪，您就可以将每个分支推送到公共仓库。

</details>

### 13. 将发布提交 cherry-pick 到 `main`

```bash
git checkout main
git pull upstream main
git cherry-pick --strategy-option=diff-algorithm=patience v1.x^
```

Git 应该会停止，让您修复冲突。

撤销对 `src/node_version.h` 所做的所有更改：

```bash
git restore --source=upstream/main src/node_version.h
```

<details>
<summary>主版本发布</summary>

在 main 分支上，不要撤销对 `src/node_version.h` 所做的更改，而是编辑它并：

* 将 `NODE_MAJOR_VERSION` 加一。
* 将 `NODE_PATCH_VERSION` 和 `NODE_MINOR_VERSION` 重置为 `0`。
* 将 `NODE_ALPHA_MAJOR_VERSION`、`NODE_ALPHA_MINOR_VERSION` 和
  `NODE_ALPHA_PATCH_VERSION` 改回 `0`（`main` 应该已经是这种状态，发布提交会移除这些值）。
* 将 `NODE_VERSION_IS_RELEASE` 改回 `0`。

修改当前提交以应用这些更改：

```bash
git commit --amend
```

</details>

即使没有冲突，也要确保撤销对 `src/node_version.h` 所做的所有更改。`NODE_VERSION_IS_RELEASE` 必须为 `0`。

<sup>编辑 `src/node_version.h`，将 `NODE_VERSION_IS_RELEASE` 改回 `0`，然后 `git commit --amend`</sup>

如果 `doc` 中由于更新的 `REPLACEME`
占位符而出现冲突（当更改先前已合并到其他发布分支时会发生这种情况），请保留两个版本号。如果 YAML 字段不是数组，请将其转换为数组。

[有可能 `cherry-pick` 步骤最终会添加和/或更改不需要的行](https://github.com/nodejs/Release/issues/771)，请在确认/继续 cherry-pick 步骤之前验证 `doc/` 文件夹文件中的更改。

然后完成 cherry-pick 并将提交推送到上游：

```bash
git add src/node_version.h doc
git diff --staged src doc # 阅读输出以验证更改是否按预期显示
git cherry-pick --continue
make lint-md && make lint-cpp
git push upstream main
```

**请勿** 将“正在处理 vx.y.z”提交 cherry-pick 到 `main`。

<details>
<summary>安全发布</summary>

对于安全发布，您还需要将修复合并到 `main`
分支（如果适用）。通常，您可以 cherry-pick 与 `current` 安全发布中合并的相同提交，该提交应已包含元数据。

首先将补丁推送到 `private/main` 以检查 GitHub 操作是否通过，然后再推送到 `upstream/main` 会很有用：

```bash
git checkout main
git reset --hard upstream/main
git cherry-pick ... # 应用适用于 main 的补丁
git push private main # 先推送到 private main 运行 GitHub 操作
git push upstream main
```

</details>

### 14. 推送发布标签

在推广构建之前，请将标签推送到仓库。如果您尚未推送标签，则构建推广将无法正常工作。
使用以下命令推送标签：

```bash
git push upstream v1.2.3
```

_注意_：请勿在准备完成其余发布步骤之前推送标签。

### 15. 推广和签名发布构建

**签名发布标签的同一个人必须是推广构建的人，因为 `SHASUMS256.txt` 文件需要使用相同的 GPG 密钥进行签名！**

使用 `tools/release.sh` 来推广和签名构建。在此之前，您需要确保已加载正确的 ssh 密钥，否则您将看到以下内容：

如果您的 GPG 密钥受密码保护，您可能需要运行：

```console
$ export GPG_TTY=$(tty)
```

```console
# 检查发布...
Enter passphrase for key '/Users/<user>/.ssh/id_rsa':
dist@direct.nodejs.org's password:
```

可以使用 `ssh-add` 加载密钥：

```bash
# 将 node_id_rsa 替换为您命名的密钥
ssh-add ~/.ssh/node_id_rsa
```

或在运行时使用：

```bash
# 将 node_id_rsa 替换为您命名的密钥
./tools/release.sh -i ~/.ssh/node_id_rsa
```

您还可以通过定义 `NODEJS_RELEASE_HOST` 环境变量来指定要连接的不同 ssh 服务器地址：

```bash
# 将 proxy.xyz 替换为您打算使用的地址
NODEJS_RELEASE_HOST=proxy.xyz ./tools/release.sh
```

如果 `gpg` 无法自动选择密钥，您可以使用 `-a` 选项重试以启用交互式界面：

```bash
./tools/release.sh -a
```

> \[!TIP]
> 有时，由于机器过载或其他外部因素，<https://nodejs.org/dist/index.json>、<https://nodejs.org/dist/index.tab>
> 或 `SHASUMS256.txt` 上的文件可能未正确生成。
> 在这种情况下，您可以重复签名步骤以修复它。例如：`./tools/release.sh -s`。

运行 `tools/release.sh` 时将执行以下操作：

<details>

**a.** 从您的私钥中选择一个 GPG 密钥。它将使用类似于 `gpg --list-secret-keys` 的命令来列出您的密钥。如果您没有任何密钥，它将退出。如果您只有一个密钥，它将使用该密钥。如果您有多个密钥，它将要求您从列表中选择一个。确保使用与签名 git 标签相同的密钥。

**b.** 通过 SSH 登录服务器并检查可推广的发布以及工件列表。它将使用服务器上的 `dist-promotable` 命令来查找这些。系统将询问您是否要继续进行每个可推广的发布。如果需要推广的发布不止一个（不应该有），请确保只推广您负责的发布。

**c.** 通过 SSH 登录服务器并为给定发布运行推广脚本。服务器上的命令将类似于：`dist-promote vx.y.z`。在此步骤之后，发布工件将可供下载，并且将存在 `SHASUMS256.txt` 文件。但是，发布仍未签名。

**d.** 使用 `scp` 将 `SHASUMS256.txt` 下载到您计算机上的临时目录。

**e.** 使用类似于 `gpg --default-key YOURKEY --digest-algo SHA256 --clearsign /path/to/SHASUMS256.txt` 的命令对 `SHASUMS256.txt` 文件进行签名。
GPG 将提示您输入密码。签名文件将命名为 SHASUMS256.txt.asc。

**f.** 使用类似于 `gpg --default-key YOURKEY --digest-algo SHA256 --detach-sign /path/to/SHASUMS256.txt` 的命令输出您的公钥的 ASCII 编码版本。
GPG 将提示您输入密码。签名文件将命名为 SHASUMS256.txt.sig。

**g.** 将 `SHASUMS256.txt` 文件上传回服务器到发布目录。

</details>

**可以通过运行 `./tools/release.sh -s vX.Y.Z` 来仅签名发布。**

### 16. 检查发布

您的发布应可在 `https://nodejs.org/dist/vx.y.z/` 和
<https://nodejs.org/dist/latest/> 访问。检查相应的文件是否已到位。您可能需要检查二进制文件是否正常工作并具有正确的内部版本字符串。检查 API 文档是否可在 <https://nodejs.org/api/> 访问。检查发布目录文件是否在 <https://nodejs.org/dist/index.tab> 和 <https://nodejs.org/dist/index.json> 上正确。

### 17. 在 GitHub 上创建发布

* 转到 [新建发布页面](https://github.com/nodejs/node/releases/new)。
* 选择您之前推送的标签版本。
* 对于发布标题，从变更日志中复制标题。
* 对于描述，复制变更日志条目的其余部分。
* 如果您不发布最新的“Current”，请取消选中
  “设为最新发布”。
* 点击“发布发布”按钮。

### 18. 创建博客文章

当您推广新构建时，会自动触发一个构建，因此在几分钟内 nodejs.org 将会列出您的新版本作为最新发布，并且会创建一个博客文章草稿 PR。

这是由 `nodejs/node` 仓库中的 [`post-release.yml`][] 工作流驱动的，它会触发 `nodejs/nodejs.org` 上的 [`create-release-post.yml`][] 工作流。同一个工作流也会触发 `nodejs/release-cloudflare-worker` 仓库中的重定向更新。要使该版本在网站上完全可用，这两个步骤都必须完成。

如果 [`post-release.yml`][] 失败，**第一步应该是重新运行失败的操作**，而不是手动触发其他仓库中的工作流。跳过流程中的步骤可能会导致博客文章已发布，但发布文档尚不可用，或者 Cloudflare 重定向尚未更新。

如果重新运行后失败操作仍然失败，您可以手动触发以下两项：

1. `nodejs/nodejs.org` 仓库上的 [`create-release-post.yml`][] 工作流。
2. `nodejs/release-cloudflare-worker` 仓库上的 release worker 更新。

* 如果您想说一些重要的话，可以在主标题下方添加一个简短的说明，否则文本应准备好发布。

* 下载文件的链接将不完整，除非您等待 ARMv6 构建。任何缺失的下载旁边都会显示 `*Coming soon*`。您有责任在稍后拥有未完成的构建时手动更新它们。

* `SHASUMS256.txt.asc` 的内容位于帖子底部。更新 tarball 列表时，您需要复制/粘贴此文件的内容以反映这些更改。

* 始终在 [nodejs.org 仓库][] 上使用拉取请求。尊重网站团队，但您不必等待 PR 批准。

* 对 [nodejs.org 仓库][] 的基础分支 `main` 的更改将触发 nodejs.org 的新构建，因此您的更改应在推送几分钟后出现。您可以关注 [部署](https://github.com/nodejs/nodejs.org/deployments) 页面，查看构建何时完成并发布。

### 19. 公告

nodejs.org 网站将自动重建并包含新版本。要在社交媒体上宣布构建，请在官方 Slack 频道中 ping @nodejs-social-team。

Node.js 也可在 Bluesky 上使用，并且可以使用 [nodejs/bluesky](https://github.com/nodejs/bluesky) 仓库重新发布发布公告。

帖子内容可以很简单：

> v5.8.0 的 @nodejs 已发布：<https://nodejs.org/en/blog/release/v5.8.0/>
> …
> 这里有一些关于值得注意的更改的内容

您可以使用以下命令在 nodejs/bluesky 上为发布帖子创建 PR：

```bash
# 创建帖子 PR：
gh workflow run create-pr.yml --repo "https://github.com/nodejs/bluesky" \
  -F prTitle='vx.x.x 发布公告' \
  -F richText='Node.js vx.x.x 已发布。请查看博客文章：https://nodejs.org/…. 简而言之：

- 新功能
- …'

# 创建转推 PR：
gh workflow run create-pr.yml --repo "https://github.com/nodejs/bluesky" \
  -F prTitle='转推 vx.x.x 发布公告' -F postURL=…
```

<details>
<summary>安全发布</summary>

告知安全发布负责人发布已可用。

</details>

### 20. 庆祝

_以您喜欢的任何形式……_

## LTS 版本

### 将一个发布线标记为 LTS

使用 [`@node-core/utils`](https://github.com/nodejs/node-core-utils) 已自动化了将发布线标记为 LTS 的过程。

首先，检出将要被标记为 LTS 的发布线的暂存分支，例如：

```bash
git checkout v1.x-staging
```

接下来，确保你已安装 **`@node-core/utils`**：

```bash
npm i -g @node-core/utils
```

运行准备 LTS 发布命令：

```bash
git node release --prepare --startLTS
```

<details>
<summary>手动步骤供参考。</summary>

要将一个发布线标记为 LTS，必须对 `src/node_version.h` 进行以下更改：

* `NODE_MINOR_VERSION` 宏必须增加一
* `NODE_PATCH_VERSION` 宏必须设置为 `0`
* `NODE_VERSION_IS_LTS` 宏必须设置为 `1`
* `NODE_VERSION_LTS_CODENAME` 宏必须设置为为 LTS 发布选择的代号。

例如：
* `NODE_MINOR_VERSION` 宏必须增加一。
* `NODE_PATCH_VERSION` 宏必须设置为 `0`。
* `NODE_VERSION_IS_LTS` 宏必须设置为 `1`。
* `NODE_VERSION_LTS_CODENAME` 宏必须设置为为 LTS 发布选择的代号。

例如：

```diff
-#define NODE_MINOR_VERSION 12
-#define NODE_PATCH_VERSION 1
+#define NODE_MINOR_VERSION 13
+#define NODE_PATCH_VERSION 0

-#define NODE_VERSION_IS_LTS 0
-#define NODE_VERSION_LTS_CODENAME ""
+#define NODE_VERSION_IS_LTS 1
+#define NODE_VERSION_LTS_CODENAME "Erbium"

-#define NODE_VERSION_IS_RELEASE 0
+#define NODE_VERSION_IS_RELEASE 1
```

这些更改必须作为新的 semver-minor 发布的一部分进行。

更新变更日志以正确反映 **Current** 和 **Long Term Support** 之间的更改也是必要的，同时在其发布线变更日志文件中添加对当前 LTS 代号的引用。

`test/parallel/test-process-release.js` 文件也可能需要更新。

如果你无法运行自动化的 `@node-core/utils` 命令，并且你目前正在手动执行这些步骤，那么最好参考之前的 LTS 提案 PR，并确保涵盖了所有必需的更改。

</details>

### 更新发布标签

必须创建 `lts-watch-vN.x` issue 标签，并使用与该发布线的其他现有标签（例如 `vN.x`）相同的颜色。

如果发布线正从 Active LTS 转为 Maintenance，则必须删除 `backport-requested-vN.x` 标签。

### 将新代号添加到 nodejs-latest-linker

为了确保新 LTS 发布线可以使用下载 URL
（例如：<https://nodejs.org/download/release/latest-codename/>），你需要向
<https://github.com/nodejs/nodejs-latest-linker> 提交 PR，并在其 `./common.js`
文件中 `ltsNames` 映射所在的位置添加新 LTS 代号的新条目。

请务必联系 Build WG，以便确认新 URL 在 LTS 发布推广过程中可用。

### 更新 Release 仓库信息

将新的 LTS 代号添加到位于 <https://github.com/nodejs/Release> 仓库中的
`./README.md` 文件内的发布计划表中，同时将新的代号添加到同一仓库中的 `./schedule.json`
文件。

## 重大版本发布

切割新的 Node.js 重大版本发布的流程与切割次要版本或补丁版本发布存在一些差异。

### 时间安排

新的 Node.js 重大版本每年发布一次：

* 分支分出时间为 10 月。
* Semver-major 发布时间为 4 月。

重大版本发布应以发布月份的第三个星期二为目标日期。

重大版本发布不得推迟到发布月份之后。换句话说，重大版本发布不得推迟到 5 月。

@nodejs/releasers 会提前 3 个月征集发布负责人。

目前，此征集流程会在 `#nodejs-release-private` Slack 频道中自动进行。

下一次重大版本发布的日期应在当前版本发布后立即宣布（例如，13.0.0 的发布日期应在 12.0.0 发布后立即宣布）。

### 分支分出（10 月）

<a id="tracking-issue"></a>

#### 跟踪议题

在 [Release 仓库][Release repository]中创建标题为 `Prepare for vN` 的议题，列出准备此发布系列所需的拉取请求（例如工具更新或 Build 仓库中预期的资源）。随着拉取请求创建和合入，持续更新该议题。

#### 发布分支

在重大版本发布前大约 6 个月，应从 `main` 分支创建新的 `vN.x` 和 `vN.x-staging` 分支（其中 `N` 表示重大版本）。Alpha 版本应从 `main` 分支中获取提交并进行发布。第一版 Alpha 发布的目标日期应为上一条发布线升级为 LTS 状态的同一天。

如果在重大版本发布日期前一个月内，有 `SEMVER-MAJOR` 拉取请求合并到默认分支，则不得将其包含在新的重大版本暂存分支中，除非 Node.js 发布负责人团队对此达成共识。此措施旨在确保发布候选（RC）阶段具有更好的稳定性，该阶段大约在正式发布前两周开始。

新分支的推送会被仓库规则 [Require linear history][] 拒绝，因为创建分支时会检查其完整历史，而 `main` 包含 2015 年的合并提交。仓库管理员必须禁用此规则，推送分支，然后重新启用规则：

```bash
gh api -X PUT repos/nodejs/node/rulesets/714811 -f enforcement=disabled
git push upstream main:refs/heads/vN.x main:refs/heads/vN.x-staging
gh api -X PUT repos/nodejs/node/rulesets/714811 -f enforcement=active
```

通过限制此期间的 `SEMVER-MAJOR` 提交，我们可以留出更多时间进行全面测试，并降低发生重大故障的可能性。

#### 创建发布标签

必须创建以下问题标签：

* `vN.x`
* `backport-blocked-vN.x`
* `backport-open-vN.x`
* `backport-requested-vN.x`
* `backported-to-vN.x`
* `dont-land-on-vN.x`

标签描述可以从先前发布的现有标签复制。所有新标签的颜色必须相同，但必须与先前发布的标签不同。

#### 初始 Alpha 发布提案

应在发布前创建发布提案草稿。`vN.x-staging` 分支创建后，使用首个 Alpha 版本运行 [`create-release-proposal`][] 操作：

```bash
gh workflow run "Create Release Proposal" -f release-line=N -f release-date=YYYY-MM-DD -f release-version=N.0.0-alpha.0.0.0
```

也可以在本地运行：

```bash
git node release -S --prepare --newVersion=N.0.0-alpha.0.0.0
```

这会创建包含发布提交草稿的 `vN.0.0-alpha.0.0.0-proposal` 分支。该提交也会创建 `doc/changelogs/CHANGELOG_V{N}.md`，更新导航标题和根目录的 `CHANGELOG.md`，并以 `vN-1.x` 为基准生成变更日志，详见下文。开启发布提案前请审查这些更改。

通知 `@nodejs/npm` 团队在发布提案 PR 中知晓即将发布的版本。

##### 更新 `NODE_MODULE_VERSION`

`src/node_version.h` 中的此宏用于指示原生插件的 ABI 版本。它目前在社区中有两个常见用途：

* 确定编译原生插件时应使用的 API，例如，[NAN](https://github.com/nodejs/nan) 使用它为其封装的大部分内容构建兼容层。
* 确定下载原生插件预构建二进制文件时使用的 ABI，例如，[node-pre-gyp](https://github.com/mapbox/node-pre-gyp) 使用通过 `process.versions.modules` 暴露的此值，帮助确定安装时应下载的适当二进制文件。

一般规则是，在发生 _破坏性 ABI_ 变更时，以及发生非简单 API 变更时，都应递增此版本。相关规则尚未严格定义，因此如有疑问，请咨询具有更丰富相关经验的人，例如 NAN 团队成员。

当前使用的 `NODE_MODULE_VERSION` 值注册表维护在 <https://github.com/nodejs/node/blob/HEAD/doc/abi_version_registry.json>。

递增 `NODE_MODULE_VERSION` 时，应选择注册表中未列出的新值。同时，在提交中加入对注册表的修改，以反映新使用的值。确保发布提交移除正在准备的重大版本的 `-pre` 后缀。

从 Node.js 27 开始，破坏原生插件 ABI 且需要递增 `NODE_MODULE_VERSION` 的更改（例如 V8 更新）可以在发布系列的 Alpha 和 Current 阶段合入。这些更改在默认分支中仍应标记为 semver-major。将它们提升到发布系列时，只要在发布说明中明确记录 ABI 变更，就可以随 semver-minor 版本发布。

发布系列进入 LTS 后，强烈不建议引入破坏 ABI 的更改。仅当更改确有必要（例如修复安全问题），且无法在保持 ABI 兼容的情况下实现时，才应合入。不属于 LTS 系列所必需的破坏性更改（例如通过向结构体添加字段让诊断 API 公开更多信息）不符合此标准，应先改造为兼容性更改，才能合入。实际情况是，V8 在发布系列进入 LTS 后通常保持稳定，除特殊情况外不会有破坏 ABI 或 API 的更改。

此策略适用于依赖 V8、Node.js 或其他非 Node-API 原生接口的插件。需要保持跨 Node.js 版本的 ABI 稳定性的原生插件，仍建议使用 Node-API。

##### 变更日志

生成重大版本发布的变更日志比生成次要版本和补丁版本的变更日志更复杂一些。

###### 创建变更日志文件

在 `doc/changelogs` 目录中，创建一个新的 `CHANGELOG_V{N}.md` 文件，其中 `{N}` 是发布版本的重大版本号。遵循现有 `CHANGELOG_V*.md` 文件的结构。

必须更新所有 `CHANGELOG_V*.md` 文件中的导航标题，以包含新的 `CHANGELOG_V{N}.md` 文件。

文件创建后，必须更新根目录下的 `CHANGELOG.md` 文件，使其引用新创建的重大版本发布 `CHANGELOG_V{N}.md`。

###### 生成变更日志

要生成规范的重大版本发布变更日志，请使用 `branch-diff` 工具比较 `vN.x` 分支和 `vN-1.x` 分支（例如，对于 Node.js 12.0，我们会将 `v12.x` 分支与最新的 `v11.x` 分支进行比较）。确保本地的旧版本分支副本是最新的。

随后必须整理生成的变更日志中的提交：

* 从列表中移除所有发布提交
* 移除所有已回退的提交及其回退提交
* 将所有 SEMVER-MAJOR、SEMVER-MINOR 和 SEMVER-PATCH 提交分别整理到不同的列表中

```console
$ branch-diff upstream/vN-1.x upstream/vN.x --require-label=semver-major --group --filter-release --markdown # 获取所有 majors
$ branch-diff upstream/vN-1.x upstream/vN.x --require-label=semver-minor --group --filter-release --markdown # 获取所有 minors
$ branch-diff upstream/vN-1.x upstream/vN.x --exclude-label=semver-major,semver-minor --group --filter-release --markdown # 获取所有 patches
```

##### 更新预期资源

升级脚本会进行基本检查，以确认预期文件存在。

在 Build 仓库中创建一个拉取请求，为新的发布线添加预期文件列表。将其作为新文件 `v{N}.x`（其中 `{N}` 是发布版本的重大版本号）添加到[预期资源][]文件夹中。发布升级前，必须由[build-infra 团队][]成员将此变更部署到 Web 服务器。

<a id="alpha-releases-october-to-april"></a>

### Alpha 发布（10 月至次年 4 月）

从创建分支到发布 semver-major 版本期间，`vN.x` 系列会以 Alpha 版本发布。Alpha 版本可能包含 `SEMVER-MAJOR` 更改，这一点与 Current 和 LTS 系列不同。

<a id="versioning"></a>

#### 版本编号

Alpha 版本使用 `vN.0.0-alpha.X.Y.Z` 格式，其中 `X.Y.Z` 相对于上一个 Alpha 版本遵循[语义化版本规范][Semantic Versioning]，使用者可据此识别两个 Alpha 版本之间的更改类型。一个系列的首个 Alpha 版本为 `vN.0.0-alpha.0.0.0`。

按下列规则设置 `src/node_version.h` 中的 `NODE_ALPHA_*_VERSION` 宏，使 `NODE_MAJOR_VERSION` 保持为 `N`，`NODE_MINOR_VERSION` 和 `NODE_PATCH_VERSION` 保持为 `0`：

* 如果发布包含至少一个 `SEMVER-MAJOR` 提交，则递增 `NODE_ALPHA_MAJOR_VERSION`，并将 `NODE_ALPHA_MINOR_VERSION` 和 `NODE_ALPHA_PATCH_VERSION` 重置为 `0`。
* 否则，如果包含至少一个 `SEMVER-MINOR` 提交，则递增 `NODE_ALPHA_MINOR_VERSION`，并将 `NODE_ALPHA_PATCH_VERSION` 重置为 `0`。
* 否则，递增 `NODE_ALPHA_PATCH_VERSION`。

例如，`v27.0.0-alpha.0.0.0` 之后，如果发布包含 `SEMVER-MAJOR` 提交，则版本为 `v27.0.0-alpha.1.0.0`。Git 标签、发布提交的标题和变更日志条目都使用此完整版本号：

```text
2026-10-28, Version 27.0.0-alpha.0.0.0 (Alpha)
```

<a id="preparing-an-alpha-release"></a>

#### 准备 Alpha 发布

Alpha 发布从 `main` 获取提交，包括 `SEMVER-MAJOR` 提交。列出要合入 `vN.x-staging` 的提交时，请勿排除 `semver-major` 标签：

```bash
N=27 sh -c 'branch-diff v$N.x-staging upstream/main --exclude-label=dont-land-on-v$N.x,backport-requested-v$N.x,backport-blocked-v$N.x,backport-open-v$N.x,backported-to-v$N.x --filter-release --format=simple'
```

[`create-release-proposal`][] 操作和 `git node release --prepare` 根据提交标签计算下一个 Alpha 版本号。提案分支按完整版本号命名，例如 `v27.0.0-alpha.1.0.0-proposal`。

Alpha 发布与 Current 发布一样添加到 `doc/changelogs/CHANGELOG_V{N}.md`，并在变更日志表格中标记为 “Alpha”。将所有并非仅涉及内部实现、测试或文档的 `SEMVER-MAJOR` 提交列为重要变更。

Alpha 版本在 GitHub 上以预发布形式发布，因此不会标记为最新版。

`REPLACEME` 占位符会替换为完整的 Alpha 版本号（例如 `v27.0.0-alpha.1.0.0`）。

### Semver-major 发布（4 月）

#### 发布提案

应在发布前两周创建发布提案草稿，可使用带 `-f release-version=N.0.0` 参数的 [`create-release-proposal`][] 操作，也可以在本地运行：

```bash
git node release -S --prepare --newVersion=N.0.0
```

这会创建包含发布提交草稿（含变更日志草稿）的 `vN.0.0-proposal` 分支。

通知 `@nodejs/npm` 团队在发布提案 PR 中知晓即将发布的版本。

主版本发布提案应只包含一个发布提交。主版本发布前，所有 semver-major 更改都必须已随某个 Alpha 版本发布。错过 Alpha 阶段的 semver-major 更改将纳入下一个主版本系列。

##### 将发布线标记为“退出 Alpha”

要将发布线标记为稳定，必须对 `src/node_version.h` 进行以下修改：

* 移除 `NODE_ALPHA_MAJOR_VERSION`、`NODE_ALPHA_MINOR_VERSION` 和 `NODE_ALPHA_PATCH_VERSION`。

必须将 `doc/changelogs/CHANGELOG_V{N}.md` 和 `CHANGELOG.md` 中的 “Alpha” 标签更改为 “Current”。`git node release --prepare --newVersion=N.0.0` 同时更新两个文件。`git node release --promote` 会在将发布提交 cherry-pick 到 `main` 时递增 `NODE_MAJOR_VERSION`。

#### 生成重要变更

对于重大版本发布，所有并非严格属于内部、测试或文档相关的 SEMVER-MAJOR 提交都应列为重要变更。某些 SEMVER-MINOR 提交也可以根据具体情况列为重要变更。请自行判断。

在适用的情况下，加入 Alpha 版本中的重要变更。

### Snap

Node.js [Snap][] 包有一个“默认”设置，用于用户未指定发布线（在 Snap 术语中称为“track”）的安装。这应该更新为指向最近激活的 LTS。Node.js 构建基础设施团队的成员可以执行此切换。一旦新的 LTS 发布线已发布，就应该在 [Node.js Snap 管理仓库][] 上创建一个问题来请求执行此操作。

## 常见问题

由于 `tools/release.sh` 的工作方式，在发布过程中遇到一些错误是很常见的，因为它依赖于网络通信和机器的可用性。本节旨在指导发布者处理潜在的故障。

### 在发布过程中 dist-indexer 出错

```bash
node:events:491
      throw er; // 未处理的 'error' 事件
      ^

Error: read ECONNRESET
    at TLSWrap.onStreamRead (node:internal/stream_base_commons:217:10)
Emitted 'error' event on DestroyableTransform instance at:
    at ClientRequest.<anonymous> (/usr/lib/node_modules/nodejs-dist-indexer/node_modules/hyperquest/index.js:14:19)
    at ClientRequest.emit (node:events:513:28)
    at TLSSocket.socketErrorListener (node:_http_client:494:9)
    at TLSSocket.emit (node:events:513:28)
    at emitErrorNT (node:internal/streams/destroy:157:8)
    at emitErrorCloseNT (node:internal/streams/destroy:122:8)
    at processTicksAndRejections (node:internal/process/task_queues:83:21) {
  errno: -104,
  code: 'ECONNRESET',
  syscall: 'read'
}
```

典型解决方法：重新签名发布。

```bash
./tools/release.sh -s vX.Y.Z
```

[构建问题跟踪器]: https://github.com/nodejs/build/issues/new
[Node.js Snap 管理仓库]: https://github.com/nodejs/snap
[Release repository]: https://github.com/nodejs/Release
[Require linear history]: https://github.com/nodejs/node/rules/714811
[Semantic Versioning]: https://semver.org/
[Snap]: https://snapcraft.io/node
[`create-release-post.yml`]: https://github.com/nodejs/nodejs.org/actions/workflows/create-release-post.yml
[`create-release-proposal`]: https://github.com/nodejs/node/actions/workflows/create-release-proposal.yml
[`post-release.yml`]: https://github.com/nodejs/node/actions/workflows/post-release.yml
[构建基础设施团队]: https://github.com/orgs/nodejs/teams/build-infra
[预期资源]: https://github.com/nodejs/build/tree/HEAD/ansible/www-standalone/tools/promote/expected_assets
[nodejs.org 仓库]: https://github.com/nodejs/nodejs.org
