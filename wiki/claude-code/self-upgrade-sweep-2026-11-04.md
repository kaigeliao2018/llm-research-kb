---
name: self-upgrade-sweep-2026-11-04
description: Self-upgrade 第二次 sweep · Anthropic 官方 2026-06-08 至 11-04 · 漏斗 20→11→5→6 · 本轮按凯戈要求加扫 GitHub 资源
updated_at: 2026-11-04
type: sweep-report
---

# Self-Upgrade Sweep Report · 2026-11-04

执行方：Claude（claude.ai app，经设备桥只读盘点 ~/projects）。上次 sweep：[[self-upgrade-sweep-2026-06-08]]。

## Sweep 漏斗

| 阶段 | 数量 | 说明 |
|------|------|------|
| 候选 | 20 | anthropic.com/news、code.claude.com changelog（读到 2.1.299–2.1.311）、platform 与 Help Center 发布说明 |
| 过滤后 | 11 | 按当前 4 主线（见 self-upgrade SKILL.md）过滤 |
| 本机 CLI 实测 | 5 | 凯戈终端回传（2026-11-04 12:47，MacBook Pro）：版本、skills 目录、MCP、plugin、codex 版本 |
| 推荐落地 | 6 | 见落地清单 |

## 🔴 P0 关键发现

1. **自升级流水线停了 5 个月**：上次 sweep 2026-06-08，期间官方出了 Opus 5 → Opus/Sonnet/Haiku 5.5 两代模型。
2. **本 skill 路径过时**：SKILL.md 与 kaige-skills README 仍写 `~/llm-research-kb`、`~/kaige-skills`，实际在 `~/projects/` 下（本轮已修正）。
3. **kaige-skills 两个软链断裂**：`html-ppt`、`huashu-design` 指向 `../../.agents/skills/`，目标不存在（`ls ~` 无 `.agents`）。未删除，待凯戈决定。
4. **自建 skills 完全没有加载（已实测）**：`~/.claude/skills` 是普通目录，只有 claude.ai 同步来的 `synced/`，没有指向 kaige-skills 的软链。self-upgrade、kb-ingestor 等在 Claude Code 里都不可用。
5. **本机 Claude Code 2.1.302，官方 2.1.311**（落后 9 版）；6 月建议的 `claude update` 此后未持续跟进。
6. **用户级 MCP 0 个、plugin 0 个**（`claude mcp list` / `claude plugin list` 实测）。codex-cli 0.163.0 已装。
7. **作用范围提醒**：`~/.claude/skills` 只对 Claude Code（CLI / 桌面 Code 标签）生效；claude.ai app 对话不加载它，app 里要用需另行上传 skill。

## 🟢 已落地（本机现状已观察，非运行验证）

| 项 | 观察路径 | 现状 |
|----|----------|------|
| 自升级 skill | `~/projects/kaige-skills/self-upgrade/SKILL.md` | 存在，Git 远端 kaigeliao2018/kaige-skills |
| Claude 知识库 | `~/projects/llm-research-kb/wiki/claude-code/` | 13 篇，含 hooks/skills/workflow-patterns |
| 项目级 CLAUDE.md | airii-robotics-lab、vex-iq-kb、vexiq-ai-coder 等 9 个 | 存在；**Builder 两个仓库无 CLAUDE.md**（Builder 由 Codex 主导，是否新增待协商）|
| 本地 MCP | Claude Desktop：Blender = announced | 已连接本会话 |

## 🟡 高价值新发现（官方一手，未本机实测）

### 1. Claude Code Review 正式可用（审核分工直接受益）
- 原文：changelog 2.1.304 加入 Quick / Standard / Deep 三档；setup 文档写明需 Team 或 Enterprise、仓库在 GitHub。GA 日期 10-15 来自二手报道，待核。
- 凯戈现状：Claude 负责 Builder 审核与代码健康，目前靠 agent-relay 人工派单。
- 试用：有 Team → 给 vex-iq-cad-research 开 Standard、"PR 创建后一次"；没有 → 本地 `/code-review`。

### 2. 新模型
- Opus 5.5（09-22，成本较 Opus 5 低约 40%）、Sonnet 5.5（09-28）、Haiku 5.5（10-07，定位子代理/浏览器操作）。
- ultrathink 在 5.5 系列上跑 xhigh（changelog 2.1.311）。
- Mythos 5.5 仅二手线索，不入事实。

### 3. Claude Code 工作流能力
- fork 子代理在桌面 app / VS Code 默认开启（2.1.302）；`/auto-mode-setup` 读项目教 auto 模式（2.1.304）；idle compaction（2.1.299）。
- 6 月推荐的 `claude update`、fallbackModel 是否已执行：待核验。

### 4. Cowork 任务改云端（影响本地项目）
- 2026-10-06 起 Pro/Max 新 Cowork 任务在云端跑；访问本地文件夹需从桌面端发起或为定时任务，且 Claude Desktop 保持打开（Help Center 发布说明，经第三方镜像读取，待原文核）。

### 5. Model Hardware Standard（机器人线观望）
- 2026-08-27 研究预览，让 agent 经 MCP 操作实体设备；尚未开源、仅限合作方。LeRobot / Unitree 等开源后再评估。

### 6. Claude Duet（10-21 研究预览，美国 Pro/Max 排队）— 对当前主线价值低，standby。

## 🔵 第二轮 · GitHub 资源（本轮按凯戈要求加扫）

| 资源 | 用于 | 状态 |
|------|------|------|
| ChromeDevTools/chrome-devtools-mcp | Builder WebGL 性能 trace、console；自带独立浏览器配置 | 未安装；结果只算技术验证，不替代真人验收 |
| openai/codex-plugin-cc（官方，Apache-2.0，2026-11-04 核 README） | Claude Code 内调 Codex：/codex:review、adversarial-review、rescue、transfer | 未安装；review gate 可能耗额度，默认不开 |
| kelven1217/cc-plugin-codex（社区） | Codex 内调 Claude 审核，可替代部分 agent-relay 派单 | 社区项目，装前须审源码 |
| gkjohnson/three-mesh-bvh | Builder 大量实例下的射线拾取/吸附性能 | 交 Codex 评估，不插队 |
| LasseD/buildinginstructions.js（公有领域）、three.js LDrawLoader building steps | C1/V04 分步视图参考 | 参考 |
| raon0211/ldraw.rs（MIT，可编 WASM） | Builder 离线 App 远期 | 留档 |
| VEX-CAD/VEX-CAD-IQ-Fusion-360-Library（359 件） | 几何核对参考 | 授权未核；不得进发布包 |
| huggingface/lerobot v0.6.0、PyPI lerobot-env-so101 | LeRobot 升级、无硬件 SO-101 仿真教学 | 交 Codex |

## ⚪ 过滤掉的

- IPO/S-1、融资、Frontier Academy、各国办公室：非产品能力。
- Cyber / Life Sciences Verification Program：与主线无关。
- Claude Design 独立站 12-14 关闭：凯戈正式设计走 Open Design，不受影响。
- Docs/Slides/Dashboards/Motion GA：app 侧已在用，无需动作。
- Managed Agents dynamic workflows、Admin API webhooks：API 平台侧，当前无自建 agent 服务。

## 📋 推荐落地清单

| # | 动作 | 落地到哪 | 风险 | 收益 |
|---|------|----------|------|------|
| 1 | 回传本机状态（claude 版本、~/.claude/skills、mcp/plugin 列表） | 凯戈终端 | 零 | 补齐本轮实测 |
| 2 | 在 ~/.claude/skills 下逐个软链 kaige-skills 子目录（不能整目录替换，synced/ 由 claude.ai 管理） | 本机 | 低 | 自建 skills 生效 |
| 3 | `claude mcp add chrome-devtools npx chrome-devtools-mcp@latest` | Claude Code 用户级 | 低 | Builder 审核有性能/报错证据 |
| 4 | 审核链路：Code Review（Team）或本地 /code-review | vex-iq-cad-research | 中（费用） | 审核常态化 |
| 5 | 安装 codex-plugin-cc 并试一次 /codex:review | Claude Code | 低（占 Codex 额度） | 双向审核 |
| 6 | three-mesh-bvh、LeRobot v0.6.0 | 交 Codex 各自排期 | — | — |

## ⚠️ 诚信声明

1. 爬了：anthropic.com/news/announcements、code.claude.com changelog（只读了前 10 万字，约 2.1.299–2.1.311）、platform 发布说明摘要、Help Center 发布说明摘要。
2. 二手来源只作线索：Code Review GA 日期、Mythos 5.5、Cowork 云端细节（第三方镜像）。
3. 版本、skills 目录、MCP、plugin 已由凯戈终端实测；settings.json 未读。
4. 没改任何 ~/.claude 配置，没安装任何东西，没 commit/push。

## ✅ 落地结果（2026-11-04 13:27，凯戈终端实测）

| 项 | 结果 | capability_state |
|----|------|------------------|
| Claude Code | 2.1.302 → **2.1.318**（官方已高于本报告读到的 2.1.311） | 已安装 |
| 自建 skills | ~/.claude/skills 下 5 个软链指向 ~/projects/kaige-skills；ui-ux-pro-max 以 skills-dir 插件 2.5.0 加载 | 已安装（其余 4 个待首次调用） |
| chrome-devtools-mcp | 用户级 stdio，`claude mcp list` ✔ Connected | 已连接 |
| codex@openai-codex | 插件 1.0.6；`/codex:setup` 13:51 通过：Node 26.12、codex-cli 0.163.0、ChatGPT 账号已登录，review gate 关 | 已启用、已调用（setup）；首次 review 待做 |
| claude.ai 连接器 | Docs、Google 系列、Gmail、Supabase 在 Claude Code 中均 Connected | 已连接 |

**网络前提**：终端不走 Clash Verge 系统代理；未设代理时 Claude Code 直接报 HTTP 403（地区拦截）。2026-11-04 已在 `~/.zshrc` 追加：7897 端口在线才 export 代理，Clash 关闭时自动直连。
