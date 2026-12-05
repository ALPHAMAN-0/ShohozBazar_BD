---
status: accepted
date: 2026-10-30
decision-makers: project maintainers
---

# Save each data file by writing a copy and replacing the old one

## Context and Problem Statement

Every change writes the data files (see [ADR-0003](0003-json-and-csv-files-for-data.md)). If the app or the computer stops in the middle of a write, a half-written file could stop the app from starting or lose prices. Data safety is the first quality goal (`docs/02-arc42/01-introduction-and-goals.md`). How should a save write a data file?

## Decision Drivers

* No half-written file after a crash or a power cut
* No new dependency
* The files stay plain UTF-8 text

## Considered Options

* Write the new content to a `.tmp` file next to the data file, then replace the old file with `os.replace`
* Write the data file in place
* SQLite transactions (not chosen in [ADR-0003](0003-json-and-csv-files-for-data.md))

## Decision Outcome

Chosen option: "Write a `.tmp` file, then replace the old file with `os.replace`", because a crash in the middle of a save leaves the last complete file in place, and the standard library does this with no new dependency. `storage.py` applies it to every data file: `_write_json` for the JSON files and `save_records` for the CSV file.

### Consequences

* Good, because a crash in the middle of a save leaves the old complete file.
* Good, because `tests/test_storage.py` checks that no `.tmp` file remains after a save.
* Bad, because every save still rewrites all five files (see ADR-0003).
* Bad, because a crash between the write and the replace leaves a `.tmp` file behind. No cleanup of such a file was found in `storage.py`. Git ignores `*.tmp` (`.gitignore`).

### Confirmation

`storage.py` calls `os.replace` in `_write_json` and `save_records`. `tests/test_storage.py` asserts that no `*.tmp` file is left in the data folder after a save.

## Pros and Cons of the Options

### Write the data file in place

* Good, because it is the simplest code.
* Bad, because a crash in the middle of the write leaves a half-written file (inferred as the reason it was not chosen).

### SQLite transactions

* Good, because a transaction either applies in full or not at all.
* Bad, because the data is not plain text, and a schema must be kept in step with the code (see ADR-0003).

## More Information

Backfilled on 2026-12-06 from the code. Evidence: `storage.py`, `tests/test_storage.py`, `.gitignore`. The original reasoning was not recorded; points marked (inferred) are reconstructed. The earliest git evidence is the commit that adds `storage.py` with `os.replace` (`ecadbe4`, 2026-10-30). This record was added in the documentation run of 2026-12-06.
