# Changelog

本项目的所有重要变更都记录在此文件中，格式基于 [Keep a Changelog](https://keepachangelog.com/zh-CN/1.1.0/)，版本号遵循 [Semantic Versioning](https://semver.org/lang/zh-CN/)。

## [Unreleased]

### 计划中

- 支持 StartTLS 的显式开关（当前通过 `smtpSecure: false` + 587 端口使用 STARTTLS）。
- 可选 HTML 正文模板（当前 HTML 由纯文本模板生成）。
- 按任务/执行 ID 的静默/重试策略。
- 审批提醒支持自定义变量扩展。

## [0.5.6] - 2026-12-27

### Changed

- 开发依赖对齐 DSH `0.4.0-rc.1`（`@deepseek-ai/dsh-*`），peer 范围补充 `^0.4.0-rc.1`；`pnpm typecheck` / `pnpm build` 通过。
## [0.5.5] - 2026-12-20

### Changed

- 开发依赖对齐 DSH `0.3.0-rc.4`（`@deepseek-ai/dsh-*`），peer 范围补充 `^0.3.0-rc.4`；`pnpm typecheck` / `pnpm build` 通过。
## [0.5.4] - 2026-12-13

### Fixed

- 适配 DSH `0.3.0` 的 Web 路由鉴权：插件 loopback 路由显式声明 `auth: 'anonymous'`，继续由 `isLoopbackRequest` 保护；修复 0.3.0 下状态、仪表盘、设置与测试邮件接口返回 `unauthorized`。
## [0.5.3] - 2026-12-13

### Changed

- 开发依赖对齐 DSH `0.3.0-rc.1`（`@deepseek-ai/dsh-*`），peer 范围补充 `^0.3.0-rc.1`；`pnpm typecheck` / `pnpm build` 通过。
## [0.5.2] - 2026-11-24

### Fixed

- 修复发送仪表盘「近 14 天趋势」的视觉错位：移除零值日的灰色占位条，改为统一基线；14 天视图展示每一天的日期标签，并补充成功/失败图例。
## [0.5.1] - 2026-11-22

### Changed

- 开发依赖对齐 DSH `0.2.2-rc.5`（`@deepseek-ai/dsh-*`），peer 范围补充 `^0.2.2-rc.5`；`pnpm typecheck` / `pnpm build` 通过。
## [0.5.0] - 2026-11-21

### Added

- 设置页新增发送仪表盘：累计/今日/近 7 天/近 30 天发送量、成功率、失败数、平均耗时，按通知类型、会话、收件人、发件账号细分，并展示近 14 天趋势与最近发送明细。
- 每封邮件（测试、对话完成、自动化任务、审批、提问）都会记录到 `~/.dsh/email-notify/stats.json`，最多保留 5000 条；仪表盘每 20 秒自动刷新。
## [0.4.8] - 2026-11-15

### Changed

- 开发依赖对齐 DSH `0.2.2-rc.3`（`@deepseek-ai/dsh-*`），peer 范围补充 `^0.2.2-rc.3`；`pnpm typecheck` / `pnpm build` 通过。
## [0.4.7] - 2026-11-08

### Changed

- 开发依赖对齐 DSH `0.2.2-rc.1`（`@deepseek-ai/dsh-*`），peer 范围补充 `^0.2.2-rc.1`；`pnpm typecheck` / `pnpm build` 通过。
## [0.4.6] - 2026-11-01

### Changed

- 开发依赖对齐 DSH `0.2.1-rc.5`（`@deepseek-ai/dsh-*`），peer 范围补充 `^0.2.1-rc.5`；`pnpm typecheck` / `pnpm build` 通过。
## [0.4.5] - 2026-10-25

### Changed

- 开发依赖对齐 DSH `0.2.1-rc.3`（`@deepseek-ai/dsh-*`），peer 范围补充 `^0.2.1-rc.3`；`pnpm typecheck` / `pnpm build` 通过。
## [0.4.4] - 2026-10-18

### Changed

- CI: 采用标准 npm 发布流程（`.github/workflows/publish.yml`，Node 24、tag 与 package.json 版本校验、OIDC trusted publishing + provenance），手动 `workflow_dispatch` 只做 dry-run。
## [0.4.3] - 2026-10-18

### Changed

- 设置页所有布尔控件与对话输入框左侧「邮件通知」改为同一个官方 Settings Switch 组件（36×20、`aria-checked`、主题 token、禁用/焦点样式）。
- **任务看板邮件退役**：停止轮询 `/api/task-board/state`，改为监听官方自动化任务（schedule）的 `user/message`、`turn/start`、`turn/end`。
- 新增 `automationNotifyEnabled`（默认 `true`）控制自动化任务完成邮件；任务执行轮次会抑制同一会话的对话完成邮件，任务结束后用户继续对话的会话通知恢复正常。
- 自动化任务复用任务通知模板，新增 `{{sessionName}}`、`{{scheduleId}}`、`{{occurrenceAt}}`、`{{prompt}}`、`{{taskCount}}` 变量。

### Fixed

- 修复设置保存后必须重启 Host 才生效的问题：设置桥在 `mutate` 成功后立即用最新 resolved value 刷新 notifier 与系统提示。

## [0.4.2] - 2026-10-17

### Changed

- 开发依赖对齐 DSH `0.2.1-rc.2`（`@deepseek-ai/dsh-*` 与 `@deepseek-ai/cordis@^4.0.5`），并保持 `0.1.1-rc.x` / `0.1.5-rc.x` / `0.2.0-rc.x` / `0.2.1-rc.x` 的 peer 兼容范围。
- `@deepseek-ai/schemastery` 升级到 `^3.18.5`，匹配 DSH 0.2.1 的 peer 要求。
- 使用 DSH `0.2.1-rc.2` 类型声明重新执行 `tsc --noEmit` 与构建；在 DSH `0.2.0-rc.2` 桌面运行时验证邮件通知、审批提醒与提问提醒。

## [0.4.1] - 2026-10-11

### Added

- **提问邮件提醒**：设置中新增「提问邮件提醒」（默认关闭），监听 `user-questions/request` waterfall，在等待用户回答 `ask_user_question` 时发送提醒邮件；正文包含问题、选项、会话名称与时间。
- 新增 `askNotifyEnabled`、`askSubjectTemplate`、`askBodyTemplate` 三个 volatile 字段。
- `/api/dsh-email-notify/approval/status` 诊断接口同时返回提问提醒的观察/发送计数与最近一次摘要。

### Changed

- 对话完成、审批提醒、提问提醒的主题与正文模板改用 `{{sessionName}}` 突出会话名称；`{{sessionId}}` 保留为会话属性写入正文。
- 插件公告文本同步说明提问提醒与会话名称。

### Fixed

- 修复通知邮件中的会话名称解析：优先读取 `ctx.sessionTitle`，不可用时回退到会话 ID。

## [0.4.0] - 2026-10-01

### Added

- **对话完成通知**：在对话输入框左侧（`conversation.input.left`）新增「邮件通知」开关，当前会话每完成一轮（`turn/end`）自动发送完成邮件。
- **审批邮件提醒**：设置中新增「审批邮件提醒」（默认关闭），监听 `approval/request` waterfall，在等待用户审批时发送包含审批提示内容的提醒邮件；可分别开关「工作区审批提醒」和「Auto review 转手动审批提醒」两种模式。
- 新增 `/api/dsh-email-notify/approval/availability` loopback 接口，用于向设置页暴露 auto review 插件是否可用；未安装/未启用官方 auto review 插件时不提供 Auto review 转手动审批提醒选项。
- 新增 `/api/dsh-email-notify/conversation-notify/describe` 与 `/api/dsh-email-notify/conversation-notify/set` 两个 loopback 接口，用于读取/写入按会话的开关状态。
- 开关状态持久化到 `~/.dsh/email-notify/notify-sessions.json`。
- 设置页从「Web UI 插件」子级迁移到 DSH 设置侧边栏的一级 `settings.section`。
- **通知模板独立化**：任务通知沿用原 `subjectTemplate`/`bodyTemplate`；新增对话通知与审批通知各自的主题/正文模板（`conversationSubjectTemplate`、`conversationBodyTemplate`、`approvalSubjectTemplate`、`approvalBodyTemplate`），默认值与当前格式一致。

### Changed

- `EmailNotifier.applyConfig` 仅在 `enabled && watchTaskBoard` 时启动轮询定时器；仅使用对话完成通知时不再空转任务看板轮询。
- **修复测试邮件/模板渲染报 `source.replace is not a function`**：DSH 0.2 的 `.volatile()` Config 字段以带 `get()` 的冻结引用传入，插件现在会先展开这些引用再渲染模板、解析端口与配置。
- 更新插件公告文本，向 Agent 说明对话开关与一级设置页。
- `src/client/index.ts` 增加 `conversation.input.left` 的 SlotMap 类型补丁；`src/index.ts` 增加 `session/event` 与 `approval/request` 的 Cordis Events 类型补丁，修复 `tsc --noEmit`。
- `EmailNotifyConfig` 新增 `approvalNotifyEnabled`、`approvalNotifyWorkspace`、`approvalNotifyAutoReview` 三个 volatile 字段。
- 审批提醒模式名称改为「工作区审批提醒」与「Auto review 转手动审批提醒」，避免与 auto review 本身的开关混淆。
- 审批提醒邮件正文改为更易读的通知格式；邮件 HTML 统一由渲染后的纯文本生成，模板改动会同时反映到纯文本与 HTML 正文。
- 任务通知模板字段名在设置页改为「任务通知主题模板 / 任务通知正文模板」，避免与对话、审批模板混淆。
- 审批提醒新增 `approval/asked` 会话事件兜底路径（延迟 500ms，瀑布路径优先），并在设置桥之外新增 `GET/POST /api/dsh-email-notify/approval/status` 诊断接口，暴露已观察/已发送计数与最近一次审批摘要。
- 中英文案与 README 对齐新功能。

## [0.3.0] - 2026-09-30

### Added

- **兼容 DSH `0.2.0-rc.x` 与官方桌面端**：同一份构建现在覆盖 `0.1.1-rc.x` / `0.1.5-rc.x` / `0.2.0-rc.x` 三代运行时，切换运行时不需换插件版本。

### Changed

- **设置接缝三代表探测**：0.2 的 `SettingsForms` 走 `configure({ auto: false })`（命名空间即 profile entry Config，并关掉自动生成页），旧版依次回退 `installSection` / `register`。
- `Config` 的 13 个字段全部标记 `.volatile()`：0.2 只把这些字段投影成可编辑表单；该标记在旧接缝上无副作用。
- schema 依赖由 `schemastery` 换成 `@deepseek-ai/schemastery`（与运行时加载 Config 的包一致）。
- `src/routes.ts` 不再 import 0.2 已移除的 `SettingsProvider`，改用本地 `SettingsBridge`/`SettingsBridgeView` 结构类型，`sctx.settings` 在调用点显式转型。
- 设置冲突判定改为「类 + `code === 'SETTINGS_CONFLICT'`」：插件自带的 dsh-settings 副本与宿主抛错的副本不是同一份，单靠 `instanceof` 会漏判（同时修掉 0.1.5 上的同类隐患）。
- 客户端 `SettingsScope`/`SettingsScopeSnapshot` 类型本地化（0.2 已改名 `ConfigForm`/`ConfigFormSnapshot`，成员一致）。
- 对等依赖范围扩到 `^0.1.1-rc.2 || ^0.1.5-rc.2 || ^0.2.0-rc.2`；构建期新增 `zustand@4.4.7`、`immer@10.2.0`（内联快照存储）。

### Verified

- 0.1.5-rc.2 / 0.2.0-rc.2 双份 `tsc --noEmit` 与构建通过。
- 隔离 `DSH_HOME` 下用 0.2 运行时启动 web profile：插件加载无报错，`POST /api/dsh-email-notify/settings/describe` 返回完整 schema 与 `value`/`base`/`user`/`secrets`；测试邮件路由按预期返回「配置不完整」。

## [0.2.0] - 2026-09-17

### Added

- **兼容 DSH 0.1.5-rc.x**：同一份构建现在同时支持 DSH `0.1.1-rc.x` 与 `0.1.5-rc.x` 两代运行时，升级 DSH 前后都不需要更换插件版本。

### Changed

- 浏览器端不再依赖 DSH 客户端运行时包：快照存储 `createSnapshotStore` 改为随插件打包，`lib/client.js` 的运行时依赖只剩 Web 外壳内置的 `react` 与 `react/jsx-runtime`。原 `@deepseek-ai/dsh-client-runtime` 自 DSH 0.1.2 起被上游移除，`@deepseek-ai/dsh-client-store` 是 0.1.5 才有的平台模块，内联后两代外壳都能加载。
- 客户端类型来源迁移：`ClientContext` 改用 `@deepseek-ai/cordis`，`SettingsScope` / `SettingsScopeSnapshot` 改用 `@deepseek-ai/dsh-client-ui-settings/client`（`ctx.slots` 的类型增补由 `@deepseek-ai/dsh-client-ui-renderer/client` 提供）。
- 宿主端设置接缝改为运行时探测：DSH 0.1.5 用 `settings.installSection(owner, ns, schema, entry, hooks)`；旧版回退到 `settings.register(ns, schema, { base })` 的等价接线，与上游已移除的自由函数 `installSettingsSection` 行为一致（同样的 `setSource` 时机、`onChange` 触发点与卸载保护）。
- 设置命名空间常量 `EMAIL_NOTIFY_SETTINGS_NAMESPACE` 现在是普通字符串 `'email-notify'`（上游移除了 `settingsNamespace()` 校验函数，该 id 本身合法）。
- 浏览器端设置作用域补齐 0.1.5 契约新增的 `mutate(ops, expectedRevision)`：直接复用既有桥接写路径（`/api/dsh-email-notify/settings/mutate` 本就接受 `ops` 数组），`set` / `unset` 行为不变。
- 依赖声明：`dsh.client.inject` 收敛为两代都存在的 `@deepseek-ai/dsh-client-ui-settings` 与 `@deepseek-ai/dsh-client-locale`；`@deepseek-ai/dsh-*` 对等依赖范围为 `^0.1.1-rc.2 || ^0.1.5-rc.2`，`@deepseek-ai/cordis` 为 `^4.0.1`。

### 兼容性说明

- 功能、配置字段与行为完全不变：设置卡片、SMTP 发送、任务看板轮询、已通知执行 ID 记录（`~/.dsh/email-notify/seen.json`）都与 0.1.0 一致。
- 自托管设置桥 `/api/dsh-email-notify/settings/*` 仍只接受 loopback 请求。

## [0.1.0] - 2026-08-22

### Added

- 初始版本。
- 轮询任务看板 Host API，任务执行成功、失败或取消后通过 SMTP 发送邮件。
- 首轮轮询作为基线，不补发历史已完成任务；已通知执行 ID 持久化到 `~/.dsh/email-notify/seen.json`，重启不重复发送。
- Web GUI 设置卡片（设置 → 插件 → 邮件通知）：SMTP 服务器/端口/SSL、发件邮箱、授权码、收件人、主题与正文模板。
- 「发送测试邮件」按钮，配置完成后一键验证。
- 向 Agent 系统提示注入插件说明（可关闭）。
- 所有 API 仅接受 loopback 请求，保护授权码等敏感配置。

[Unreleased]: https://github.com/MCviseron/dsh-email-notify/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/MCviseron/dsh-email-notify/releases/tag/v0.3.0
[0.2.0]: https://github.com/MCviseron/dsh-email-notify/releases/tag/v0.2.0
[0.1.0]: https://github.com/MCviseron/dsh-email-notify/releases/tag/v0.1.0
