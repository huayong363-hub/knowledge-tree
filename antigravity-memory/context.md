# 已确认上下文 · Antigravity 接入配置

更新日期：2026-12-01（Asia/Shanghai）

- **远程仓库**：私有 GitHub 仓库 `https://github.com/huayong363-hub/knowledge-tree`，主分支 `main`。
- **本地副本路径**：`/Users/chenhuayong/knowledge-tree`（Antigravity 专用独立克隆）。
- **全局插件位置**：`~/.gemini/config/plugins/knowledge-tree/`
  - 全局规则：`rules/AGENTS.md`（引导所有新对话感知个人知识库并按需激活技能）
  - 核心技能：`skills/knowledge-tree/SKILL.md`（检索规范、拉取同步与 `antigravity-memory/` 回写流程）
  - 检索脚本：`skills/knowledge-tree/scripts/search_kb.py`（跨目录全文检索）
- **仓库主要内容**：
  - `docs/`：定稿知识卡片（物流 10 大业务域，优先检索）
  - `raw/`：原始素材与 OneNote 导入笔记（`raw/onenote/`，引用时注意是否已提纯）
  - `旧架构-物流知识库/`：旧库索引与框架（引用时核对时效）
  - `claude-memory/`、`codex-memory/`、`deepseek-memory/`：其他 AI 助手的只读记忆镜像（可参考上下文，不可修改）
  - `antigravity-memory/`：本目录，由 Antigravity 维护并同步回 GitHub
- **定时同步**：Antigravity 后台自动化任务 `Daily Knowledge Tree Sync`（`daily-knowledge-tree-sync`），每天 12:00（`Asia/Shanghai`）自动快进拉取 `origin/main` 并按需提交推送 `antigravity-memory/` 实质变更。
