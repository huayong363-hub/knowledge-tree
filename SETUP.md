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

二、Obsidian 基础设置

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

## 八、从 OneNote 一次性导入

目标：把 OneNote 笔记本转成 Markdown，先落进 `raw/onenote/`（原料区，与手写 raw 区分），再按 raw→docs 流程提纯。

### 前置
- 已装并启用 **Importer** 插件（本仓库已预装 `obsidian-importer`）。
- 笔记本需满足其一：① 个人 Microsoft 账号、已同步到 OneDrive；或 ② 有 Windows 桌面版可导出 `.onepkg`。

### 路线 A（Mac 推荐，无需 Windows）
1. 命令面板（Cmd+P）→ `Importer: Open importer`。
2. 文件格式选 **Microsoft OneNote** → 点「登录」，浏览器跳转 Microsoft 授权 → 允许。
3. 勾选要导入的分区（笔记本 / 分区 / 页都会列出）。
4. **输出文件夹**设为 `raw/onenote/`。
5. 点 Import，等完成。
- 分区 → 文件夹，页 → Markdown 笔记；图片存为附件并自动链接。
- 大笔记本**分区分批导入**，避免超时漏页。

### 路线 B（工作/学校账号 · 未同步 OneDrive · 想离线）
1. 在 **OneNote for Windows 桌面版**（Microsoft 365 自带）→ 文件 → 导出 → 当前：笔记本 → 格式：OneNote 包 (*.onepkg)。
2. 回到 Obsidian Importer → 文件格式选 OneNote → 选 `.onepkg` / `.one` 文件导入（无需登录）。
3. 同样输出到 `raw/onenote/`。

### 限制与坑（先心里有数）
- 仅支持**本人拥有**的笔记本；他人共享本不支持；工作/学校账号可能需组织审批（Importer 内点「使用工作或学校访问」重登）。
- 锁定分区需先在 OneNote 解锁才可见。
- **页面互链不会自动变 wikilink**，跨页引用可能要手修。
- 手写 / 自由画布 → 转为图片（Importer 以 SVG 保留可见），空间排版丢失。
- 复杂表格可能需手修。

### 导入后「整理完毕」三步走
1. 通读 `raw/onenote/`，给要处理的笔记打 `status="待提纯"`（或套 `raw素材.md` 模板重存一份带 frontmatter 的）。
2. 用首页仪表盘「OneNote 导入待整理」清单，**逐篇提纯**：复制有价值结论 → 用 `知识卡片.md` 模板落成 `docs/` 定稿卡片，`source` 指回 raw 原文。
3. 提纯完的 raw 原件保留溯源即可。

### 导入后目录整理（实测）
Obsidian Importer 实际会在 vault 根目录生成 `OneNote/` 文件夹，并把图片/PDF 等附件**散落在根目录**。导入完成后请先做如下收拢（本仓库已代你执行过一次）：
- `OneNote/*` → 移动到 `raw/onenote/`（保留笔记本/分区层级）；
- 根目录散落的附件（`*.tif/*.bin/*.png/*.pdf` 等）→ 移动到 `raw/onenote/_attachments/`；
- `.gitignore` 已忽略 `raw/onenote/_attachments/`，附件只留本地、不进版本库（避免多 MB 的 tif/bin 撑爆仓库）；如需把图片也提交到 GitHub，删除该忽略行或 `git add -f`。
- 导入笔记默认只有 `onenote-id` frontmatter，本仓库已批量补 `status: 待提纯 / tags: [imported, onenote] / source: OneNote导入`，使首页仪表盘「待提纯」清单能直接排队。
