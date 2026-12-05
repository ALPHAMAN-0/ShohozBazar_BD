# 8. Crosscutting concepts

This section describes the ideas that apply across the modules: roles, validation, errors, logging,
persistence, configuration, text, testing and sample data.

## Authentication and roles

- Accounts are stored in `data/users.json`: username, role, salt, password hash, created time and
  last login time.
- Two roles exist: `admin` and `member`. `models.py` gives each role its own class. `Admin` overrides
  `can_edit`, `can_delete` and `can_manage`.
- Each action checks the role in the manager, with `_require_login`, `_require_admin` and
  `_require_owner` (`manager.py`). The window hides the buttons, but that is only a convenience.
- `BazarManager.login` gives the same message for an unknown username and a wrong password, so the
  screen does not reveal which usernames exist.
- Passwords are hashed with PBKDF2-HMAC-SHA256. See [ADR-0006](../04-adr/0006-pbkdf2-password-hashing.md).
- The minimum password length is 6 characters (`config.py`, `MIN_PASSWORD_LENGTH`).
- There is no session timeout and no limit on login attempts. The app is for one computer.

## Validation

- Every input passes a check in `validators.py` before it is stored.
- Price: a number from 0.01 to 100,000. Quantity: above 0 and up to 100,000. Budget: 0 up to
  10,000,000. The limits are in `config.py`.
- Date: `YYYY-MM-DD`, not in the future. Date filters are checked the same way.
- Thresholds: z from 0.5 to 5.0, percent from 1 to 200, minimum history from 2 to 50 (whole number),
  recent days from 1 to 90 (whole number).
- Usernames are at most 32 characters and product IDs at most 16. Market names are unique, ignoring
  case. Usernames and product IDs are unique, ignoring case.
- A price record is unique for its product, market, date and user.

## Error handling

- Expected mistakes raise a subclass of `BazarError`: `ValidationError`, `DuplicateIDError`,
  `RecordNotFoundError`, `AuthError` or `PermissionDeniedError`. The message is shown to the user.
- Every action in `gui/` catches exceptions and passes them to `handle_error` (`gui/widgets.py`). A
  `BazarError` shows its message. Any other error shows a friendly message, writes the traceback to the
  error log, and the app keeps running.
- A corrupt data file is renamed, not deleted, and the defaults are loaded. A warning is shown once at
  start-up (`storage.py`).
- A malformed CSV row is skipped and reported with its line number. A row that names an unknown product
  is kept in the file, so it is not lost on the next save.

## Logging

- The logger is named `bazarwatch`. It records only errors (level ERROR and above), and writes them to
  the error log in `data/`. If that file cannot be opened, it writes to standard error
  (`gui/widgets.py`, `setup_error_log`).
- The error log is not rotated. It grows with each unexpected error.

## Persistence

- Five files, one per kind of data. See [ADR-0003](../04-adr/0003-json-and-csv-files-for-data.md).
- Each save writes a `.tmp` file in UTF-8, then replaces the old file with `os.replace`. A crash in
  the middle of a save leaves the old file in place. See
  [ADR-0007](../04-adr/0007-save-data-files-by-replacing-them.md).
- Every change calls `save_all`, which writes all five files (`manager.py`).
- The records file header is `record_id, product_id, market, date, price, added_by`. Record IDs run from
  `R00001`.
- A row that names an unknown product is kept and written back on save.

## Internationalisation and text

- The screens are in English. Product names also show their Bangla names, for example the Bangla name
  of Onion (local). The setting `show_bangla_names` hides them.
- Money is in taka (Tk). Budget messages show two decimals (`analytics.py`, `budget_status`).
- The product dropdown adds the product ID in square brackets after the name, so two products with the
  same name can be told apart (`manager.py`, `product_label`).

## Configuration

- Fixed values live in `config.py`: paths, units, categories, alert levels, roles, limits and the
  default catalogue.
- Changeable values live in `data/settings.json`. Missing or unusable numbers fall back to the default,
  and a warning is shown (`storage.py`, `_fix_bad_numbers`).

## Alert rule

- The rule is in `analytics.py` (`alert_level`). It fires the z-score rule when a price is at least the
  z limit above the mean of its history, and the percent rule when it is at least the percent limit above
  the reference price. Both fire: Spike. One fires: Watch. Neither: Normal.
- The limits come from the product: a perishable product uses looser limits, through
  `PerishableProduct.spike_thresholds` in `models.py`. The values are in
  [section 10](10-quality-requirements.md#values-fixed-in-code).

## Testing

- The tests use `unittest` with temporary folders, so real data is never touched. The interface tests
  need a display.
- `verify_plan.py` drives the window and checks the plan section by section. It is run by hand, not by
  the unit test run.
- Lint rules are in `pyproject.toml`. No workflow in the repository runs them.

## Sample data

- `generate_sample_data.py` uses a fixed seed, so the output is the same on each run. It refuses to
  overwrite existing data unless `--force` is given. It plants one onion spike on the last day, so the
  Watch and Spike labels can be seen in the demo.

## Numbers

- NumPy is used for the statistics and the basket dot product in `analytics.py`, and for an average in
  `reports.py`. See [ADR-0005](../04-adr/0005-numpy-for-statistics-only.md).

**Evidence:** `manager.py`, `models.py`, `auth.py`, `config.py`, `validators.py`, `storage.py`, `analytics.py`, `reports.py`, `gui/widgets.py`, `generate_sample_data.py`, `pyproject.toml`
