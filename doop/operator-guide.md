# Doop Operator Guide

## 切换后如何使用

- **小队任务：** 把 Issue 分配给 **NIGHTSHIFT**。@trigger 仍是唯一路由器；设计系统 / UX / components 任务会自动路由到 `@doop`。
- **单一设计任务：** 范围明确且只需设计负责人时，可直接指派给 `doop`，它拥有状态端到端。
- **一次性查看：** 在评论里 `@doop` 提问；不改变负责人和状态。
- `sigma` 已归档并从 NIGHTSHIFT 移除；它不是路由目标。不要同时 @sigma 和 @doop 处理同一任务。

## 一份好的设计 Issue 应写什么

- 目标、用户与成功标准；所在项目/仓库与 Doop Canvas ID/URL；
- 需要新增/修改的界面、状态、组件、Token/主题与验收标准；
- 数据分类：是否允许进入 Doop；是否允许任何 PNG/JPG 公开导出；
- 哪些结果必须落到代码/Storybook；哪些只做 Doop 设计；
- 期望的 Doop 交付：Canvas/Frame ID、内嵌 PDF、获批截图/导出、Token Diff、设计 QA 结果。

## 审查 Doop 交付

- 检查 Doop Canvas/Frame ID、截图/内嵌 PDF/获批导出证据、Token/主题 Diff、组件/状态/焦点顺序和未解决评论。
- `sigma` 的旧职责已由 `doop` 承接：设计系统、组件标准、Storybook、系统级可访问性、设计评审；不要因为换了画布就降低验收标准。
- 如果 Doop 无法保证链接私密：`/i/<frameId>.png|jpg`、`/a/<assetId>.<ext>`、`export_frame` PNG/JPG 均是免认证公开 URL；要求私密时改用内嵌 PDF 或受控网络/身份代理方案。
- 只有 Operator 确认后关闭 `done`；merge 仍由 Operator 执行。

## 批准与安全

- 删除 Canvas/Frame/组件/Token/Guideline、公开分享、上传素材/字体、生成图片、导入网页、创建 Webhook 或任何外部副作用，必须在线程明确批准。
- 不在 Issue/评论/Prompt 中粘贴 Doop Agent Key、数据库密码、SMTP 密码或其他凭据。
- Doop Key 只存在于 Multica 只写 MCP 配置/受保护密钥存储；暴露后立即在 Doop **Settings → Agent keys** 撤销并重配。
- Doop PostgreSQL 留在私网；限制 `/healthz/renderer`、`/healthz/store` 到运维网络。

## 监控与备份

- 探测：`GET /healthz`。
- 渲染：`GET /healthz/renderer`，关注 Chromium 失败/队列堆积。
- 存储：`GET /healthz/store`，关注 `writeFailures` 与内存/持久化异常。
- 监控 5xx、401/403 突增、429、磁盘、PostgreSQL、备份和证书；备份 PostgreSQL 与对象存储，定期恢复演练。

## 故障排查

| 现象 | 检查 |
|---|---|
| NIGHTSHIFT 设计任务仍找 sigma | Squad 成员与 Instructions 是否已切换；活跃 README/Agent 文件是否仍有 @sigma |
| @trigger 未路由到 doop | `doop` 是否加入 NIGHTSHIFT、角色说明/Instructions 是否包含 `design system/UX/components → @doop` |
| Doop MCP 401/403 | Doop Key 是否撤销/Header 格式/账号与画布角色 |
| MCP 不可达 | Doop `/healthz`、TLS/代理、Runtime 网络、URL 是否以 `/mcp` 结尾 |
| 409/429/422 | 重读 Frame 协调 / 按 Retry-After 退避 / 用 `upload_asset` 替代 Base64 |
| 工具缺失 | 检查固定 Doop 版本、`get_guide`、`tools/list`；按升级流程处理 |
| 渲染/导出失败 | `/healthz/renderer`、Chromium、字体、磁盘、Frame 大小/外部资源 |
| 保存未持久化 | `/healthz/store` 的 `writeFailures`、PostgreSQL/磁盘/备份 |

## 回滚

按 `migration-runbook.md` 执行：`multica agent restore <sigma-id>` → 重新加入 NIGHTSHIFT → Squad Instructions 改回 `@sigma` → 移除 `doop` → 停用 Doop MCP/Key。NIGHTSHIFT 其他 Agent 与业务仓库保持不受影响。
