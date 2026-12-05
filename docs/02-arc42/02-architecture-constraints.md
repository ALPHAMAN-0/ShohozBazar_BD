# 2. Architecture constraints

This section lists the limits that the architecture must respect: the technical ones, the
organisational ones (the course, the team) and the conventions the code follows.

## Technical constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| Python 3.10 or newer | `pyproject.toml` (`requires-python`), `README.md`, "Requirements" |
| Tk 8.6 or newer. Developed on Python 3.14 with Tk 9.0 on macOS | `README.md`, "Requirements"; `plan.md`, section 6 |
| NumPy 1.24 or newer. It is the only third-party package | `requirements.txt`, `pyproject.toml`. The other imports are from the standard library and the project's own modules |
| Data kept in five local UTF-8 files. No database | `storage.py`; [ADR-0003](../04-adr/0003-json-and-csv-files-for-data.md) |
| The core modules do not import Tkinter, so they can be tested without a display | `plan.md`, section 6; the imports of `analytics.py`, `manager.py`, `models.py`, `storage.py` |
| Every file is UTF-8, so Bangla text survives on Windows | `storage.py` (`encoding="utf-8"`); `plan.md`, section 8 |
| Dates come from the computer clock (`date.today()`). The recent window and the weekly report depend on it | `analytics.py`, `manager.py`, `reports.py`. See risk R-08 in [section 11](11-risks-and-technical-debt.md) |
| No network library is imported. The app makes no network calls | Imports of all `.py` files in the repository |
| Target platforms named in the repository: Windows and macOS (team), Debian or Ubuntu (Tk install hint) | `plan.md`, section 6; `README.md`; `main.py` |

## Organisational constraints

| Constraint | Background / evidence |
|------------|-----------------------|
| A university course group project with a one-week build scope | `plan.md`, section 2 |
| The project is worth 40 marks, and it ends with a viva | `plan.md`, header and section 16 |
| Every member must be able to explain and modify all the code | `plan.md`, sections 15 and 16 |
| The team commits and pushes its own work. No automated commits | `plan.md`, section 15 |
| Suggested commit style: one commit for each finished module | `plan.md`, section 15 |
| The repository is public. The plan suggests making it private until the marks are out | `plan.md`, section 15; risk R-02 in [section 11](11-risks-and-technical-debt.md) |

## Conventions

| Convention | Background / evidence |
|------------|-----------------------|
| Lint rules and formatter settings: ruff, line length 88, target Python 3.10 | `pyproject.toml` |
| Tests use the standard `unittest` module, in `tests/`. Each test uses a temporary folder, so real data is never touched | `README.md`, "Running the tests"; `tests/test_storage.py` |
| Screens are in English. Product names also show their Bangla names, which a setting can hide | `plan.md`, section 4; `config.py` (`show_bangla_names`) |
| Sample data is labelled "illustrative, not real market prices" | `README.md`; `generate_sample_data.py` |
| Reference prices start empty. The Admin types them in from the TCB list | `config.py` (`DEFAULT_PRODUCTS`); `plan.md`, section 4 |
| Money is in taka (Tk) and budget messages show two decimals | `analytics.py` (`budget_status`) |

**Evidence:** `pyproject.toml`, `requirements.txt`, `config.py`, `storage.py`, `plan.md`, `README.md`
