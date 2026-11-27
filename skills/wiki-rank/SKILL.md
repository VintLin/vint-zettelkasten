---
name: wiki-rank
description: Use when Codex needs to reduce one theme, domain concept, or proposed parent-question concept to irreducible generators before deciding theme boundaries, argument scope, adjacent-concept differences, merges, splits, renames, or concept-level review.
---

# Wiki Rank

Use this skill for concept-level reduction. It is not part of the routine `source-analysis -> wiki-generation` path unless the source forces a theme-concept review.

## Input And Output

| Item | Rule |
| --- | --- |
| Input | One theme concept, domain concept, or proposed parent-question concept. |
| Context | Minimum neighboring theme, argument, or permanent notes needed to distinguish the concept. |
| Output | Concise Markdown analysis in `outputs/analysis/`, unless the user names another path. |

## Core Question

Find the smallest independent generators that can regenerate the observed phenomena of the concept. Do not merely list key points.

## Four Tests

| Test | Pass condition |
| --- | --- |
| `generation` | Generators explain the major observed phenomena. |
| `minimality` | Removing one generator leaves something important unexplained. |
| `independence` | Generators can vary independently in real cases. |
| `predictive coverage` | Generators explain likely new phenomena beyond the initial list. |

## Workflow

1. Name the concept and state what is not being judged yet.
2. List only the recurring phenomena the concept must explain.
3. Propose candidate generators and compress until they still explain the phenomena.
4. Run the four tests; revise if any fail.
5. Distinguish the concept from adjacent themes or parent questions at the generator level.
6. Derive boundary implications: what belongs inside, what stays outside, and the likely argument range.

## Repository Order

1. `wiki-rank` when a theme concept, proposed parent question, or neighboring boundary is unclear.
2. `wiki-review` to convert the rank result into a structural decision.
3. `wiki-generation` or direct wiki edits only after the concept boundary is clear.

## Output Style

- Keep the analysis concept-first, not file-first.
- Prefer short prose over templates unless the user asks otherwise.
- End theme reviews with the generators, nearest contrasting concept, implied boundary, and likely argument range.
