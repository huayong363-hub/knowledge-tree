# 用户确认的长期偏好与约定

更新日期：2026-12-01（Asia/Shanghai）

## 知识库与记忆同步

- [stated] 将 `https://github.com/huayong363-hub/knowledge-tree` 接入 Antigravity 作为全局可检索的个人知识库。
- [stated] 在固定本地路径 `/Users/chenhuayong/knowledge-tree` 维护一份独立克隆副本供 Antigravity 专用。
- [stated] 采用读写双向模式：全局检索知识库，并维护独立的 `antigravity-memory/` 目录备份 Antigravity 中确认的长期记忆到 GitHub。
- [stated] 启用每日定时自动同步任务，自动拉取最新知识库并按需同步记忆。
- [stated] 在 PC 本地 Antigravity 对话中，只要涉及物流业务、制度、SOP、指标或组织管理主题，即使未显式提及“知识库”，也先自动检索 `knowledge-tree` 并在回答中显式标注引用来源（卡片标题与文件路径）。

## 项目发版与协作约定（物流规划平台 waretran）

- [stated] 保持本地、GitHub（`huayong363-hub/waretran` `main`）、云服务器（`wp-sh`，`/opt/wp`，`https://waretran.cn`）三端代码一致。
- [stated] 发版统一使用 `scripts/release.sh`（必要时加 `--full`）；推送 GitHub 成功后再部署；发布后运行 `python3 scripts/check-sync.py` 并验证公网健康与关键业务路径。
- [stated] `.env`、生产数据库、导出文件和凭据不进入 GitHub；不把无关未跟踪资料一起提交；生产修复回到本地提交再发版。
