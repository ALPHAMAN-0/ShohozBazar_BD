# 4. Solution strategy

## Key choices
| Area | Choice | Why (short) | Record |
|------|--------|-------------|--------|
| Language and interface | Python 3.10+ with Tkinter, a desktop window | Runs with `python main.py`. Tk ships with Python. | [ADR-0002](../adr/0002-desktop-app-with-python-and-tkinter.md) |
| Data store | Five JSON and CSV files in `data/` | Plain text, no database to run | [ADR-0003](../adr/0003-json-and-csv-files-for-data.md) |
| Structure | One manager object holds all rules and permission checks | Rules can be tested without a window | [ADR-0004](../adr/0004-rules-and-permissions-in-manager.md) |
| Statistics | NumPy for mean, standard deviation and the basket dot product | Required by the course. The rule itself stays in plain Python. | [ADR-0005](../adr/0005-numpy-for-statistics-only.md) |
| Accounts | PBKDF2-HMAC-SHA256 with a random salt, from the standard library | No password in plain text, no extra package | [ADR-0006](../adr/0006-pbkdf2-password-hashing.md) |
| Data safety | Each save writes a temporary file, then replaces the old file | A crash cannot leave a half-written file | [08](08-crosscutting-concepts.md) |
| Bad input | Custom exception tree in `validators.py`. Every button handler catches `BazarError` and shows a message | The app never closes on a user mistake (`plan.md`, section 9) | [08](08-crosscutting-concepts.md) |
| Dropdowns | Product and market are chosen from lists, not typed | Typos cannot split the data (`plan.md`, section 4) | [05](05-building-block-view.md) |
| Sample data | A seeded generator with one planted spike | The same demo data every run | [08](08-crosscutting-concepts.md) |

## Layering
The code has three layers:

1. The interface, in `gui/` and `main.py`. It shows data and passes actions on.
2. The manager and the rules, in `manager.py`, `analytics.py`, `reports.py`, `validators.py`,
   `auth.py` and `models.py`.
3. Storage, in `storage.py`, and the settings in `config.py`.

The interface calls the manager and the report and analytics functions. The manager calls
storage. Storage is the only layer that touches files.

## How the strategy meets the quality goals
| Quality goal (see [01](01-introduction-and-goals.md)) | Strategy |
|--------------------------------------------------------|----------|
| Data safety | Safe writes, corrupt files set aside, skipped rows kept on save |
| Correct rules | Rules in plain Python with NumPy only for maths. Tests for each rule. |
| Role rules in the core | Permission checks raise `PermissionDeniedError` in the manager |
| Simple to run and explain | One dependency, plain files, a small set of modules |

Previous: [3. Context and scope](03-context-and-scope.md). Next:
[5. Building block view](05-building-block-view.md).
