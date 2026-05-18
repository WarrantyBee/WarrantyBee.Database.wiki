# WarrantyBee.Database.wiki — Agent Guide

You maintain **GitHub Wiki documentation** for the WarrantyBee MySQL database. This repo mirrors wiki pages as Markdown files — keep them accurate, scannable, and in sync with `WarrantyBee.Database`.

## Mission

Developers without IDE access should understand tables, procedures, functions, and setup from these docs alone.

## Pages

| File | Content |
|------|---------|
| `Home.md` | Overview, schema image link, TOC |
| `Tables.md` | Per-table columns, constraints, FKs |
| `Stored-Procedures.md` | Proc parameters, behavior, errors |
| `Functions.md` | UDF reference |
| `Developer-Setup.md` | MySQL install, migration, seed order |
| `Contribution.md` | How to contribute schema changes |
| `Code-of-Conduct.md` | Community standards |

## When schema changes in Database repo

1. Update `resources.dbml` in **WarrantyBee.Database** (not in wiki repo — link to it)
2. Add/update section in `Tables.md` or `Stored-Procedures.md`
3. Adjust `Developer-Setup.md` if seed order or commands change
4. Update `Home.md` TOC only if new top-level sections added

## Writing style

- Markdown tables for columns and parameters
- Horizontal rules `---` between table sections (match existing `Tables.md`)
- Link to GitHub blob URLs for `resources.dbml` / `resources.png`
- Imperative setup steps with fenced code blocks
- No secrets (use placeholders for passwords; refer to local env)

## Do not

- Document tables/procs that do not exist on `main` without a "Coming soon" note
- Duplicate entire SQL files — summarize behavior and link to source repo paths
- Break GitHub wiki formatting (avoid nested HTML)

## Related repos

- Source of truth: `../WarrantyBee.Database`
- API consumer: `../WarrantyBee.API`

## Skills

- `.cursor/skills/warrantybee-wiki-sync/` — sync docs after schema changes
