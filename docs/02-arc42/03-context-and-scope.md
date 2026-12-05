# 3. Context and scope

This section shows who uses the app, what each user sends in and gets back, which interfaces exist,
and what is inside and outside the system.

## Business context

| Partner | Input to the system | Output from the system |
|---------|---------------------|------------------------|
| Admin | Users, products, markets, reference prices, alert thresholds and price records | Statistics, alerts, reports and the Admin tab |
| Member | Price records, their own basket and budget, their own password | Their own records, alert levels, basket plan, cheapest markets and reports |
| TCB Price List (the Trading Corporation of Bangladesh publishes it) | Reference prices. The Admin copies them in by hand. No import exists | Nothing. The app does not connect to it |

The config names the TCB list (`config.py`). Automatic import is future work (`plan.md`, section 19).

### Permissions

| Action | Admin | Member |
|--------|-------|--------|
| Log a price | yes | yes |
| Edit a price record | any record | own records only |
| Delete a price record | yes | no |
| Manage users, products and markets | yes | no |
| Change alert thresholds and settings | yes | no |
| View records, statistics, alerts and the cheapest market | yes | yes |
| Own basket and budget | yes | yes |
| Change own password | yes | yes |

Source: `README.md`, "Roles and permissions"; `models.py` (`can_edit`, `can_delete`, `can_manage`).
The [C4 Level 1 diagram](../03-c4-model/01-system-context.md) shows the same actors and the system.

## Technical context

| Interface | Direction | Format | Source path |
|-----------|-----------|--------|-------------|
| Window, keyboard and mouse | in and out | Tk events and widgets | `gui/` |
| Data files | read and write | JSON (`products.json`, `users.json`, `baskets.json`, `settings.json`) and CSV (`price_records.csv`), UTF-8 | `storage.py` |
| Weekly report | write | Plain text, UTF-8, named by the end date | `reports.py` |
| Error log | write | Logging lines with a timestamp and a level | `gui/widgets.py` |
| Sample data command | in | Arguments `--force`, `--end-date` and `--data-dir` | `generate_sample_data.py` |

The app runs on one computer. The [C4 Container diagram](../03-c4-model/02-container.md) shows the
same parts with their technologies.

## Scope

**Inside the system:** the desktop app with its tabs, its rules and its permission checks; the five
data files in the `data/` folder; the weekly report and the error log; the sample data generator.

**Outside the system:**

- The TCB daily price list. The Admin copies its reference prices by hand.
- The online multi-device version, a price-index chart, moving-average trends and a console menu. The
  plan lists them as future work (`plan.md`, section 19).
- Any network service. No module imports a network library.

**Evidence:** `README.md`, `config.py`, `plan.md` (sections 3 and 19), `storage.py`, `reports.py`, `gui/widgets.py`, `generate_sample_data.py`
