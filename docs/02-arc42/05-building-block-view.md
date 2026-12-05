# 5. Building block view

This section shows the modules of the app and what each one is responsible for. It starts from the
whole system and zooms into the interface and the manager.

## Level 1: whole system

The app is one desktop process. The entry point starts the Tk interface. The interface calls the
manager for every action, and the analytics and report functions for views. The manager holds the
data in memory, checks the role and the rules, and loads and saves the data through the storage.
The detailed diagram is the [C4 Level 2 container diagram](../03-c4-model/02-container.md), and the
module diagram is the [C4 Level 3 component diagram](../03-c4-model/03-component.md#desktop-app).

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Entry point | Starts the window. Explains a missing Tk and exits with status 1 | `main.py` |
| Interface | Login, the tabs (six for an Admin, five for a Member), the File menu and dialogs | `gui/` |
| Manager | Holds the data in memory. Enforces permissions and rules. The only object the interface calls for actions | `manager.py` |
| Analytics | Statistics, the alert rule, the cheapest market, the basket plan and the budget status | `analytics.py` |
| Report builder | Builds and saves the weekly text report | `reports.py` |
| Validators | The exception tree (`BazarError` and its children) and the input checks | `validators.py` |
| Auth | Salted PBKDF2 password hashing and verification | `auth.py` |
| Models | `Product`, `PerishableProduct`, `PriceRecord`, `User` and `Admin` | `models.py` |
| Storage | Reads and writes the five data files safely. Reports bad rows | `storage.py` |
| Configuration | Paths, units, categories, limits, default products and default settings | `config.py` |
| Sample data | Seeded illustrative data for a first run and for demos | `generate_sample_data.py` |
| Checks (development only) | Unit tests, and a script that drives the window to check the plan | `tests/`, `verify_plan.py` |

## Level 2: interface (`gui/`)

The window is built from one module per tab. Each tab calls the manager for actions and reads
analytics for alert levels. The shared helpers in `gui/widgets.py` give every tab the same table,
message boxes and error handling. The [C4 Level 3 page](../03-c4-model/03-component.md#desktop-app)
shows the same parts as components.

| Building block | Responsibility | Source path |
|----------------|----------------|-------------|
| Window | Builds the header and the tabs after login. Adds the Admin tab only for an Admin. Handles the File menu and the change of password | `gui/app.py` |
| Login | Login screen, and the first-run screen that creates the first Admin | `gui/login_view.py` |
| Dashboard | Headline counts, the cheapest market per product, and the products not priced today | `gui/dashboard_tab.py` |
| Log Price | Entry form for a price. Shows the alert level after saving | `gui/log_price_tab.py` |
| Records | Search, filters, a colour-coded table, edit and delete | `gui/records_tab.py` |
| Statistics and Alerts | Per-product statistics, the Spike and Watch list, the weekly report preview and save | `gui/stats_tab.py` |
| My Basket | Basket items, budget, best market and split plan | `gui/basket_tab.py` |
| Admin | Sub-tabs for Users, Products, Markets and Settings, with an edit dialog for products | `gui/admin_tab.py` |
| Shared helpers | The alert table, message boxes, `handle_error`, the error log set-up and the theme | `gui/widgets.py` |

## Level 2: manager (`manager.py`)

`BazarManager` groups its methods in the areas below. Each area is marked by a comment in the file.

| Area | Main methods | Rule enforced |
|------|--------------|---------------|
| Loading and saving | `reload`, `save_all` | Reads all five files. Writes all five files after each change |
| Login and accounts | `create_admin`, `login`, `logout`, `add_member`, `remove_member`, `reset_password`, `change_password` | The first Admin only when no users exist. Only an Admin changes members |
| Products | `add_product`, `update_product`, `set_reference_price`, `remove_product` | Admin only. No delete while records exist |
| Markets | `add_market`, `remove_market` | Admin only. No removal while records exist |
| Records | `add_record`, `update_record`, `delete_record`, `filter_records` | A Member edits own records. An Admin deletes. No same-day duplicate per user, product and market |
| Baskets and settings | `set_basket_item`, `set_budget`, `clear_basket`, `update_settings` | Own basket only, though an Admin can change any basket. An Admin changes settings |
| Summaries | `dashboard_summary`, `products_not_priced_today`, `alert_level_for` | Read-only views |

## Important interfaces between blocks

- The interface calls `BazarManager` methods for every action. Each one checks the role first.
- The interface and the report builder call the analytics functions directly for alert levels,
  statistics and the cheapest market.
- The manager calls `Storage.save_*` through `save_all`, so every change writes all five files.

## Development-time parts

`generate_sample_data.py` runs by hand. `tests/` and `verify_plan.py` run by hand during development.
None of them is needed to run the app.

**Evidence:** `main.py`, `gui/app.py`, `gui/widgets.py`, `manager.py`, `analytics.py`, `reports.py`, `validators.py`, `auth.py`, `models.py`, `storage.py`, `config.py`, `generate_sample_data.py`, `verify_plan.py`
