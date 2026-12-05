# 8. Crosscutting concepts

## Authentication and roles
- Accounts are stored in `data/users.json`: username, role, salt, password hash, created time and
  last login time.
- Two roles exist: `admin` and `member`. `models.py` gives each role its own class. `Admin`
  overrides `can_edit`, `can_delete` and `can_manage`.
- `BazarManager.login` gives the same message for an unknown username and a wrong password, so
  the screen does not reveal which usernames exist.
- Each action checks the role in the manager: `_require_login`, `_require_admin` and
  `_require_owner` (`manager.py`).
- Passwords: PBKDF2-HMAC-SHA256, see [ADR-0006](../adr/0006-pbkdf2-password-hashing.md).
- Minimum password length is 6 characters (`config.py`, `MIN_PASSWORD_LENGTH`).
- No session timeout and no login attempt limit exist. The app is for one computer.

## Validation
- Every input passes through a check in `validators.py` before it is stored.
- Price: a number from 0.01 to 100,000. Quantity: above 0 and up to 100,000. Budget: up to
  10,000,000. Limits are in `config.py`.
- Date: `YYYY-MM-DD`, not in the future. Date filters are checked the same way.
- Thresholds: z 0.5 to 5.0, percent 1 to 200, minimum history 2 to 50 (whole number), recent days
  1 to 90 (whole number).
- Usernames and product IDs are limited in length. Market names are unique ignoring case.
- Duplicate checks: product ID, username (ignoring case), market name (ignoring case), and the same
  product, market, date and user for a price record.

## Error handling
- Expected mistakes raise a subclass of `BazarError`: `ValidationError`, `DuplicateIDError`,
  `RecordNotFoundError`, `AuthError` or `PermissionDeniedError`. The message is shown to the user.
- Every button handler in `gui/` catches `BazarError` and shows its message.
- Any other error shows a friendly message. The traceback goes to the error log. The app keeps
  running (`gui/widgets.py`, `handle_error`).
- A corrupt data file is renamed, not deleted, and the defaults are loaded. A warning is shown
  once at start-up (`storage.py`).
- A malformed CSV row is skipped and reported with its line number. A row that names an unknown
  product is kept in the file, so it is not lost on the next save.

## Logging
- The logger is named `bazarwatch`. It records only errors (level ERROR and above) and writes them
  to the error log file in `data/`. If that file cannot be opened, it writes to standard error
  (`gui/widgets.py`, `setup_error_log`).
- The error log is not rotated. It grows with each unexpected error.

## Persistence
- Five files, see [ADR-0003](../adr/0003-json-and-csv-files-for-data.md).
- Each save writes a temporary file (its name ends in tmp) in UTF-8, then calls `os.replace`. A crash mid-save leaves the old
  file in place.
- Every change calls `save_all`, which writes all five files (`manager.py`).
- The records file header is `record_id, product_id, market, date, price, added_by`. Record IDs run
  from `R00001`.
- Storage keeps unknown-product rows and writes them back on save.

## Internationalisation and text
- The screens are in English. Product names also show their Bangla names, for example
  "Onion (দেশি পেঁয়াজ)". A setting, `show_bangla_names`, hides them.
- Money is in taka (Tk). Budget messages show two decimals (`analytics.py`, `budget_status`).
- The product dropdown adds the product ID in square brackets after the name. The README gives a
  Rice example with an ID in brackets. The label is built by `product_label` in `manager.py`.

## Configuration
- Fixed values live in `config.py`: paths, units, categories, alert levels, roles, limits and the
  default catalogue.
- Changeable values live in `data/settings.json`. Missing or unusable values fall back to the
  default, and a warning is shown (`storage.py`, `_fix_bad_numbers`).

## Alert rule
- Defined in `analytics.py` (`alert_level`). The thresholds come from the product type. Perishable
  products use looser limits, through the method `spike_thresholds` in `models.py`. See
  [08 quality](10-quality-requirements.md) for the values.

## Testing
- `unittest` with temporary folders. The interface tests need a display.
- `verify_plan.py` drives the window and checks the plan section by section. It is run by hand, not
  by the unit test run.
- Lint rules: `pyproject.toml`.

## Sample data
- `generate_sample_data.py` uses a fixed seed, so the output is the same on each run. It refuses to
  overwrite existing data unless `--force` is given. It plants one onion spike on the last day.

## Numbers
- NumPy is used for statistics and the basket dot product, see
  [ADR-0005](../adr/0005-numpy-for-statistics-only.md).

Previous: [7. Deployment view](07-deployment-view.md). Next:
[9. Architecture decisions](09-architecture-decisions.md).
