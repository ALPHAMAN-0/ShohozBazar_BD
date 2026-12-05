# Architecture Decision Records

Architecture Decision Records (ADRs) explain the significant technical choices in this
project, and why they were made. Each ADR is one short Markdown file. Numbers only go up.

Format: Nygard style, as described at https://adr.github.io. Start a new ADR from
[template.md](template.md).

Rules:

- An accepted ADR is never rewritten. To change a decision, write a new ADR and mark the
  old one as superseded.
- ADRs 0002 to 0006 were reconstructed from the code. Their `Backfilled` line says so.

| ADR | Title | Status | Date |
|-----|-------|--------|------|
| [0001](0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 |
| [0002](0002-desktop-app-with-python-and-tkinter.md) | Build a desktop app with Python and Tkinter | accepted | 2026-10-30 |
| [0003](0003-json-and-csv-files-for-data.md) | Store data in JSON and CSV files | accepted | 2026-10-30 |
| [0004](0004-rules-and-permissions-in-manager.md) | Keep rules and permissions in BazarManager | accepted | 2026-10-30 |
| [0005](0005-numpy-for-statistics-only.md) | Use NumPy for statistics and basket totals | accepted | 2026-10-30 |
| [0006](0006-pbkdf2-password-hashing.md) | Hash passwords with PBKDF2 from the standard library | accepted | 2026-10-30 |

Dates for ADRs 0002 to 0006 are the date of the earliest evidence in the repository: the
TDD evidence report at [releases/v1.0/bazarwatch-bd.tdd.md](../releases/v1.0/bazarwatch-bd.tdd.md),
which describes the work built on these choices. The original decision dates are unknown.
