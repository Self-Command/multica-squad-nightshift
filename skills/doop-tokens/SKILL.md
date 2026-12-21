---
name: doop-tokens
description: 治理 Doop 设计 Token 与主题，并与仓库 DTCG Token JSON 事实源同步。用于把 DTCG 路径确定性映射为 Doop Token、生成 Doop JSON 投影、通过 MCP 或官方 CLI 同步、管理默认/明暗/自定义主题与别名、做漂移检查和 Frame 传播验证。任务涉及 Doop Token、theme、color/spacing/typography/radius、token drift 或 design-to-code handoff 时使用。
---

# Doop Design Tokens 与主题

本 Skill 由 NIGHTSHIFT 的 `doop` Agent 使用。它与既有 `design-tokens` 分工如下：

- `design-tokens`：定义/治理代码侧 Token 体系、三层结构、命名、DTCG 文件、Figma/代码通识规则与系统治理；
- `doop-tokens`：把已定义的仓库事实源确定性投影并同步到 Doop 画布，管理 Doop 专属主题、别名、MCP/CLI 与漂移。

Doop 画布 Token 永远不是代码侧事实源。需要定义或修改 Token 体系时先遵循 `design-tokens`，再把批准后的结果同步到 Doop。`design-tokens` 中的 Figma 同步段落仅作通用方法参考，本流程不调用 Figma。

## 已核实的 Doop Token 模型

- Token 是画布级、带类型的 CSS 自定义属性。
- 名称符合 `^--[a-zA-Z0-9_-]+$`；UI 显示时省略 `--`；写入时会做空格转连字符和补齐 `--`。
- 类型仅限：`color`、`opacity`、`radius`、`spacing`、`container`、`breakpoint`、`fontFamily`、`fontWeight`、`fontSize`、`lineHeight`、`letterSpacing`。
- 值为单个 CSS 值，长度小于 512，不含 `;`、`{`、`}`、`<`、`>` 或换行；别名写作 `var(--other-token)`。
- `default` 是保留基础主题；画布最多再有 8 个命名主题（如 `dark`、`compact`）；`set_token_themes` 管理主题和重命名。
- Token 改变会传播到已挂载 Frame；Frame 用 `data-doop-theme="<name>"` 在根或子树切换主题；重命名同步改写 Frame 引用和别名。
- 其他 Token 的值或主题值引用某 Token 时，该 Token 删除会被拒绝；不得绕过。
- 上游尚未实现工作区级 Token 库；每份仓库事实源对应一个确定性投影，并逐画布显式同步。

## 规范映射

1. 读取任务指定的仓库 DTCG JSON（如 `tokens.json` 或项目定义路径）。
2. 按确定性规则规范化路径：
   - `.` 和 `/` 替换为 `-`；
   - 只保留字母、数字、`_`、`-`；
   - 统一加一个前导 `--`；
   - 例如 `color.action.primary` → `--color-action-primary`。
3. 保留 primitive → semantic → component 三层语义；不要把三层合并成无来源扁平值。
4. 需要非默认映射时，先把精确映射规则写入仓库；同一 DTCG 键不得生成两个不同 Doop Token。
5. 读取 DTCG 的 `$type`、`$value`、嵌套组；若项目扩展了主题字段，按已记录规则解析，不自行发明。

## 生成 Doop Token 投影

官方 CLI 的 `tokens push` 不接受原始 W3C DTCG 嵌套组格式；它接受数组或 `{ "tokens": [...] }`，条目形如：

```json
{
  "tokens": [
    {
      "name": "--color-action-primary",
      "type": "color",
      "value": "#0177d3",
      "themes": {
        "dark": "#5fb0ff"
      },
      "description": "Primary action color"
    }
  ]
}
```

投影必须由确定性映射生成，不能手工维护第二份事实源。投影文件只用于 CLI 或 Diff，不替代仓库 DTCG 源文件。

## 通过 MCP 读取与协调

1. 调用 `get_guide({ topic: "doop-instructions" })`。
2. `get_canvas` 确认目标画布与 Token 摘要。
3. `get_tokens`（`format: "json"`）读取当前 Token；`css`、`tailwind`、`markdown` 仅用于导出/报告。
4. 对比仓库投影与画布：报告 missing、extra、renamed、value-drifted、theme-drifted；非微小变更先列计划。
5. 按变更类型调用：
   - `create_tokens`：新增 Token；
   - `set_tokens`：更新、重命名或删除；优先重命名，确认无别名/引用再删除；
   - `set_token_themes`：设置主题列表与主题重命名。
6. 再读 `get_tokens` 验证，并检查受影响 Frame 的 `get_frame`、`get_frame_screenshot`、`inspect_frame`。

## 官方 CLI（本地/CI 辅助）

官方 CLI `@doop-design/cli` 要求 Node 20+；MCP 仍是 Agent 主接口。

- 变量：`DOOP_SERVER`、`DOOP_API_KEY`、可选 `DOOP_AGENT_NAME=doop`。
- 拉取：`doop tokens pull --format json -o tokens.doop.json`。
- 推送：`doop tokens push tokens.doop.json`，文件必须是 DTCG 生成的 Doop 投影。
- `--prune` 会删除投影中不存在的画布 Token；只能用于已审核 Diff 且确认无别名/引用之后。
- 所有命令支持 `--json`；退出码 3 为画布冲突，4 为未登录/Key 被拒。
- CI 把 `DOOP_API_KEY` 存为 Secret，不输出日志；差异失败时列出具体 Token 名。

漂移检查：仓库 DTCG 生成 Doop 投影 → 拉取画布 JSON → 规范化比较名称、类型、值、主题 → 有差异失败并列出 Token。不要手改生成的 CSS、Tailwind 或 Markdown。

## 安全与验证

- 未经 Operator 明确意图，不删除或重命名 Token；删除前检查别名和 Frame 引用。
- 有 Token 可表达的值时，不把原始 hex/px 硬编码进 Frame。
- 检查每个受影响主题，重点检查暗色/高对比主题的可读性。
- 运行时缺少 `get_tokens`/`create_tokens` 或 Schema 不同，报告部署版本缺口，不编造结果。
- 409 重读画布；429 退避；不循环重试。
- Token 值和描述可能出现在 UI 与 Frame 中，不写入密钥或敏感数据。

## 完成检查表

- [ ] 已识别并读取仓库 DTCG JSON 事实源，遵循 `design-tokens` 治理规则
- [ ] 已核实 Doop Canvas ID，写入前已读取 `get_tokens`
- [ ] 路径/主题映射确定且有仓库规则
- [ ] 需要通过 CLI 时先生成 Doop 投影，未直接推送 DTCG 原文件
- [ ] 通过受支持工具完成新增/更新/主题调整
- [ ] 未删除仍有别名或引用的 Token
- [ ] 已重读 `get_tokens`，并截图/检查受影响 Frame
- [ ] 报告含漂移结果、变更证据与未决项；未打印 Key
