# MITNA-Guard · 社区黑名单 / Community denylist

[MITNA-Guard](https://github.com/MIT-NC/MITNA-Guard) · [查看当前名单 / Current list](guard-denylist.json) · [提交或申诉 / Report or appeal](https://github.com/MIT-NC/guard-denylist/issues/new?template=review.yml) · [English](#english)

任何人都可以提议添加、移除或更正账号。**提交不等于列入名单。** 维护者核对证据并将变更合并到 `main` 后，Guard 官方客户端在下一次成功核验时才会使用新名单。名单只影响官方客户端恢复文件的流程，无法封禁 GitHub 账号或收回已交付的文件。

## 如何提交

- **只想提供线索，或需要申诉**　填写[公开审核表](https://github.com/MIT-NC/guard-denylist/issues/new?template=review.yml)，无需改代码。申诉时附上原 PR 或 Issue，指出错误并给出可复核的依据。
- **熟悉 GitHub 的贡献者**　打开 [guard-denylist.json](guard-denylist.json)，点击铅笔图标，按提示在自己的分支或 fork 中编辑。只改 `denied` 数组，向本仓库的 `main` 提交 Pull Request（PR），在正文填写模板。每次聚焦一个账号，方便复核。

### 名单格式

在浏览器打开 `https://api.github.com/users/USERNAME`，把 `USERNAME` 换成账号名，核对返回的 `login` 和数字 `id`。也可以运行 `gh api users/USERNAME --jq '{login,id}'`。以下仅演示字段格式，数字不是待列入的账号。

```json
{
  "denied": [123456, 789012]
}
```

在原文件内增删对应的**正整数**，不要把示例覆盖到文件上。保留其他 ID 和 `schema`、`repositoryId`、`issuedAt`、`expiresAt`。不要重复、加引号或使用用户名、组织 ID、网址、备注、证据链接。移除最后一项时保留 `"denied": []`。

### 证据怎么交

1. 写明账号主页、数字 ID、发生时间和时区、可核查的具体行为，以及它与 Guard 分发或相关许可限制的关系。优先链接原始公开记录，如官方公告、具体提交或公开讨论的固定链接。区分你看到的事实和你的推测。
2. **截图或照片直接贴在 Issue 或 PR 正文里。** 在本地裁剪并永久遮盖无关内容，导出 PNG 或 JPG，移除位置等元数据。上传前重新打开成品检查，再粘贴或拖入编辑框。等上传完成后点 Preview，给每张图写一句说明，标出它印证的事实。详见 [GitHub 附件指南](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/attaching-files)。
3. **这里是公开仓库，附件也会公开。** 请勿提交登录码、令牌、私人聊天、个人联系方式、无关人员的姓名或面部、未经许可的内容。不要把证据提交进 Git 历史。若无法安全公开，只说明有哪一类材料，请维护者先确认适合的私下沟通方式，暂勿上传原件。

维护者会核对账号归属、记录来源和上下文。截图只能作为佐证。仅凭用户名、头像、使用 Claude 或未经证实的指控，不足以列入名单。证据不足时可以补充，误列时可提出移除申请。请勿对被提议的账号进行骚扰。

## English

Anyone can request an addition, removal, or correction. **A submission does not block an account.** Maintainers review the evidence and merge approved changes into `main`. The official Guard client applies the list at the next successful check. The list cannot suspend GitHub accounts or revoke files already delivered.

### Submit a report or an appeal

- **No code required.** Use the [public review form](https://github.com/MIT-NC/guard-denylist/issues/new?template=review.yml). For appeals, link the original PR or issue and explain the error with supporting evidence.
- **To propose a patch**, edit [guard-denylist.json](guard-denylist.json) on a branch or fork. Change only `denied`, open a pull request against `main`, and complete the template. Focus on one account per request.

Replace `USERNAME` in `https://api.github.com/users/USERNAME` with the GitHub login, or run `gh api users/USERNAME --jq '{login,id}'`. Check both the login and the numeric user ID. Add or remove a positive integer in the existing array, for example `"denied": [123456, 789012]`. These numbers are illustrative. Preserve the other IDs and all metadata. No duplicate IDs, strings, organization IDs, comments, evidence links, or extra fields. Use `"denied": []` for an empty list.

### Evidence and privacy

1. Include the account URL and numeric ID, date and time with time zone, what happened, and how it relates to Guard distribution or the applicable license. Prefer public primary sources such as official statements, commit links, or discussion permalinks. Separate observations from inferences.
2. **Paste or drag a redacted PNG or JPG into the issue or PR description.** Crop it locally, permanently cover sensitive details, remove location metadata, and reopen the exported image to check it. Wait for the upload, preview it, and caption each image with what it shows. See [GitHub’s attachment guide](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/attaching-files).
3. **This repository and its attachments are public.** Keep evidence out of Git history. Never post credentials, login codes, private conversations, contact details, bystanders’ names or faces, or material you cannot share. If public disclosure is unsafe, describe only the type of evidence and wait for a maintainer to agree on a private channel before sharing originals.

Maintainers check account ownership, sources, and context. A screenshot alone, a username, an avatar, use of Claude, or an unverified allegation is insufficient for listing. You can provide more evidence or appeal a mistaken listing. Do not harass anyone involved.
