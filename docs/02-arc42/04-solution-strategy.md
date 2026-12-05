# 4. Solution strategy

This section gives the main technology choices and how they meet the quality goals. Each choice links
to the decision record that explains it.

## Key choices

| Goal or problem | Approach | Decision |
|-----------------|----------|----------|
| Language and interface | Python 3.10+ with Tkinter, in a desktop window. Runs with `python main.py` | [ADR-0002](../04-adr/0002-desktop-app-with-python-and-tkinter.md) |
| Data store | Five JSON and CSV files in `data/`. No database | [ADR-0003](../04-adr/0003-json-and-csv-files-for-data.md) |
| Rules and permissions | One manager object holds the data and enforces every role rule. The window only shows them | [ADR-0004](../04-adr/0004-rules-and-permissions-in-manager.md) |
| Statistics | NumPy for the mean, the standard deviation and the basket dot product. The alert rule stays in plain Python | [ADR-0005](../04-adr/0005-numpy-for-statistics-only.md) |
| Accounts | PBKDF2-HMAC-SHA256 with a random salt, from the standard library | [ADR-0006](../04-adr/0006-pbkdf2-password-hashing.md) |
| Data safety | Each save writes a `.tmp` file and then replaces the old file | [ADR-0007](../04-adr/0007-save-data-files-by-replacing-them.md) |
| Bad input | An exception tree in `validators.py`. The window shows the message of an expected error and logs an unexpected one | [section 8](08-crosscutting-concepts.md#error-handling) |
| Choices from lists | Product and market are chosen from lists, not typed, so typos cannot split the data (`plan.md`, section 4) | [section 5](05-building-block-view.md) |
| Sample data | A seeded generator with one planted spike, so the same demo data appears each run | [section 8](08-crosscutting-concepts.md#sample-data) |

## Layering

The code has three layers:

1. **The interface**, in `gui/` and `main.py`. It shows the data and passes the actions on.
2. **The manager and the rules**, in `manager.py`, `analytics.py`, `reports.py`, `validators.py`,
   `auth.py` and `models.py`.
3. **Storage and settings**, in `storage.py` and `config.py`.

The interface calls the manager for actions, and the analytics and report functions for views. The
manager calls the storage. Only `storage.py` reads and writes the five data files. The report
builder writes the report file itself.

## How the strategy meets the quality goals

| Quality goal (see [section 1](01-introduction-and-goals.md)) | Strategy |
|--------------------------------------------------------------|----------|
| Reliability | Safe saves, corrupt files set aside, malformed rows skipped and reported |
| Functional correctness | The rules are plain Python with tests for each rule (`tests/test_analytics.py`) |
| Security | Permission checks raise `PermissionDeniedError` in the manager; hashed passwords |
| Maintainability | One dependency, plain files, a small set of modules, and no Tkinter in the core |
| Usability | Errors show a message and the app stays open |

## Deployment approach

There is no build step and no hosting. The user installs Python and NumPy, and runs the app from the
project folder. See [section 7](07-deployment-view.md).

**Evidence:** `main.py`, `manager.py`, `storage.py`, `analytics.py`, `auth.py`, `validators.py`, `README.md`
