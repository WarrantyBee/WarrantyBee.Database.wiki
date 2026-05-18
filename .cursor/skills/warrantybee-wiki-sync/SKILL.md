---
name: warrantybee-wiki-sync
description: >-
  Synchronizes WarrantyBee.Database.wiki with schema changes from WarrantyBee.Database.
  Use after adding tables, stored procedures, or changing developer setup / seed order.
---

# Wiki Sync Workflow

## 1. Identify changes

Diff `WarrantyBee.Database` for:

- New/altered `src/tables/tbl*`
- New/altered `src/procs/usp_*`, `src/functions/ufn_*`
- `Developer-Setup.md` impacts (seed order, migration flags)

## 2. Update Tables.md

For each table:

- Add `# tblName` section (alphabetical or logical grouping — match existing style)
- Document columns, uniques, checks, FKs
- Note `void` soft-delete behavior if non-obvious

## 3. Update Stored-Procedures.md / Functions.md

- Parameter table with types and direction (IN/OUT)
- Transaction boundaries if multi-step
- Cross-reference tables touched

## 4. Home.md

- Update TOC links if new major sections
- Refresh schema image reference if `resources.png` changed in Database repo

## 5. Developer-Setup.md

- Verify seed file list and order matches `src/tables/*/data.sql`
- Fix typos (e.g. `data-sql` → `data.sql`) when found

## PR description template

```markdown
## Wiki sync for [feature/issue]

- Tables: tblX, tblY
- Procs: usp_A, usp_B
- Setup changes: yes/no

Pairs with WarrantyBee/WarrantyBee.Database#NN
```

## Quality check

- [ ] No documented object missing from Database `main`
- [ ] Parameter names match API repository registrations
- [ ] No credentials committed
