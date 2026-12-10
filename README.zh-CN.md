<p align="right">
  <a href="./README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="vint-zettelkasten：6 阶段个人知识库 Zettelkasten Agent Skills 套组">
</p>

<p align="center">
  <a href="./skills"><img src="https://img.shields.io/badge/Agent_Skills-6_stages-2563EB?style=flat-square" alt="6 个 Agent Skills"></a>
  <img src="https://img.shields.io/badge/format-Obsidian_Markdown-16A34A?style=flat-square" alt="Obsidian Markdown">
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-MIT-0F172A?style=flat-square" alt="MIT 开源协议"></a>
</p>

把原始文章、读书摘录、会议记录与转录稿，整理成可复用、带推理链条的 Obsidian Zettelkasten 知识库——避免 AI 把零散摘要或孤立卡片直接堆进你的正式笔记区。

## 效果预览

<p align="center">
  <img src="./assets/readme/workflow.svg" width="100%" alt="6 阶段知识库流水线：source-analysis、wiki-generation、wiki-links、wiki-rank、wiki-review、wiki-writes">
</p>

**转换前（`raw/` 中的原始摘录）→ 转换后（`wiki/permanent-notes/` 中的正式永久笔记）：**

```markdown
<!-- 转换前：raw/20260401-eval-notes.md -->
“我们以为新版 Agent 掉点了 8%，结果排查发现一半样本撞了限流，还跑在更慢的机器上。
评测前必须先把基础设施噪声和真实能力变化拆开。”
```

```markdown
---
id: 20260401-评测Agent前先隔离基础设施噪声
type: permanent-notes
created: 2026-04-01
---

# 评测 Agent 前先隔离基础设施噪声

## Summary

在并发限流与运行环境未对齐之前，评测分数的波动无法区分模型能力退化与基础设施噪声。

## Note

做 Agent 评测时，应先**把模型能力变化与基础设施噪声拆开**，再决定是否调优提示词或更换模型。
_若未锁定并发与超时预算_，表面上的掉点往往来自限流或机器抖动，而非推理能力下降。

## Links

- supports [[20260401-如何评测Agent|如何评测Agent？]] — 建立对比评测结果前的基础有效性校验
- next [[20260401-评测报告需披露资源与重试预算|评测报告需披露资源与重试预算]] — 进一步明确可复现评测必须记录的元信息

## References

- from [[20260401-eval-notes|Agent 评测手记]]
```

## 核心功能

- **先拆解、后入库的两段式安全流程**：先对单份原始资料生成 `.cache/<source-id>-analysis.md` 交接文档，不直接改写 `wiki/` 正式笔记。
- **四层知识卡片自动编排**：统一维护 `permanent-notes`、`reference-notes`、`argument-notes` 与 `structure-notes`，有可更新的旧卡片时优先合并补充，减少重复碎片。
- **可追溯的结构推理链接**：用 `supports` 与 `next` 明确写出“为什么相连”，并配套确定性 Python 审计与修复脚本清理坏链和冗余链接。
- **可控的主题边界与降秩复审**：当主题重叠或概念边界模糊时，通过 `wiki-rank` 与 `wiki-review` 给出合并、拆分或延后建议，不静默重写你的目录结构。
- **基于知识库取材成文**：`wiki-writes` 优先从已沉淀的主题笔记、论点链与永久笔记中组织文章输出到 `outputs/writes/*.md`。

## 快速开始

使用 Skills CLI 一键安装全部 6 个技能：

```bash
npx skills add VintLin/vint-zettelkasten
```

或克隆仓库后，将 `skills/` 目录同步到现有 Obsidian 知识库：

```bash
git clone https://github.com/VintLin/vint-zettelkasten.git
```

可直接复制给编程 Agent 的常用提示词：

```text
# 1. 分析单份原始资料（不修改 wiki/）
使用 source-analysis 处理 raw/20260401-eval-notes.md，并把交接分析写入 .cache/。

# 2. 生成正式笔记并执行确定性链接审计
基于 .cache/20260401-eval-notes-analysis.md 运行 wiki-generation，完成后用 wiki-links 检查并修复确定性链接问题。

# 3. 基于已有知识库笔记起草文章
使用 wiki-writes，优先参考现有 structure-notes 与 argument-notes，起草一篇关于“如何评测 Agent？”的文章。
```

## 架构与文档

6 个阶段各自独立拆放在 [`skills/`](./skills) 目录下，职责清晰隔离：

| 阶段 | 技能名称 | 核心职责 | 主要产出 |
| :---: | :--- | :--- | :--- |
| **01** | [`source-analysis`](./skills/source-analysis/SKILL.md) | 拆解单份原始资料（结构、论点、候选笔记与证据），不直接改写正式笔记 | `.cache/<source-id>-analysis.md` |
| **02** | [`wiki-generation`](./skills/wiki-generation/SKILL.md) | 读取交接文档，写入或更新永久笔记、参考笔记、论点笔记与主题笔记 | `wiki/**` + `outputs/processing/<source-id>-report.md` |
| **03** | [`wiki-links`](./skills/wiki-links/SKILL.md) | 审计坏链、`supports` / `next` 推理链与层级规范，仅执行确定性修复 | 链接块清理与审计报告 |
| **04** | [`wiki-rank`](./skills/wiki-rank/SKILL.md) | 对主题或领域概念做降秩分析，识别最小生成因素与相邻概念边界 | 概念边界判断依据 |
| **05** | [`wiki-review`](./skills/wiki-review/SKILL.md) | 复审遗留项与主题边界，决定更新、新建、合并、拆分、重命名或延后 | 明确的结构调整动作 |
| **06** | [`wiki-writes`](./skills/wiki-writes/SKILL.md) | 优先从 `structure-notes`、`argument-notes` 与 `permanent-notes` 取材成文 | `outputs/writes/*.md` |

- **安全边界**：每次只处理单份原始资料；不生成无挂接的孤立永久笔记；无法自动裁决的语义合并与拆分统一输出 `---REVIEW---` 区块交由人工确认。
- **规则与脚本**：详细模板与校验规则见 `skills/*/references/`，确定性链接清理与审计脚本位于 [`skills/wiki-links/scripts/`](./skills/wiki-links/scripts)。建议仅同步 `skills/`，`raw/`、`.cache/`、`wiki/`、`outputs/` 与 `archive/` 留在你自己的知识库仓库中。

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
