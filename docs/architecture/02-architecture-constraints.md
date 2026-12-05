# 2. Architecture constraints

## Technical constraints
| Constraint | Source |
|------------|--------|
| Python 3.10 or newer | `pyproject.toml` (`requires-python`), `README.md` |
| Tk 8.6 or newer. Developed on Python 3.14 with Tk 9.0 on macOS | `README.md`, `plan.md` (section 6) |
| NumPy 1.24 or newer. No other third-party package | `requirements.txt`, `pyproject.toml`. The only third-party package used is NumPy. Other imports are from the standard library and the project's own modules (`auth.py`, `storage.py`, `manager.py`) |
| Data kept in local UTF-8 files. No database | `plan.md` (section 8), [ADR-0003](../adr/0003-json-and-csv-files-for-data.md) |
| Core modules do not import tkinter, so they can be tested without a display | `plan.md` (section 6), `README.md` ("Project layout") |
| Bangla text must survive on Windows, so every file uses UTF-8 | `plan.md` (section 8), `storage.py` |
| Dates use the clock of the computer (`date.today()`). Recent windows and the weekly report depend on it | `analytics.py`, `manager.py`, `reports.py` |
| Target platforms named in the repository: Windows and macOS (team), Debian or Ubuntu (Tk install hint) | `plan.md` (section 6), `README.md` |

## Organisational constraints
| Constraint | Source |
|------------|--------|
| A university group project, with a build scope of one week | `plan.md` (section 2) |
| The project is worth 40 marks, and it ends with a viva | `plan.md` (header, section 16) |
| Every member must be able to explain and modify all the code | `plan.md` (sections 15 and 16) |
| The team commits and pushes its own work. No automated commits | `plan.md` (section 15) |
| Suggested commit style: one commit for each finished module | `plan.md` (section 15) |
| The repository is public | `plan.md` (section 15) |

## Conventions
- Lint rules and formatter settings are in `pyproject.toml` (ruff, line length 88, target
  Python 3.10).
- Tests use the standard `unittest` module, in the `tests/` folder. Each test uses a temporary
  folder, so real data is never touched (`README.md`).
- Screens are in English. Product names also show their Bangla names, which can be hidden with
  a setting (`plan.md`, section 4).
- Sample data is labelled "illustrative, not real market prices" (`README.md`).
- Reference prices start empty. The Admin fills them from the TCB daily price list by hand
  (`config.py`, `plan.md` section 4).

## Legal and privacy constraints
- The app stores only usernames, hashed passwords, roles and price data. It does not store real
  names, phone numbers, email addresses or addresses (`plan.md`, section 1).

Previous: [1. Introduction and goals](01-introduction-and-goals.md). Next:
[3. Context and scope](03-context-and-scope.md).
