# Personal Agent Skills

个人维护及保留快照的 Agent Skills。公共使用库与多端分发由 **CC Switch** 统一管理；本仓库是个人包与已下架上游快照的维护源，不保存账号、Agent 配置、聊天记录、论文原文或本机备份。

## 仓库内维护的包（4 个）

| Skill | 用途 | 类型 |
|---|---|---|
| [learn-anything-fast](skills/learn-anything-fast/SKILL.md) | 通用学习路径、费曼讲解与掌握检查 | personal |
| [learn-cs-paper](skills/learn-cs-paper/SKILL.md) | 计算机论文的双语精读、复现与可恢复 Obsidian 笔记工作区 | personal |
| [writing-mathematical-latex](skills/writing-mathematical-latex/SKILL.md) | 按聊天、Markdown、TeX 目标规范数学公式与 LaTeX 排版 | personal |
| [doc](skills/doc/SKILL.md) | `.docx` 创建/编辑/视觉渲染检查（OpenAI 已移除包的最后可用维护快照） | archived-upstream |

本仓库保留 4 个可独立发现的 Skill；[`sources.json`](sources.json) 同时登记本机当前启用的全部 **31 个**受管 Skill（4 个本仓库维护 + 26 个第三方上游包 + 1 个本机 `hindsight-coding-agent` 记忆技能）。第三方原版直接由 CC Switch 从各自上游仓库更新，不复制到本仓库。

## 更新流程

1. 在这个 Git 工作区修改个人包，并检查其支持文件。
2. 运行 `python scripts/validate.py`；修改论文工作区脚本时另运行 `python -m unittest discover -s skills/learn-cs-paper/tests -v`。
3. 提交并推送到 GitHub 的 `main` 分支。
4. 在 CC Switch 的 Skills 页面检查更新并同步到各端。不在各 Agent 分发副本中分别手动编辑。

## 来源与许可

- `learn-anything-fast`、`learn-cs-paper`、`writing-mathematical-latex` 为个人维护工作流。
- `doc` 上游来源为 `openai/skills`（公开目录已移除），保留最后可用提交与原始 `LICENSE.txt`，来源提交见 [`sources.json`](sources.json)。
- 第三方文件沿用各自自带许可证；本仓库未对第三方内容统一重新授权。

## 多端分发与配套 MCP

当前主力使用 **Antigravity、Codex、DeepSeek Harness（DSH）**，并保持与 **Claude Code** 四端一致，全部在 **CC Switch** 中统一管理：

- **Skills（31 个，聚焦毕业论文写作、文献阅读、数学/LaTeX、Python 与日常 Office 办公）**：
  - 公共主库：`~/.agents/skills`
  - CC Switch 同步分发至：Antigravity（`~/.gemini/config/skills`）、Codex（`~/.codex/skills`）、DeepSeek Harness（`~/.dsh/skills`）、Claude Code（`~/.claude/skills`）。
  - DeepSeek Harness 在 Skills Manager 中仅开启 `dsh`（`~/.dsh/skills`）并关闭 `agents` 来源，避免重复加载。
- **MCP（4 个通用核心服务，均由 CC Switch 统一勾选同步）**：
  - `zotero`（本地 Zotero 文献库）、`notebooklm`（NotebookLM 知识库）、`markitdown`（PDF/Word/Excel/PPT/图片转 Markdown）、`context7`（开源库最新文档检索）。
  - Codex 内置运行时 `node_repl` 由 Codex 客户端自行维护，不纳入 CC Switch 托管。

## 2026-11-29 精简与同步更新

- **移除仓库内 5 个不再使用的旧包**：`developing-with-bigquery`、`gcloud-auth-verification`、`skill-repair`、`skillspector`、`sora`（如需回溯可从 Git 历史恢复）。
- **本机技能库从 74 个精简至 31 个**：清理 Google Cloud / BigQuery 数据仓库套件、`caveman*`、重复的文献检索与追问技能、以及期刊投稿返修专用子技能；保留并补齐毕业论文、文献翻译/精读、数学推导/LaTeX、Word/PDF/PPT 办公与 Python 科研核心包。
- **更新 [`sources.json`](sources.json)**：对齐全部 31 个活跃技能及其上游仓库/内容哈希，方便换机或重装时通过 CC Switch 一键对照恢复。
