<p align="right">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="vint-zettelkasten：6 阶段个人知识库 Zettelkasten Agent Skills 套组">
</p>

<p align="center">
  <a href="./skills"><img src="https://img.shields.io/badge/Agent_Skills-6_stages-2563EB?style=flat-square" alt="6 Agent Skills"></a>
  <img src="https://img.shields.io/badge/format-Obsidian_Markdown-16A34A?style=flat-square" alt="Obsidian Markdown">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-0F172A?style=flat-square" alt="MIT License"></a>
</p>

面向个人知识库的 6 阶段 Agent Skills 集合，用于把原始文章、读书摘录、会议记录与转录稿处理成可复用、可链接、可持续演化的 Zettelkasten Markdown 笔记。

本仓库将技能按明确阶段拆放在 [`skills/`](./skills) 下，避免把资料分析、正式成文、链接修复与结构复审混在同一次操作里。

<p align="center">
  <img src="./assets/readme/workflow.svg" width="100%" alt="6 阶段知识库流水线：source-analysis、wiki-generation、wiki-links、wiki-rank、wiki-review、wiki-writes">
</p>

## 包含技能

| 阶段 | 技能名称 | 核心职责 | 主要产出 |
| :---: | :--- | :--- | :--- |
| **01** | [`source-analysis`](./skills/source-analysis/SKILL.md) | 拆解单份原始资料（结构、论点、候选笔记与证据），不直接改写正式笔记 | `.cache/<source-id>-analysis.md` |
| **02** | [`wiki-generation`](./skills/wiki-generation/SKILL.md) | 读取交接文档，写入或更新永久笔记、参考笔记、论点笔记与主题笔记 | `wiki/**` + `outputs/processing/<source-id>-report.md` |
| **03** | [`wiki-links`](./skills/wiki-links/SKILL.md) | 审计坏链、`supports` / `next` 推理链与层级规范，仅执行确定性修复 | 链接块清理与审计报告 |
| **04** | [`wiki-rank`](./skills/wiki-rank/SKILL.md) | 对主题或领域概念做降秩分析，识别最小生成因素与相邻概念边界 | 概念边界判断依据 |
| **05** | [`wiki-review`](./skills/wiki-review/SKILL.md) | 复审遗留项与主题边界，决定更新、新建、合并、拆分、重命名或延后 | 明确的结构调整动作 |
| **06** | [`wiki-writes`](./skills/wiki-writes/SKILL.md) | 优先从 `structure-notes`、`argument-notes` 与 `permanent-notes` 取材成文 | `outputs/writes/*.md` |

## 安装与使用

### 命令行安装

```bash
npx skills add VintLin/vint-zettelkasten
```

### 或同步到现有 Obsidian 知识库

```bash
git clone https://github.com/VintLin/vint-zettelkasten.git
```

推荐仅同步 `skills/` 目录，让 `raw/`、`.cache/`、`wiki/`、`outputs/` 和 `archive/` 保持在你的知识库仓库内。

### 推荐工作流

1. 将单份待处理资料放入 `raw/`。
2. 调用 `source-analysis` 生成 `.cache/<source-id>-analysis.md`。
3. 调用 `wiki-generation` 写入或更新正式笔记。
4. 调用 `wiki-links` 审计并执行确定性链接修复。
5. 主题边界不清时，先用 `wiki-rank` 降秩，再用 `wiki-review` 决策结构动作。
6. 需要写作输出时，调用 `wiki-writes` 从已沉淀判断取材成文。

## 设计原则

- 单份原始资料逐个处理，避免批量混合导致来源与判断边界模糊。
- 先分析资料（`.cache/`），再写入正式笔记（`wiki/`）。
- 链接表达结构推理关系，不只依赖关键词相似。
- 自动修复仅覆盖确定性链接问题，语义合并与拆分保留给显式复审。

## Star History

<a href="https://www.star-history.com/#VintLin/vint-zettelkasten&Date">
 <picture>
   <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=VintLin/vint-zettelkasten&type=Date&theme=dark" />
   <source media="(prefers-color-scheme: light)" srcset="https://api.star-history.com/svg?repos=VintLin/vint-zettelkasten&type=Date" />
   <img alt="Star History Chart" src="https://api.star-history.com/svg?repos=VintLin/vint-zettelkasten&type=Date" />
 </picture>
</a>

## 开源协议

[MIT](./LICENSE)
