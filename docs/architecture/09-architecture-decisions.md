# 9. Architecture decisions

Each decision is one ADR file in [../adr/](../adr/README.md). The index with status and date is
in [../adr/README.md](../adr/README.md). Every decision listed in the solution strategy
([04](04-solution-strategy.md)) has an ADR, except the validation, error handling and sample data
choices, which are described in [08](08-crosscutting-concepts.md).

| ADR | Title | Status | Date | Decision in one line |
|-----|-------|--------|------|----------------------|
| [0001](../adr/0001-record-architecture-decisions.md) | Record architecture decisions | accepted | 2026-12-05 | Decisions are recorded as numbered ADRs in `docs/adr/` |
| [0002](../adr/0002-desktop-app-with-python-and-tkinter.md) | Build a desktop app with Python and Tkinter | accepted | 2026-10-30 | A desktop window with Tk, not a web app |
| [0003](../adr/0003-json-and-csv-files-for-data.md) | Store data in JSON and CSV files | accepted | 2026-10-30 | Five local files in `data/`, no database |
| [0004](../adr/0004-rules-and-permissions-in-manager.md) | Keep rules and permissions in BazarManager | accepted | 2026-10-30 | The manager enforces roles, the GUI only shows them |
| [0005](../adr/0005-numpy-for-statistics-only.md) | Use NumPy for statistics and basket totals | accepted | 2026-10-30 | NumPy for maths only, the rules stay in plain Python |
| [0006](../adr/0006-pbkdf2-password-hashing.md) | Hash passwords with PBKDF2 from the standard library | accepted | 2026-10-30 | Salted PBKDF2-HMAC-SHA256 with 200,000 rounds |

Dates for ADRs 0002 to 0006 are the earliest evidence in the repository (the TDD report dated
2026-10-30). The original decision dates are unknown.

Previous: [8. Crosscutting concepts](08-crosscutting-concepts.md). Next:
[10. Quality requirements](10-quality-requirements.md).
