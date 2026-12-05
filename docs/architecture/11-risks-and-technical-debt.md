# 11. Risks and technical debt

Each risk comes from the code, the data files or the docs. Priority is the reviewer's call.

| ID | Risk or debt | Evidence | Suggested mitigation |
|----|--------------|----------|----------------------|
| R-01 | Demo passwords are written in plain text in the README, and the demo accounts' salted hashes are committed in `data/users.json` | `README.md`, "Demo accounts" table. `plan.md`, section 8, says `users.json` holds salted hashes | Keep the demo accounts demo-only. Remove the password table from the README, or replace the demo accounts with new random passwords. Do not reuse these passwords anywhere |
| R-02 | The repository is public while the course plan advises keeping it private until marks are out | `plan.md`, section 15 | Owner decision. If it stays public, remove sensitive demo material as in R-01 |
| R-03 | Lost updates if two copies of the app write the same data folder | `manager.py` `save_all` writes all five files. No lock file exists. See [ADR-0003](../adr/0003-json-and-csv-files-for-data.md) | Check for a running copy at start-up with a lock file. Or move the records to SQLite |
| R-04 | Every change rewrites all five files | `manager.py`, `save_all` is called by each change and by login | Write only the changed file. Time the save with a large file before changing (not measured) |
| R-05 | Changing the hash iteration count breaks every existing login | `auth.py` `ITERATIONS` is a constant. The stored record has only salt and hash (`plan.md`, section 8) | Store the iteration count with each hash, and migrate on the next login. See [ADR-0006](../adr/0006-pbkdf2-password-hashing.md) |
| R-06 | Anyone with file access can edit `users.json` and replace a hash, which takes over an account | Data files are plain text, by design ([ADR-0003](../adr/0003-json-and-csv-files-for-data.md)) | Accepted for a single-computer app. Rely on operating-system file permissions |
| R-07 | No login attempt limit or session timeout | `manager.py` `login` has no counter | Accepted for a single-computer app. Add a limit if the app ever runs on a shared machine |
| R-08 | Results depend on the clock. The recent window, the weekly report and "not priced today" use `date.today()` | `analytics.py`, `manager.py` (`dashboard_summary`, `products_not_priced_today`), `reports.py` | Pass the date in from the caller, so that tests and reports are repeatable |
| R-09 | The sample data goes stale. After 14 days the cheapest-market and basket results are empty | `README.md`, "Quick start" | Regenerate with `--end-date` before a demo, as the README says |
| R-10 | Documented counts disagree | `docs/releases/v1.0/bazarwatch-bd.tdd.md` says 444 tests and 105 plan checks. `README.md` says 465 tests and 106 checks. The `def test_` count in `tests/` is 465 | Update the TDD report and the README from one test run |
| R-11 | Interface tests are skipped without a display | `README.md`, "Running the tests" | Run the suite on a desktop, or with a virtual display on a build machine |
| R-12 | Bangla text depends on fonts and on the operating system | `plan.md`, section 4, and the `show_bangla_names` setting | Keep the setting. Check the demo computer |
| R-13 | The error log has no rotation | `gui/widgets.py` `setup_error_log` uses a plain file handler | Add rotation if the app runs for a long time |
| R-14 | `manager.py` holds many areas in one class (about 660 lines) | `manager.py` | Split by area (users, catalogue, records, baskets) when the next rule changes there |
| R-15 | Reference prices are typed in by hand from the TCB list. No import exists | `config.py`, `plan.md`, section 19 | Future work. An import would need a format check |
| R-16 | Planned screenshots are missing | `plan.md`, section 14 (Day 6) lists screenshots. No image files exist in the repository | Add them to the docs when the report is written |

Previous: [10. Quality requirements](10-quality-requirements.md). Next:
[12. Glossary](12-glossary.md).
