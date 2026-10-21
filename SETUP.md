# 配置指南 SETUP

## 一、必装插件（社区插件，关闭安全模式后搜索）

| 优先级 | 插件 | 作用 |
|---|---|---|
| ⭐ | **Obsidian Git** | 在 Obsidian 内一键 commit / pull / push，不用切终端 |
| 1 | **Templater** | 卡片模板，一键插入 YAML 头部（status/tags/source/date） |
| 2 | **Text Generator** | 对接大模型，在 Obsidian 内把 raw 提纯成 docs 卡片 |
| 3 | **Web Clipper（官方）** | 网页一键存到 raw |
| 4 | **Dataview** | 查询 `status="待提纯"` 等，仪表盘批量管理素材 |
| 5 | **Advanced Tables** | 运费测算表、业务表格友好 |

## 二、Obsidian 基础设置

- 文件与链接 → 新建笔记默认位置：`docs/`
- 文件与链接 → 新附件默认保存位置：`assets/${filename}`
- 开启：使用 `[[内部链接]]`、自动更新内链
- 编辑器：开启实时预览
- 核心插件开启：模板、标签、搜索、大纲、反向链接、画布 Canvas

## 三、Obsidian Git 配置

- 提交消息模板：`{{date}} {{time}}: {{note}}`
- 勾选：侧边栏显示 拉取 / 推送 按钮
- 自动备份：**建议关闭**，手动可控更稳
- 多端工作前先 **Pull**，避免冲突

## 四、Templater 配置

- 模板文件夹位置：指向本仓库 `templates/`
- 新建定稿卡片：插入 `知识卡片.md` 模板
- 新建原始素材：插入 `raw素材.md` 模板

## 五、提纯固定提示词（Text Generator）

```
你是知识提纯助手。
输入是一份原始资料，请输出适合存入 docs 的知识卡片 Markdown。
要求：
1. 只保留可复用结论、公式、边界条件、风险、踩坑要点；
2. 删除铺垫、宣传、冗余描述；
3. 带上 YAML 头部：tags、source（指向 raw 原文）、status="定稿"；
4. 结构分层清晰，不要大段复制原文。
```

## 六、Dataview 仪表盘

见 `docs/首页-仪表盘.md`。需在 Obsidian 开启 Dataview 插件后查看实时效果。

## 七、本仓库已预置的插件配置（`.obsidian/`，已被 gitignore）

本仓库的 `.obsidian/` 里已经替你配好两项，重开 vault 即可生效，无需在 GUI 里再点：

- **Obsidian Git** → `.obsidian/plugins/obsidian-git/data.json`
  - 提交消息模板：`{{date}} {{time}}: {{note}}`
  - 自动备份（commit / push / pull）全部关闭，手动可控更稳
  - 状态栏 + Source Control 面板开启
- **Templater** → `.obsidian/plugins/templater-obsidian/data.json`
  - 模板目录已指向 `templates/`

> ⚠️ 重要：`.obsidian/` 在根目录 `.gitignore` 中被忽略，**不会随仓库推到 GitHub**。
> 含义：
> - 这台机器直接享受上述预置配置；
> - 换电脑 / 重新 clone 后，`.obsidian` 不会跟着来，需要：① 在社区插件市场重装插件；② 按本指南「三、四」节在 GUI 重新设置，或把这两份 `data.json` 手动复制到新机器的 `.obsidian/plugins/<插件id>/` 下。
