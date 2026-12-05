# ADR-0003: Store data in JSON and CSV files

**Date**: 2026-10-30
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-10-30 is the date of the TDD evidence report, which describes the work built on this choice.

## Context
The app runs on one device and holds a few hundred price rows. The sample data has 250 to 300
records (`plan.md`, section 12). The README says the data files are "plain text you can read
and edit". The course asks for persistent data through files (`plan.md`, section 18, FR-3).
`plan.md`, section 8, sets the rules for missing, corrupt and malformed files.

## Decision
All data lives in five files in the `data/` folder: `data/products.json`,
`data/price_records.csv`, `data/users.json`, `data/baskets.json` and `data/settings.json`.
The class `Storage` in `storage.py` is the only code that reads or writes them.

## Alternatives Considered
### Alternative 1: SQLite through the standard sqlite3 module
- **Pros**: Queries and transactions. Partial updates instead of whole-file rewrites.
- **Cons**: The data is not readable as plain text. A schema must be kept in step with the code.
- **Why not**: (inferred) the course plan asks for plain files and file handling
  (`plan.md`, sections 8 and 18).

### Alternative 2: A database server (for example PostgreSQL)
- **Pros**: Several devices could share one copy.
- **Cons**: Needs a server to run and to keep up.
- **Why not**: The online multi-device version is future work (`plan.md`, section 19).

## Consequences
### Positive
- No database to install or configure.
- The files can be opened in a text editor and copied as a folder to back up the data.

### Negative
- Every change rewrites whole files. `BazarManager.save_all` in `manager.py` writes all five.
- There is no file locking. Two running copies of the app can overwrite each other's changes.

### Risks
- Lost updates if two copies of the app write the same `data/` folder. Each file is still
  replaced safely (write a temporary file, then `os.replace`), so no file is half-written, but
  the last writer wins.
