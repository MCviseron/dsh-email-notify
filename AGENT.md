# AGENT.md

本文件是本仓库的内部协作规则，不随 npm 包发布。

# 工作流程

收到修改指令后，按以下九步执行。逐条固定，保留原意与括注，不得删减。

1. 收到修改指令，开始修改。
2. 修改完成后，代码级别检测。
3. 若要求了实机测试则进行实机测试。
4. 根据发布纪律。执行发布分级。（仅分级）
5. 梳理所有文档
6. 根据分级的发布级别。进行发布（推送+tag）或本地暂存。（明确npm发布是随tag的trustpublish）
7. GitHub Release 由 CI 自动补全（publish.yml 在 npm 校验通过后按 CHANGELOG 生成；已存在则跳过）。需要镜像同步时可 npm PUT；断网或补录历史版本时用 gh 兜底。
8. 等待检测npm发布成功。
9. 输出。

## 发布纪律（分级）

- **修复类补丁版（0.1.x）**：可直接发布，无需询问。
- **新增功能的大版本（0.2.0 等）**：必须先征得用户同意才能发布。

## 配套约定

- npm 发布随 tag 触发（GitHub Actions 的 trusted publishing，OIDC，无 token）。
- GitHub Release **由 CI 自动创建**（tag → publish.yml → 校验 npm 成功 → 从 CHANGELOG 提取正文 → gh release create，已存在则跳过）；本地 gh 仅作兜底。
- 每个已发布版本都应有对应的 GitHub Release（用 `gh` 补全）；release 正文从 `CHANGELOG.md` 对应版本段落提取，**不再放桌面文件**；历史上已放到桌面的 release 文件在发布完成后可删除。
- **文档与版本一致**：凡随 npm 包发布的文档（README / RESTORE / CONTRACT / FAQ / COMPAT-REPORT 等）一旦改动，必须随一个 patch 版本发布，使 npm 包内 docs 与仓库 tag 保持一致；**不允许把无版本的 doc commit 留在 main**。纯内部、不进包的文件（如 AGENT.md）不受此限。
