---
name: github-resource-map-2026-11-04
description: GitHub 资源地图（skills / plugins / MCP / 多 agent 工具）按凯戈项目归类 · 2026-11-04 · 含已装、建议装、试用、不装及理由
updated_at: 2026-11-04
type: resource-map
---

# GitHub 资源地图 · 2026-11-04

配套：[[self-upgrade-sweep-2026-11-04]]。星数来自 GitHub 页面或第三方目录，口径不一，只作热度参考；第三方 skill/插件可能含提示注入，装前须看源码。

## 本机技术栈（实测）
- three `0.186.0`（vex-iq-cad-research/experiments/web-feasibility、airii-robotics-lab）
- electron `44.x`（airii-robotics-lab 44.7.0、vexiq-ai-coder 44.4.5）

## 已安装（2026-11-04 13:40 终端实测；状态=已安装/已连接，尚未调用验证）
| 资源 | 来源 | 用于 |
|------|------|------|
| chrome-devtools-mcp | ChromeDevTools 官方 | Builder/AIRII 页面性能 trace、console |
| codex@openai-codex 1.0.6 | openai/codex-plugin-cc（官方，Apache-2.0） | Claude 内调 Codex 审核/接手 |
| kaige-skills ×5 | 自建 | self-upgrade、kb-ingestor、guizang-ppt、ui-ux-pro-max、greet-kaige |
| threejs-skills ×13（r186） | CloudAI-X，克隆到 ~/projects/_reference/threejs-skills，逐个软链 | Builder、V04/C1/C2、AIRII |
| context7 MCP | upstash，用户级 stdio，✔ Connected | 全部代码项目 |
| claude-code-setup 1.0.0 | claude-plugins-official | 多项目自动化配置 |
| frontend-design 1.1.1 | claude-plugins-official | 新页面；有 UI 规则的项目以项目规则为准 |

## A 档 · 已于 13:40 全部装完（见上表）
| 资源 | 为什么 | 项目 |
|------|--------|------|
| CloudAI-X/threejs-skills（MIT，3.9k★，13 个 skill） | 明确针对 three r186，与本机 0.186.0 完全对上；含 Common Mistakes（RGBELoader→HDRLoader 等） | Builder、V04/C1/C2、AIRII 3D |
| upstash/context7 MCP | 按版本拉取库文档，减少过时 API | 全部代码项目（three、Electron、LeRobot） |
| claude-code-setup@claude-plugins-official | Anthropic 官方插件，读仓库推荐自动化配置 | 多项目统一 CLAUDE.md / hooks |

## B 档 · 按项目试用（需先定）
| 资源 | 项目 | 前置条件 / 风险 |
|------|------|----------------|
| threejs-devtools-mcp（实时检查 three 场景，59 个工具） | Builder | 需在页面注入 WebSocket 桥 → 改项目代码，归 Codex 决定 |
| pzfreo/build123d-mcp（Apache-2.0；CADGenBench 有效率 88%→100%） | bambu-robotics-course、3D 打印零件 | Python 3.12 + uv；与 LDraw 体系无关 |
| VoltAgent awesome-claude-code-subagents · electron-pro | MagiCode、AIRII（Electron 44） | 单文件 subagent，低风险 |
| dickwu/apple-design-skill（Apple HIG 审核，覆盖 Electron/Tauri） | MagiCode、产品发布中心 | 与 Builder 极简 UI 规则可能冲突，只用于审核 |
| robotmcp/ros-mcp-server（Apache-2.0，v3.1.0） | Unitree R1-A5（若为 ROS2） | 当前平台仍在只读研究阶段；rosbridge 暴露控制面需隔离网络 |
| sweir1/obsidian-brain（本地语义检索 + 图谱，无需插件） | kaige-knowledge、llm-research-kb | kaige-knowledge 规则：装 MCP 前须凯戈确认 |
| 多 agent：Claude Code 内置 `claude agents`/agent teams → 不够再试 Conductor（Mac，Claude Code+Codex 并行 worktree）或 langwatch/kanban-code（原生 macOS） | 多项目并行 | 先用内置，避免再加一层工具 |

## 凯戈 2026-11-04 决定
- **superpowers**（obra/superpowers，MIT，311k★，已进官方市场 `superpowers@claude-plugins-official`）：采用，但**按项目开启**，只在"全部由 Claude 做"的项目用 `--scope local` 安装。原因：它每次会话自动注入流程，TDD 环节会删掉先于测试写的代码，不能进 Codex 主导的仓库（Builder、LeRobot、AIRII 等）。
- **frontend-design**（Anthropic 自研，官方 /plugins）：采用，用户级安装；Builder 等已有 UI 规则的项目以项目规则为准，主要用于新页面（工作室网站、课件页）。
- Blender：只用官方 Blender Lab MCP。
- 大合集与未验证、高风险资源：暂不使用。

## C 档 · 不装（理由）
- MCP for Blender（原 ahujasid/blender-mcp）：本机已连官方 Blender Lab connector；社区版 2026 年有 4 个 CVE，不重复装。
- Vibe Kanban：多方报道称其在收尾/停止维护。
- 数百个 skill 的大合集（alirezarezvani/claude-skills、everything-claude-code 等）：噪音大，触发冲突；只按需摘单个。
- Playwright MCP：与 chrome-devtools-mcp 重叠。

## 持续寻源（下次 sweep 用）
- anthropics/claude-plugins-official（45.3k★，官方目录，`@claude-plugins-official`）
- anthropics/skills（官方 skills）、anthropics/claude-plugins-community（审核过的社区市场）
- hesreallyhim/awesome-claude-code、VoltAgent/awesome-agent-skills
