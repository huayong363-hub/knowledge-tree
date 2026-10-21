# 知识资料树 · Knowledge Repo

把庞杂资料沉淀成「可复用知识卡片」的 Git 版本化仓库。
核心思路：**只让 `docs/` 里的定稿卡片进版本库**，原始素材与临时草稿分流，随时可溯源、可补充细节。

## 目录结构

```
knowledge-repo/
├── docs/        # 沉淀定稿知识卡片（走 Git，可进 GitHub）
├── raw/         # 原始素材：剪藏、PDF、报告、会议记录（可溯源，可选入版本）
├── scratch/     # 临时草稿、演算、沟通稿（必忽略，不进 GitHub）
├── assets/      # 统一存放图片、截图
├── templates/   # Templater 卡片模板
├── README.md
├── SETUP.md     # 插件清单 + Obsidian Git / Templater 配置
└── .gitignore
```

## 标准工作流（资料树养成节奏）

```
收集(raw)  →  提纯(docs)  →  思考(scratch)  →  提交(Git)
  剪藏/粘贴       AI 加工        临时推演         只交 docs
  标记待提纯       人工审核        成熟后迁移        scratch 忽略
```

1. **收集**：网页/PDF/报告 → Web Clipper 或粘贴进 `raw/`，YAML 标 `status: 待提纯`。
2. **提纯**：在 Obsidian 里用 Text Generator 固定提示词，把 raw 压成 docs 卡片（只留结论、公式、边界、风险）。
3. **思考**：方案演算、临时笔记全丢 `scratch/`，`.gitignore` 已忽略，不污染仓库。
4. **提交**：Obsidian Git 插件只提交 `docs/` 变更 → Commit → Push。

## 标签体系建议（资料树的"枝干"）

- **领域标签（area）**：`#城配` `#供应链` `#调度算法` `#商业化` `#产品`
- **类型标签（type）**：`#方法论` `#踩坑` `#指标` `#竞品` `#会议`
- **成熟标签（status）**：`定稿` / `待提纯` / `草稿`

> 取用原则：卡片只存「核心价值 + 边界条件」，细节按需回链 `[[raw/xxx]]` 临时补充，不把仓库变成资料堆。

## 快速开始

详见 `SETUP.md`。三步即可：① 安装 Obsidian Git + Templater + Text Generator；② 导入 `templates/`；③ 跑通 剪藏 → 提纯 → push 第一条链路。
