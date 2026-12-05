# 9. Architecture decisions

Each decision is one record in the [ADR folder](../04-adr/README.md). The table lists every record.
The ADRs explain the choices in the [solution strategy](04-solution-strategy.md).

| ADR | Title | Status | Date | Decision in one line |
|-----|-------|--------|------|----------------------|
| [0001](../04-adr/0001-use-markdown-architectural-decision-records.md) | Use Markdown Architectural Decision Records | accepted | 2026-12-05 | Decisions are recorded as numbered MADR files in `docs/04-adr/` |
| [0002](../04-adr/0002-desktop-app-with-python-and-tkinter.md) | Build a desktop app with Python and Tkinter | accepted | 2026-10-30 | A desktop window with Tk, not a web app |
| [0003](../04-adr/0003-json-and-csv-files-for-data.md) | Store data in JSON and CSV files | accepted | 2026-10-30 | Five local files in `data/`, no database |
| [0004](../04-adr/0004-rules-and-permissions-in-manager.md) | Keep rules and permissions in BazarManager | accepted | 2026-10-30 | The manager enforces the roles; the window only shows them |
| [0005](../04-adr/0005-numpy-for-statistics-only.md) | Use NumPy for statistics and basket totals | accepted | 2026-10-30 | NumPy for the arithmetic only; the rules stay in plain Python |
| [0006](../04-adr/0006-pbkdf2-password-hashing.md) | Hash passwords with PBKDF2 from the standard library | accepted | 2026-10-30 | Salted PBKDF2-HMAC-SHA256 with 200,000 rounds |
| [0007](../04-adr/0007-save-data-files-by-replacing-them.md) | Save each data file by writing a copy and replacing the old one | accepted | 2026-10-30 | Write a `.tmp` file, then replace the old file, so a crash keeps the last full file |

The dates of ADRs 0002 to 0007 are the earliest evidence in git. The original decision dates are
unknown.

**Evidence:** `docs/04-adr/README.md`, the ADR files, `plan.md`
