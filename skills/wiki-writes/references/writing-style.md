# Writing Style & Output Contract

## Markdown And Output Contract

- 加粗用 `**bold**`，不要用 Org-mode 单星号。
- 标题从 `#` 开始，不跳级；默认只用一个一级标题。
- 正文默认不加小标题，除非用户明确要求分节。
- 图表只用 ASCII 字符：`+ - | / \ > < v ^ * = ~ . : # [ ] ( ) _ , ; ! ' "` 和空格。
- 文件名：`{date +%Y%m%dT%H%M%S}_{标题关键词}_write.md`
- 输出目录：`outputs/writes/`

File header:

```markdown
---
title: {标题}
date: {YYYY-MM-DD Day HH:MM}
tags:
  - write
identifier: {YYYYMMDDTHHMMSS}
author: Vint
---

# {标题}
```

## Voice And Shape

- One person thinking in public: not teaching, lecturing, chatting, or doing meta-commentary.
- Write to one concrete peer; do not invent personal experience, group authority, or trend-chasing.
- Prefer real uncertainty over vague hedging: `大概 70%` beats `可能`.
- Chinese should not feel translated: use direct verbs, cut inflated nouns, passive phrasing, mechanical connectors, and English sentence shape.
- Computer systems can be native metaphor when structurally accurate: cache invalidation, interrupts, virtual memory, scheduling, storage hierarchy, protocols.
- One essay, one core; each paragraph adds one cognitive increment.
- Start with a concrete scene or quiet friction-making judgment. End with a final discovery or open door, not a summary.
- Delete generic assistant prose, slogans, frameworks, formulaic negation, and quote-like punchlines.
