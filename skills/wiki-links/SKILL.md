---
name: wiki-links
description: Use when Codex needs to audit or deterministically repair Zettelkasten wiki link integrity, broken wikilinks, `supports` / `next` chains, permanent-note reachability, layer rules, or canonical `Links` / `References` blocks.
---

# Wiki Links

Use this skill for repository link maintenance. It covers deterministic audits and repairs; semantic argument decisions must be fixed in notes before running repair scripts.

## Read First

- `references/link-rules.md`

## Modes

| Mode | Use when |
| --- | --- |
| `audit` | Inspect link health, empty links, broken targets, hidden-folder targets, orphan notes, or layer-rule violations without changing files. |
| `fix` | Apply deterministic repairs after argument logic is already correct. |

## Workflow

1. Decide `audit` or `fix`.
2. If argument order or meaning changed, update the argument note manually first.
3. Run audit and inspect the relevant issue class.
4. Run fix only for deterministic issues.
5. Re-run audit until the relevant issue class is zero or only semantic issues remain.

## Commands

Audit the whole wiki:

```bash
python3 .agents/skills/wiki-links/scripts/audit_argument_links.py
```

Audit selected argument notes:

```bash
python3 .agents/skills/wiki-links/scripts/audit_argument_links.py \
  wiki/argument-notes/20260414-如何构建长期有效的学习系统.md
```

Sync argument-derived `supports` / `next`:

```bash
python3 .agents/skills/wiki-links/scripts/sync_argument_links.py --apply
```

Sync selected arguments and prune disallowed residue:

```bash
python3 .agents/skills/wiki-links/scripts/sync_argument_links.py --apply --prune-disallowed \
  wiki/argument-notes/20260414-如何构建长期有效的学习系统.md
```

Clean permanent-note `Links` blocks without changing chain order:

```bash
python3 .agents/skills/wiki-links/scripts/clean_permanent_links.py --apply
```

Normalize permanent-note and reference-note structural residue:

```bash
python3 .agents/skills/wiki-links/scripts/normalize_permanent_references.py --apply
```

## Boundaries

- Do not auto-fix semantic chain decisions, missing bridge-note content, ambiguous note targets, or argument boundaries.
- Broken `[[wikilink]]` targets in `wiki/` are repository issues and must not be ignored.
- Links that only resolve through hidden directories such as `archive/.cache/` are broken for Obsidian use.
- Prefer filename-only wikilinks in permanent-note `References` when the source file is in the vault.

## Layer Rules

- `structure-notes` only point to `argument-notes`.
- `argument-notes` only hold structural links with `structure-notes` and `permanent-notes`.
- `permanent-notes` use `supports` for argument notes and `next` for the next permanent note in the same chain.
- `reference-notes` do not use `supports` / `next`; `Links` are for related permanent notes, and `References` use `from` / `references` / `url`.
