# Architecture Decision Records

This folder records the significant technical decisions of BazarWatch BD in the
[MADR](https://adr.github.io/madr/) format: one file per decision, numbered, never deleted.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 |
| [0002](0002-desktop-app-with-python-and-tkinter.md) | Build a desktop app with Python and Tkinter | accepted | 2026-10-30 |
| [0003](0003-json-and-csv-files-for-data.md) | Store data in JSON and CSV files | accepted | 2026-10-30 |
| [0004](0004-rules-and-permissions-in-manager.md) | Keep rules and permissions in BazarManager | accepted | 2026-10-30 |
| [0005](0005-numpy-for-statistics-only.md) | Use NumPy for statistics and basket totals | accepted | 2026-10-30 |
| [0006](0006-pbkdf2-password-hashing.md) | Hash passwords with PBKDF2 from the standard library | accepted | 2026-10-30 |
| [0007](0007-save-data-files-by-replacing-them.md) | Save each data file by writing a copy and replacing the old one | accepted | 2026-10-30 |

ADRs 0002 to 0007 were reconstructed from the code. Their "More Information" section says so.
The date of each is the earliest evidence in git; the original decision dates are unknown.

Rules:

- An accepted ADR is never rewritten. To change a decision, write a new ADR and mark the old one
  as `superseded by ADR-NNNN`. The only edit allowed to an accepted ADR is its status line.
- Numbers only go up. A number is never reused, even when an ADR is rejected.

## Adding a decision

1. Copy [template.md](template.md) to the next free number: `NNNN-short-title.md`.
2. Fill it in with `status: proposed`, and include it in the same commit (or pull request) as the
   code change.
3. Set `status: accepted` when the change lands, and add a row to this table and to
   [arc42 section 9](../02-arc42/09-architecture-decisions.md).
4. To change an accepted decision, write a new ADR and set the old one to
   `superseded by ADR-NNNN`. Do not edit the old ADR's content.
