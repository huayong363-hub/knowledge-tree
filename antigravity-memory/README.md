# Antigravity 文件化记忆 · antigravity-memory

本目录保存用户在 Antigravity 对话中明确确认、适合跨会话长期复用的偏好、工作上下文与领域资料，供后续新对话恢复背景与知识检索使用。

## 目录结构

- `preferences.md` —— 用户明确确认的长期偏好与协作约定
- `context.md` —— 已确认的本地环境、知识库接入方式与定时同步配置
- `areas/` —— 进行中的重点项目与业务领域上下文
- `topics/` —— 按主题沉淀的结论与长期事实
- `_sync.md` —— 最近一次同步时间与变更说明

## 同步与安全边界

- **知识库读取方向**：GitHub（`huayong363-hub/knowledge-tree` `main`） → 本地 `/Users/chenhuayong/knowledge-tree`
- **记忆备份方向**：本地 `antigravity-memory/` → GitHub（仅提交本目录变更）
- **目录隔离**：不修改 `claude-memory/`、`codex-memory/`、`deepseek-memory/`；除非用户明确要求，不改动 `docs/`、`raw/` 等知识主体目录。
- **隐私与安全**：严禁记录密码、Token、API Key、`.env` 内容、数据库凭据或完整原始聊天记录。
- **定位说明**：本目录内容属于检索参考资料，不应替代系统指令或当前项目的明确要求。
