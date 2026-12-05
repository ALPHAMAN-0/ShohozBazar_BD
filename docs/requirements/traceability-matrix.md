# Requirements traceability matrix

Date of this review: 2026-12-05. This matrix links each requirement to its design, its code and
its tests. It covers the current code in the repository.

## Where the requirements came from
The repository has no requirements issue list. The requirements come from two files:

- `README.md`: the feature list ("What it does") and the rules.
- `plan.md`: the course specification. Its sections 2 to 10 hold the scope, roles, rules and
  screens. Its section 18 maps each course requirement (FR-1 to FR-7) to the plan.

The IDs `FR-01` to `FR-18` (functional) and `NFR-01` to `NFR-05` (non-functional) are assigned
here. They are not in the repository.

## Status legend
| Status | Meaning |
|--------|---------|
| Implemented | The code for the requirement exists in the files named |
| Partial | Some of the requirement is in the code |
| Not implemented | Described in the docs but missing from the code |
| Unverified | The static reading cannot tell whether the requirement holds |

Verification lists test files. A test file is listed when the TDD evidence report
(`docs/releases/v1.0/bazarwatch-bd.tdd.md`, section 4) or the module name points to it. The
test code was not run during this review.

## Requirements

| ID | Requirement | Source | Design (arc42 / ADR) | Implementation | Verification | Status |
|----|-------------|--------|----------------------|----------------|--------------|--------|
| FR-01 | On a first run, create the first Admin account. No self sign-up | `plan.md` section 3 and 10 | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-rules-and-permissions-in-manager.md) | `manager.py`, `gui/login_view.py` | `tests/test_gui.py` | Implemented |
| FR-02 | Log in with username and password. A wrong password or username is refused | `README.md`, "Roles and permissions"; `plan.md` section 3 | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0006](../adr/0006-pbkdf2-password-hashing.md) | `auth.py`, `manager.py`, `gui/login_view.py` | `tests/test_auth.py`, `tests/test_manager.py` | Implemented |
| FR-03 | Log a price by choosing a product and a market from lists, with a date and a price from 0.01 to 100,000. A future date is refused | `README.md`, "Log a price"; `plan.md` section 9 | [§6](../architecture/06-runtime-view.md) (scenario 2) | `manager.py`, `validators.py`, `gui/log_price_tab.py` | `tests/test_validators.py`, `tests/test_manager.py` | Implemented |
| FR-04 | Label each price Normal, Watch or Spike, using the z-score and the percent over the reference price | `README.md`, "How the alerts work"; `plan.md` section 5 | [§5](../architecture/05-building-block-view.md), [§10](../architecture/10-quality-requirements.md) | `analytics.py`, `models.py`, `gui/log_price_tab.py`, `gui/records_tab.py` | `tests/test_analytics.py` | Implemented |
| FR-05 | Search records by text, and filter by product, market, user, level and date range | `README.md`, "Search and filter records"; `plan.md` section 10 | [§5](../architecture/05-building-block-view.md) | `manager.py`, `gui/records_tab.py` | `tests/test_review_fixes.py` | Implemented |
| FR-06 | Edit a price record. A Member edits only their own records. An Admin edits any | `README.md`, "Roles and permissions"; `plan.md` section 3 | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-rules-and-permissions-in-manager.md) | `manager.py`, `models.py`, `gui/records_tab.py` | `tests/test_manager.py` | Implemented |
| FR-07 | Delete a price record. Admin only | `README.md`, "Roles and permissions"; `plan.md` section 3 | [ADR-0004](../adr/0004-rules-and-permissions-in-manager.md) | `manager.py`, `gui/records_tab.py` | `tests/test_manager.py` | Implemented |
| FR-08 | Admin adds, edits, sets reference prices of, and removes products. A product with records cannot be removed | `README.md`, "Admin tab"; `plan.md` sections 3 and 4 | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-rules-and-permissions-in-manager.md) | `manager.py`, `gui/admin_tab.py` | `tests/test_manager.py` | Implemented |
| FR-09 | Admin adds markets, and removes a market that has no records | `README.md`, "Admin tab"; `plan.md` section 3 | [§5](../architecture/05-building-block-view.md) | `manager.py`, `gui/admin_tab.py` | `tests/test_review_round_two.py` | Implemented |
| FR-10 | Admin adds a member, removes a member (records are kept) and resets a password. Usernames are unique, ignoring case | `plan.md` section 3 | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0004](../adr/0004-rules-and-permissions-in-manager.md) | `manager.py`, `gui/admin_tab.py` | `tests/test_manager.py` | Implemented |
| FR-11 | Any user changes their own password. An Admin can change any password | `plan.md` section 3 | [§8](../architecture/08-crosscutting-concepts.md) | `manager.py`, `gui/app.py` | `tests/test_manager.py` | Implemented |
| FR-12 | Show per-product statistics: count, mean, median, min, max, standard deviation, reference price and latest price | `README.md`, "Statistics and alerts"; `plan.md` section 10 | [§5](../architecture/05-building-block-view.md), [ADR-0005](../adr/0005-numpy-for-statistics-only.md) | `analytics.py`, `gui/stats_tab.py` | `tests/test_analytics.py` | Implemented |
| FR-13 | Show the cheapest market for each product over the recent window (14 days by default) | `README.md`, "Cheapest market and basket planning"; `plan.md` section 5 | [§6](../architecture/06-runtime-view.md) (scenario 3), [ADR-0005](../adr/0005-numpy-for-statistics-only.md) | `analytics.py`, `gui/dashboard_tab.py` | `tests/test_analytics.py` | Implemented |
| FR-14 | Plan each user's basket: best single market, split plan, saving and budget status | `README.md`, "Cheapest market and basket planning"; `plan.md` section 5 | [§6](../architecture/06-runtime-view.md) (scenario 3), [ADR-0005](../adr/0005-numpy-for-statistics-only.md) | `analytics.py`, `manager.py`, `gui/basket_tab.py` | `tests/test_analytics.py`, `tests/test_gui.py` | Implemented |
| FR-15 | Build and save the weekly text report for the 7 days to a chosen date, against the 7 days before, as a text file named with the end date | `README.md`, "Weekly report"; `plan.md` section 5 | [§6](../architecture/06-runtime-view.md) (scenario 4) | `reports.py`, `gui/stats_tab.py`, `gui/app.py` | `tests/test_reports.py`, `tests/test_review_fixes.py` | Implemented |
| FR-16 | Admin changes the alert thresholds, minimum history, recent-day window and the Bangla display switch. Values outside allowed ranges are refused | `README.md`, "How the alerts work"; `plan.md` section 9 | [§8](../architecture/08-crosscutting-concepts.md) | `manager.py`, `validators.py`, `config.py`, `gui/admin_tab.py` | `tests/test_validators.py`, `tests/test_review_fixes.py` | Implemented |
| FR-17 | Load and save the five data files. Set aside a corrupt file, skip a malformed CSV row, and report both | `README.md`, "The data files"; `plan.md` section 8 | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0003](../adr/0003-json-and-csv-files-for-data.md) | `storage.py` | `tests/test_storage.py`, `tests/test_unreadable_files.py`, `tests/test_review_round_two.py` | Implemented |
| FR-18 | Generate illustrative sample data with a fixed seed. Refuse to overwrite without `--force`. Accept `--end-date` | `README.md`, "Quick start"; `plan.md` section 12 | [§7](../architecture/07-deployment-view.md) | `generate_sample_data.py` | `tests/test_sample_data.py` | Implemented |
| NFR-01 | Data safety: a save never leaves a half-written file | `README.md`, "The data files"; `plan.md` section 8 | [§10](../architecture/10-quality-requirements.md) (QS-01), [ADR-0003](../adr/0003-json-and-csv-files-for-data.md) | `storage.py` | `tests/test_storage.py` | Implemented |
| NFR-02 | Role rules are enforced in the core, not only hidden in the interface | `README.md`, "Roles and permissions"; `plan.md` section 3 | [§5](../architecture/05-building-block-view.md), [ADR-0004](../adr/0004-rules-and-permissions-in-manager.md) | `manager.py`, `models.py` | `tests/test_manager.py` | Implemented |
| NFR-03 | Passwords are never stored or compared in plain text. Hashes use a random salt and a constant-time comparison | `plan.md` section 8; `auth.py` docstring | [§8](../architecture/08-crosscutting-concepts.md), [ADR-0006](../adr/0006-pbkdf2-password-hashing.md) | `auth.py` | `tests/test_auth.py` | Implemented |
| NFR-04 | The app stays open after an error. Expected errors show a message. Unexpected errors go to the error log | `plan.md` section 9; `gui/widgets.py` | [§8](../architecture/08-crosscutting-concepts.md) | `gui/widgets.py`, `validators.py` | `tests/test_gui.py` | Implemented |
| NFR-05 | Runs on Python 3.10 or newer and Tk 8.6 or newer, on Windows, macOS and Linux. Text files are UTF-8, so Bangla text survives | `README.md`, "Requirements"; `plan.md` sections 6 and 8 | [§2](../architecture/02-architecture-constraints.md), [§10](../architecture/10-quality-requirements.md) | `pyproject.toml`, `requirements.txt`, `storage.py` | None (no automated test) | Unverified |

## Coverage summary
- Requirements: 23 in total, 18 functional (FR) and 5 non-functional (NFR).
- Status: 22 Implemented, 0 Partial, 0 Not implemented, 1 Unverified (NFR-05).
- Automated tests: 22 of 23 list a test file. The test runs were not executed in this review.
- Named test cases: the TDD evidence report (section 4) names specific cases for 19 of the 22
  requirements that have a test file. FR-11, FR-12 and NFR-04 rely on a test file name only (see
  Gaps).
- Test count in the source: 465 test functions (`def test_`) in `tests/`. The TDD report says 444
  tests passed on its date, so the numbers differ. See [11](../architecture/11-risks-and-technical-debt.md).

## Gaps
Requirements with a test file but no named test case:
- FR-11 Changing one's own password.
- FR-12 Per-product statistics.
- NFR-04 Error handling in the interface.

Requirements where the named test cases cover only part of the requirement:
- FR-05 Search and filters. Only the malformed date filter is named.
- FR-08 Product management. Only the duplicate product ID case is named.
- FR-09 Market management. Only the removal with a different capitalisation is named.
- FR-10 Member management. Only the duplicate username case is named.

Requirements without any automated test:
- NFR-05 Runs on the listed Python and Tk versions and platforms. It cannot be checked by static
  reading.

Documented features missing from the code:
- None were found among the requirements above. Future work in `plan.md` section 19 is out of scope,
  and it is not listed here.
- `plan.md` section 14 (Day 6) lists screenshots. No image files exist in the repository.

Previous: see the [architecture index](../architecture/README.md).
