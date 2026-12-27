# 安全发布流程

安全发布流程涵盖规划/实施一次安全发布所需的步骤。本文档会复制到下一次安全发布的描述中，并用于跟踪发布进度。它包含 _**类似这样 的文本**_，这些内容会在发布过程中被替换为所描述的信息。

## 安全发布负责人

对于每一次安全发布，都会有一位安全负责人负责协调本流程中列出的步骤。安全负责人通过在 TSC 仓库中创建 issue 进行提名，并通过常规的 TSC 共识流程获得批准。一旦获批，他们将获得执行本流程中所列步骤所需的全部资源访问权限，具体见 [安全负责人入职/离职流程](security-steward-on-off-boarding.md)。

当前的安全负责人记录在 Node.js 主仓库的 [README.md](https://github.com/nodejs/node#security-release-stewards) 中。

| 公司                     | 人员            | 发布日期       |
| --------------------------- | ---------------- | ------------ |
| NearForm                | Matteo          | 2021年10月12日  |
| Datadog                 | Bryan           | 2022年1月10日  |
| RH 和 IBM              | Joe             | 2022年3月18日  |
| NearForm                | Matteo / Rafael | 2022年7月7日  |
| Datadog                 | Vladimir        | 2022年9月23日  |
| NodeSource              | Juan            | 2022年11月4日  |
| RH 和 IBM              | Michael         | 2023年2月16日  |
| NearForm                | Rafael          | 2023年6月20日  |
| NearForm                | Rafael          | 2023年8月9日  |
| NearForm                | Rafael          | 2023年10月13日  |
| NodeSource              | Rafael          | 2024年2月14日  |
| NodeSource              | Rafael          | 2024年4月3日  |
| NodeSource              | Rafael          | 2024年4月10日  |
| NodeSource              | Rafael          | 2024年7月8日  |
| NodeSource              | Rafael          | 2025年1月21日  |
| NodeSource              | Rafael          | 2025年5月14日  |
| NodeSource              | Rafael          | 2025年7月15日  |
| HeroDevs 和 NodeSource | Marco / Rafael  | 2026年1月13日  |
| NodeSource              | Rafael          | 2026年3月24日  |
| Platformatic            | Antoine         | 2026年6月18日  |
| NodeSource              | Rafael          | 2026年7月29日  |
| NodeSource 和 Platformatic | Rafael / Antoine | 2026年10月21日 |
| Platformatic | Antoine | 2026年11月11日 |
| Platformatic | Antoine | 2026 年 12 月 9 日 |
| Datadog                     | Bryan            |              |
| IBM                         | Joe              |              |
| Platformatic                | Matteo           |              |
| NodeSource                  | Juan             |              |

## 规划

* [ ] 1\. **生成下一次安全发布 PR**
  * 在 [security-release][] 仓库中运行 `git node security --start`。
  * 该命令会在 `security-release/next-security-release` 文件夹中生成一个新的 `vulnerabilities.json` 文件，其中包含已选定要发布的 HackerOne 报告。
  * 它还会创建用于管理安全发布的 pull request。

* [ ] 2\. **审查报告：**
  * 可以使用以下命令添加或移除报告：
    * 在 HackerOne 中使用 "summary" 功能。示例 [2038134](https://hackerone.com/reports/2038134)
    * `git node security --add-report=report_id`
    * `git node security --remove-report=report_id`
  * 请务必在发布日期之前提醒 Node.js TSC 团队审查这些 PR。
    * 如果已妥善沟通，添加对报告主题有专业知识的个人也是可行的选择，需同时告知 nodejs/security 和 TSC。

* [ ] 3\. **分配严重性并撰写团队摘要：**
  * [ ] 在 HackerOne 上为 `vulnerabilities.json` 中选定的报告分配严重性并撰写团队摘要。
  * [ ] 如果报告针对的是 Node.js 依赖项，例如 `undici` 或 `llhttp`，请务必更新 HackerOne 上的 `DEPENDENCY` 自定义字段。
  * 运行 `git node security --sync`，以更新 `vulnerabilities.json` 中的严重性和摘要。

* [ ] 4\. **申请 CVE：**
  * 使用 `git node security --request-cve` 为这些报告申请 CVE。
  * 在申请 CVE 之前，请确保 CI 处于绿色状态。
  * 通过 [此 issue](https://github.com/nodejs/security-wg/issues/1419) 检查是否需要为自上次安全发布以来变为 EOL 的任何版本签发 CVE。
  * 若在 `.ncurc` 中设置 `cve_source: openjs-cna`，CVE 编号将通过 [OpenJS Foundation CNA](#post-release)[] 预留。两种方式都会将保留的编号更新到 HackerOne 报告。需要监督的漏洞类别会等待 CNA 协调员确认，命令会在 `vulnerabilities.json` 中保存待处理请求，重新运行即可继续。随后由 [security-release][] 仓库向 MITRE 发布，参见[发布后]。

* [ ] 5\. **选择或更新发布日期：**
  * 就计划中的发布日期达成一致。
  * [ ] 使用 `git node security --update-date=YYYY/MM/DD` 来选择或更新发布日期。
  * 这样在需要时可以灵活推迟发布。

* [ ] 6\. **招募发布志愿者：**
  * 为即将到来的安全发布在受影响的发布分支上招募志愿者。
  * 确保将 nodejs-private（vN.x）分支与 nodejs/node 同步。
  * **重要：** 确保所有 backport 提交都在提交信息中包含 `PR-URL` 元数据。这是安全发布自动化所必需的。

* [ ] 7\. **准备发布前和发布后博客文章：**
  * [ ] 使用 `git node security --pre-release` 创建发布前博客文章。
  * [ ] 使用 `git node security --post-release` 创建发布后博客文章。

## 公告（计划发布日期前一周）

* [ ] 1\. **发布前博客文章：**
  * 在 `nodejs/nodejs.org` 仓库中发布发布前博客文章。

* [ ] 2\. **发送发布前公告：**
  * 通知社区即将到来的安全发布：

    * [ ] `git node security --notify-pre-release`
      除下面列表中注明的项外，这将自动创建通知所需的 issue 和邮件。
    * [docker-node](https://github.com/nodejs/docker-node/issues)
    * [build-wg](https://github.com/nodejs/build/issues)
    * [ ] （尚未自动化 - 请手动执行）[Google Groups](https://groups.google.com/g/nodejs-sec)
      * 邮件：notify <oss-security@lists.openwall.com>
    * [ ] （尚未自动化 - 请手动执行）在 OpenJS Slack 的 nodejs-social 频道发帖，请求转发该博客文章。

    ```text
    安全发布预告：

    We will release new versions of <add versions> release lines on or shortly
    after Day Month Date, Year in order to address security vulnerabilities.
    The highest severity issue fixed in this release is <add max severity>.

    https://nodejs.org/en/blog/vulnerability/month-year-security-releases/
    ```

    我们特别要求，除发布者和参与该安全发布工作的安全负责人之外的协作者，在 Node.js 的推文发出之前不要发推或公开宣传该发布。我们经常看到在发布尚未完成前就发出的推文，这可能会让等待发布的人感到困惑，并削弱发布者为交付该发布所付出的努力。

如果该安全发布只包含 OpenSSL 更新，请考虑在发布前公告中添加以下内容：

```text
由于此次安全发布只会包含 OpenSSL 的更新，如果你使用的 Node.js 版本属于某个使用系统安装 OpenSSL 的发行版，这个 Node.js 安全更新可能不适用于你；相反，你可能需要更新系统中的 OpenSSL 库。请查看安全公告以获取更多信息。
```

## 发布日

* [ ] 1\. **发布：**
  * 确认所有发布提案（test-V8、CITGM 等）的 CI 都是绿色的。
  * 按照 [发布流程](https://github.com/nodejs/node/blob/main/doc/contributing/releases.md) 执行。

* [ ] 2\. **发布后续博客文章：**
  * 在 `nodejs/nodejs.org` 仓库中发布发布后博客文章。

* [ ] 3\. **通知社区：**
  * 通知社区安全发布已经完成：
    * [ ] Slack：`#nodejs-social`
    * [ ] [docker-node](https://github.com/nodejs/docker-node/issues)
    * [ ] [build-wg](https://github.com/nodejs/build/issues)
    * [ ] 邮件：通知 [Google Groups](https://groups.google.com/g/nodejs-sec)
      * 转发到 <oss-security@lists.openwall.com>。

## 发布后

* [ ] 1\. **清理：**
  * [ ] `git node security --cleanup`。此命令将：
  * 更新 next-security-release 文件夹
  * 关闭所有标记为 `Security Release` 的 PR 和 backport。
  * 关闭 HackerOne 报告：
    * 关闭已解决（Resolved）
    * 请求披露（Request Disclosure）
    * 请求发布 HackerOne 保留的 CVE。_若由 OpenJS Foundation CNA 保留 CVE，请按下一步处理。_
    * 如果报告者不接受披露，请遵循此流程：
      删除引用文本框中的原始报告引用，并插入你希望附加到该 CVE 的公开 URL。
      然后取消勾选 HackerOne 页面底部的 Public Disclosure 复选框。
      ![HackerOne CVE 表单截图](https://github.com/nodejs/node/assets/26234614/e22e4f33-7948-4dd2-952e-2f9166f5568d)
  * 将漏洞的机器可读 JSON 描述提交 PR 到 [core](https://github.com/nodejs/security-wg/tree/HEAD/vuln/core)
    漏洞数据库。
  * [ ] 在 [Security Release Stewards](https://github.com/nodejs/node/blob/HEAD/doc/contributing/security-release-process.md#security-release-stewards) 中将自己添加为负责人。

* [ ] 2\. **向 MITRE 发布 CVE（仅适用于 OpenJS Foundation CNA 流程）：**
  * 若 `cve_source` 为 `hackerone`（默认），请跳过此步骤。HackerOne 会在披露时自动发布到 MITRE。
  * 合并 [security-release][] 仓库中的安全发布拉取请求，会触发其 `Publish CVEs` 工作流。该工作流会通过 OpenJS Foundation CNA 发布 `vulnerabilities.json` 中列出的所有已预留 CVE，无需手动执行。
  * 工作流会等所有修补版本出现在 <https://nodejs.org/dist/> 后才发布，因此应在版本可用后检查记录，按原定时间合并拉取请求。
  * [ ] 检查工作流运行摘要。运行失败时，会在 `security-release` 仓库打开问题，指派给 CNA 协调员和合并人，列出需转达给 OpenJS CNA 的各条 CVE 详情。
  * 运行成功后约 15 分钟，记录会出现在 <https://www.cve.org/>。

## 添加安全回退选项

为修复重要的安全漏洞，现有 LTS 版本线中允许引入破坏性变更。当进行了破坏性变更时，提供一个可恢复原始行为的命令行选项非常重要。

现有的 Node.js 代码库支持命令行选项 `--security-revert`，并且已经有样板代码便于为特定 CVE 添加该功能。

要为某个 CVE 添加回退选项，例如 `CVE-2024-1234`，只需将这一行添加到
[`node_revert.h`](https://github.com/nodejs/node/blob/main/src/node_revert.h)

```c
  XX(CVE_2024_1234, "CVE-2024-1234", "Description of cve")
```

这将允许轻松检查是否已请求回退。

在 JavaScript 代码中可以这样检查：

```js
if (process.REVERT_CVE_2024_1234);
```

在 C/C++ 代码中可以这样检查：

```c
IsReverted(SECURITY_REVERT_CVE_2024_1234)
```

从命令行，用户可以使用如下 `--security-revert` 选项请求回退：

```console
node --security-revert=CVE-2024-1234
```

如果有多个安全回退，则可以使用多个 --security-revert 实例。例如：

```console
node --security-revert=CVE-2024-1234 --security-revert=CVE-2024-XXXX
```

## 出现问题时

### 修复不完整

当某个 CVE 被报告为已在安全版本中修复，但后来发现该修复并不完整时，应使用一个新的 CVE 来覆盖后续修复。这是最佳实践，也可以避免产生混淆——例如，用户可能会认为他们通过升级 Node.js 版本已经修补了原始 CVE，而之后我们又更改了该 CVE 的 `fixed in` 值。

### 更新 CVE

对于由 HackerOne 分配的 CVE，按以下步骤更正信息：

* 前往程序中的 “CVE IDs” 部分
  部分（<https://hackerone.com/nodejs/cve_requests>）
* 点击 “Request a CVE ID” 按钮
* 输入需要更新的 CVE ID
* 在表单中包含所有需要更新的详细信息
* 提交请求

对于由 OpenJS Foundation CNA 分配的 CVE，请更正 [security-release][] 仓库中的 `vulnerabilities.json`，并请 OpenJS CNA 协调员更新记录。自动更新机制还在规划中，参见该仓库 README。

[OpenJS Foundation CNA]: https://github.com/openjs-foundation/security-advisories
[security-release]: https://github.com/nodejs-private/security-release
