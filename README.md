# 个人知识库

基于 **Zettelkasten（卡片盒笔记法）** 的个人第二大脑，使用 [Obsidian](https://obsidian.md) 管理。

## 知识体系

本知识库遵循三个核心原则：

- **原子化** — 一个笔记 = 一个概念
- **链接优先** — 知识通过 `[[双向链接]]` 连接，而非仅靠文件夹分类
- **渐进式加工** — 先捕获（inbox），后整理（topics），再连接（connections）

## 目录结构

```
├── 00.inbox/          # 快速捕获，临时存放
├── 10.topics/         # 原子笔记（每个概念一篇）+ MOC 索引
├── 20.sources/        # 来源笔记（书、课程、文章的摘录与思考）
├── 30.connections/    # 连接笔记（跨主题的洞察与关联）
├── 99.meta/           # 元文件（回顾清单、工作流等）
├── attachments/       # 图片、附件
├── templates/         # Templater 笔记模板
└── CLAUDE.md          # AI 助手工作手册
```

## 笔记类型

| 类型 | 说明 | 位置 |
|------|------|------|
| `fleeting` | 闪念笔记，快速记录碎片想法 | `00.inbox/` |
| `atom` | 原子笔记，一个概念讲透 | `10.topics/` |
| `source` | 来源笔记，摘录 + 个人思考 | `20.sources/` |
| `connection` | 连接笔记，跨领域洞察 | `30.connections/` |
| `moc` | 内容地图，某领域的笔记索引 | `10.topics/` |

## 当前内容

知识来源：得到APP《怎样成为高效学习的人》（脱不花）

| 主题 | 笔记数 | MOC |
|------|--------|-----|
| 学习方法 | 12 篇 | [MOC-学习方法](10.topics/MOC-学习方法.md) |

## 使用方式

1. 用 Obsidian 打开本文件夹作为 Vault
2. 安装推荐插件：Templater、Dataview、Calendar、Tag Wrangler
3. 在对应文件夹新建笔记，模板会自动套用

## AI 协作

本知识库通过 `CLAUDE.md` 为 AI 助手提供工作规范，包括：

- 文件夹结构和笔记类型约定
- 标准标签列表（避免同义词混乱）
- MOC 管理规范
- 创建/整理/连接笔记的操作指南

## License

Personal knowledge base. Content rights belong to their respective authors.
