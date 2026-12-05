# Requirements traceability matrix

This matrix links each requirement to its design, its code and its tests. It was traced on
2026-12-06 against the code at commit `aaaaa2c`. The test runs were not executed for this matrix:
Verification lists the test files, and the test code was only read.

## Where the requirements came from

The repository has no requirements issue list. The requirements come from two files:

- `README.md`: the feature list ("What it does") and the rules.
- `plan.md`: the course specification. Its sections 2 to 10 hold the scope, the roles, the rules and
  the screens. Its section 18 maps each course requirement to the plan.

The IDs `FR-01` to `FR-20` (functional) and `NFR-01` to `NFR-07` (non-functional) are assigned here.
They are not in the repository.

## Status legend

| Status | Meaning |
|--------|---------|
| Implemented | The code for the requirement exists in the files named, and does what it says |
| Partial | Some of the requirement is in the code |
| Not implemented | Described in the docs but missing from the code |
| Unverified | Reading the code cannot tell whether the requirement holds |
| Removed | Dropped, kept for history |

## Functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| FR-01 | On a first run, create the first Admin account. No self sign-up | `plan.md`, sections 3 and 10 | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-rules-and-permissions-in-manager.md) | `manager.py`, `gui/login_view.py` | `tests/test_gui.py` | Implemented |
| FR-02 | Log in with a username and a password. A wrong username or a wrong password is refused | `README.md`, "Roles and permissions"; `plan.md`, section 3 | [§8](../02-arc42/08-crosscutting-concepts.md#authentication-and-roles), [ADR-0006](../04-adr/0006-pbkdf2-password-hashing.md) | `auth.py`, `manager.py`, `gui/login_view.py` | `tests/test_auth.py`, `tests/test_manager.py` | Implemented |
| FR-03 | Log a price by choosing a product and a market from lists, with a date and a price from 0.01 to 100,000. A future date is refused | `README.md`, "What it does"; `plan.md`, section 9 | [§6](../02-arc42/06-runtime-view.md#scenario-2-a-member-logs-a-price) | `manager.py`, `validators.py`, `gui/log_price_tab.py` | `tests/test_validators.py`, `tests/test_manager.py` | Implemented |
| FR-04 | Label each price Normal, Watch or Spike, using the z-score against the history and the percent over the reference price | `README.md`, "How the alerts work"; `plan.md`, section 5 | [§5](../02-arc42/05-building-block-view.md), [§10](../02-arc42/10-quality-requirements.md), [C4 Level 3](../03-c4-model/03-component.md#desktop-app) | `analytics.py`, `models.py`, `gui/log_price_tab.py`, `gui/records_tab.py` | `tests/test_analytics.py` | Implemented |
| FR-05 | Search records by text, and filter them by product, market, user, level and date range | `README.md`, "Search and filter records"; `plan.md`, section 10 | [§5](../02-arc42/05-building-block-view.md) | `manager.py`, `gui/records_tab.py` | `tests/test_review_fixes.py` | Implemented |
| FR-06 | Edit a price record. A Member edits only their own records. An Admin edits any record | `README.md`, "Roles and permissions"; `plan.md`, section 3 | [§8](../02-arc42/08-crosscutting-concepts.md#authentication-and-roles), [ADR-0004](../04-adr/0004-rules-and-permissions-in-manager.md) | `manager.py`, `models.py`, `gui/records_tab.py` | `tests/test_manager.py` | Implemented |
| FR-07 | Delete a price record. Admin only | `README.md`, "Roles and permissions"; `plan.md`, section 3 | [ADR-0004](../04-adr/0004-rules-and-permissions-in-manager.md) | `manager.py`, `gui/records_tab.py` | `tests/test_manager.py` | Implemented |
| FR-08 | An Admin adds, edits, sets the reference price of, and removes products. A product with records cannot be removed | `README.md`, "Admin tab"; `plan.md`, sections 3 and 4 | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-rules-and-permissions-in-manager.md) | `manager.py`, `gui/admin_tab.py` | `tests/test_manager.py` | Implemented |
| FR-09 | An Admin adds markets, and removes a market that has no records | `README.md`, "Admin tab"; `plan.md`, section 3 | [§5](../02-arc42/05-building-block-view.md) | `manager.py`, `gui/admin_tab.py` | `tests/test_review_round_two.py` | Implemented |
| FR-10 | An Admin adds a member, removes a member (records are kept) and resets a password. Usernames are unique, ignoring case | `plan.md`, section 3 | [§8](../02-arc42/08-crosscutting-concepts.md#authentication-and-roles), [ADR-0004](../04-adr/0004-rules-and-permissions-in-manager.md) | `manager.py`, `gui/admin_tab.py` | `tests/test_manager.py` | Implemented |
| FR-11 | Any user changes their own password. An Admin can change any password | `plan.md`, section 3 | [§8](../02-arc42/08-crosscutting-concepts.md#authentication-and-roles) | `manager.py`, `gui/app.py` | `tests/test_manager.py` | Implemented |
| FR-12 | Show per-product statistics: count, mean, median, min, max, standard deviation, reference price and latest price | `README.md`, "Statistics and alerts"; `plan.md`, section 10 | [§5](../02-arc42/05-building-block-view.md), [ADR-0005](../04-adr/0005-numpy-for-statistics-only.md) | `analytics.py`, `gui/stats_tab.py` | `tests/test_analytics.py` | Implemented |
| FR-13 | Show the cheapest market for each product over the recent window (14 days by default) | `README.md`, "Cheapest market and basket planning"; `plan.md`, section 5 | [§6](../02-arc42/06-runtime-view.md#scenario-3-plan-the-weekly-basket), [ADR-0005](../04-adr/0005-numpy-for-statistics-only.md) | `analytics.py`, `gui/dashboard_tab.py` | `tests/test_analytics.py` | Implemented |
| FR-14 | Plan each user's basket: best single market, split plan, saving and budget status | `README.md`, "Cheapest market and basket planning"; `plan.md`, section 5 | [§6](../02-arc42/06-runtime-view.md#scenario-3-plan-the-weekly-basket), [ADR-0005](../04-adr/0005-numpy-for-statistics-only.md) | `analytics.py`, `manager.py`, `gui/basket_tab.py` | `tests/test_analytics.py`, `tests/test_gui.py` | Implemented |
| FR-15 | Build and save the weekly text report for the 7 days to a chosen date, against the 7 days before, as a text file named with the end date | `README.md`, "Weekly report"; `plan.md`, section 5 | [§6](../02-arc42/06-runtime-view.md#scenario-4-save-the-weekly-report) | `reports.py`, `gui/stats_tab.py`, `gui/app.py` | `tests/test_reports.py`, `tests/test_review_fixes.py` | Implemented |
| FR-16 | An Admin changes the alert thresholds, the minimum history, the recent-day window and the Bangla display switch. Values outside the allowed ranges are refused | `README.md`, "How the alerts work"; `plan.md`, section 9 | [§8](../02-arc42/08-crosscutting-concepts.md#configuration) | `manager.py`, `validators.py`, `config.py`, `gui/admin_tab.py` | `tests/test_validators.py`, `tests/test_review_fixes.py` | Implemented |
| FR-17 | Load and save the five data files. Set aside a corrupt file, skip a malformed CSV row, and report both | `README.md`, "The data files"; `plan.md`, section 8 | [§8](../02-arc42/08-crosscutting-concepts.md#persistence), [ADR-0003](../04-adr/0003-json-and-csv-files-for-data.md) | `storage.py` | `tests/test_storage.py`, `tests/test_unreadable_files.py`, `tests/test_review_round_two.py` | Implemented |
| FR-18 | Generate illustrative sample data with a fixed seed. Refuse to overwrite without `--force`. Accept `--end-date` | `README.md`, "Quick start"; `plan.md`, section 12 | [§7](../02-arc42/07-deployment-view.md) | `generate_sample_data.py` | `tests/test_sample_data.py` | Implemented |
| FR-19 | Each user keeps their own basket items, quantities and weekly budget. A user changes only their own basket, and an Admin can change any basket | `README.md`, "Roles and permissions"; `plan.md`, section 3 | [§5](../02-arc42/05-building-block-view.md#level-2-manager-managerpy), [§6](../02-arc42/06-runtime-view.md#scenario-3-plan-the-weekly-basket) | `manager.py`, `gui/basket_tab.py` | `tests/test_manager.py`, `tests/test_gui.py` | Implemented |
| FR-20 | The dashboard shows the headline counts (products, markets, records and the user's own records), the cheapest market per product and the products not priced today | `plan.md`, section 10 | [§5](../02-arc42/05-building-block-view.md#level-2-interface-gui) | `manager.py`, `gui/dashboard_tab.py` | `tests/test_manager.py` | Implemented |

## Non-functional requirements

| ID | Requirement | Source | Design | Implementation | Verification | Status |
|----|-------------|--------|--------|----------------|--------------|--------|
| NFR-01 | Data safety: a save never leaves a half-written file | `README.md`, "The data files"; `plan.md`, section 8 | [§10](../02-arc42/10-quality-requirements.md) (QS-01), [ADR-0007](../04-adr/0007-save-data-files-by-replacing-them.md) | `storage.py` | `tests/test_storage.py` | Implemented |
| NFR-02 | Role rules are enforced in the core, not only hidden in the interface | `README.md`, "Roles and permissions"; `plan.md`, section 3 | [§5](../02-arc42/05-building-block-view.md), [ADR-0004](../04-adr/0004-rules-and-permissions-in-manager.md) | `manager.py`, `models.py` | `tests/test_manager.py` | Implemented |
| NFR-03 | Passwords are never stored or compared in plain text. Hashes use a random salt and a constant-time comparison | `plan.md`, section 8; `auth.py` | [§8](../02-arc42/08-crosscutting-concepts.md#authentication-and-roles), [ADR-0006](../04-adr/0006-pbkdf2-password-hashing.md) | `auth.py` | `tests/test_auth.py` | Implemented |
| NFR-04 | The app stays open after an error. Expected errors show a message. Unexpected errors go to the error log | `plan.md`, section 9; `gui/widgets.py` | [§8](../02-arc42/08-crosscutting-concepts.md#error-handling) | `gui/widgets.py`, `validators.py` | `tests/test_gui.py` | Implemented |
| NFR-05 | Runs on Python 3.10 or newer and Tk 8.6 or newer, on Windows, macOS and Linux. Text files are UTF-8, so Bangla text survives | `README.md`, "Requirements"; `plan.md`, sections 6 and 8 | [§2](../02-arc42/02-architecture-constraints.md), [§10](../02-arc42/10-quality-requirements.md) | `pyproject.toml`, `requirements.txt`, `storage.py` | None (no automated test) | Unverified |
| NFR-06 | Every input is checked before it is stored: prices, quantities, budgets, dates, thresholds, usernames, product IDs and passwords | `plan.md`, section 9 | [§8](../02-arc42/08-crosscutting-concepts.md#validation), [§10](../02-arc42/10-quality-requirements.md#quality-scenarios) (QS-05) | `validators.py`, `manager.py` | `tests/test_validators.py` | Implemented |
| NFR-07 | The core rules run without a window. The core modules do not import Tkinter, and their tests need no display | `plan.md`, section 6; `README.md`, "Project layout" | [§2](../02-arc42/02-architecture-constraints.md), [§4](../02-arc42/04-solution-strategy.md) | `analytics.py`, `manager.py`, `models.py`, `storage.py`, `validators.py`, `auth.py` | `tests/test_analytics.py`, `tests/test_manager.py` | Implemented |

## Coverage summary

| Measure | Count |
|---------|-------|
| Requirements | 27 (20 FR, 7 NFR) |
| With an automated test | 26 |
| Implemented / Partial / Not implemented / Unverified / Removed | 26 / 0 / 0 / 1 / 0 |

Requirements added by this review: FR-19, FR-20, NFR-06 and NFR-07. No existing ID was changed.

## Gaps

- **No automated test:** NFR-05. It depends on the Python and Tk versions and on the platforms, which
  reading the code cannot check.
- **Test file named, no named test case in the TDD report:** FR-11 (changing one's own password),
  FR-12 (per-product statistics) and NFR-04 (error handling in the interface). The test file name is
  the only evidence.
- **Named test cases cover only part of the requirement:** FR-05 (only the malformed date filter is
  named), FR-08 (only the duplicate product ID case), FR-09 (only the removal with a different
  capitalisation) and FR-10 (only the duplicate username case).
- **Stated but not implemented:** none found among the requirements above.
- **Partial:** none found. The plan's future work (`plan.md`, section 19) is out of scope and is not
  listed.
- **Not checked:** the count of test functions (465) and the counts in the TDD report (444 tests) and in
  the README (465 tests) disagree. See [risk R-10](../02-arc42/11-risks-and-technical-debt.md).
- **Screenshots:** `plan.md`, section 14, lists screenshots. No image files exist in the repository.

**Evidence:** `README.md`, `plan.md`, `manager.py`, `analytics.py`, `storage.py`, `reports.py`, `auth.py`, `validators.py`, `gui/`, `tests/`
