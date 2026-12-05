# 5. Building block view

## Level 1: whole system
```mermaid
flowchart TD
  main["main.py entry point"]
  gui["gui package Tk interface"]
  manager["manager.py BazarManager"]
  analytics["analytics.py rules and NumPy maths"]
  reports["reports.py weekly text report"]
  validators["validators.py checks and exceptions"]
  auth["auth.py password hashing"]
  models["models.py data classes"]
  storage["storage.py file access"]
  config["config.py paths and defaults"]
  files["data folder JSON and CSV files"]
  main -->|"starts"| gui
  gui -->|"calls every action"| manager
  gui -->|"alert levels and charts"| analytics
  gui -->|"saves the report"| reports
  manager -->|"alert level"| analytics
  manager -->|"hash and verify"| auth
  manager -->|"checks input"| validators
  manager -->|"holds objects"| models
  manager -->|"load and save"| storage
  analytics -->|"reads settings"| config
  reports -->|"report folder"| config
  storage -->|"builds objects"| models
  storage -->|"file paths"| config
  storage -->|"reads and writes"| files
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Entry point | Starts the window. Explains a missing Tk and exits with status 1 | `main.py` |
| Interface | Login, the six tabs for an Admin (five for a Member), the File menu, dialogs | `gui/` |
| Manager | Holds all data in memory. Enforces permissions and rules. The only object the interface calls | `manager.py` |
| Analytics | Statistics, the alert rule, cheapest market, basket plan, budget status | `analytics.py` |
| Reports | Builds and saves the weekly text report | `reports.py` |
| Validators | Exception tree (`BazarError` and its children) and input checks | `validators.py` |
| Auth | Salted PBKDF2 password hashing and verification | `auth.py` |
| Models | `Product`, `PerishableProduct`, `PriceRecord`, `User`, `Admin` | `models.py` |
| Storage | Reads and writes the five data files safely. Reports bad rows | `storage.py` |
| Configuration | Paths, units, categories, limits, default products and settings | `config.py` |
| Sample data | Seeded illustrative data for a first run and for demos | `generate_sample_data.py` |
| Checks | Unit tests and a script that drives the window to check the plan | `tests/`, `verify_plan.py` |

## Level 2: interface (`gui/`)
```mermaid
flowchart TD
  app["gui/app.py BazarApp window"]
  login["gui/login_view.py login and first run"]
  dash["gui/dashboard_tab.py Dashboard"]
  logp["gui/log_price_tab.py Log Price"]
  recs["gui/records_tab.py Records and edit dialog"]
  stats["gui/stats_tab.py Statistics and Alerts"]
  basket["gui/basket_tab.py My Basket"]
  admin["gui/admin_tab.py Admin tab"]
  widgets["gui/widgets.py shared table, messages, error log"]
  app --> login
  app --> dash
  app --> logp
  app --> recs
  app --> stats
  app --> basket
  app -->|"Admin only"| admin
  dash --> widgets
  logp --> widgets
  recs --> widgets
  stats --> widgets
  basket --> widgets
  admin --> widgets
```

| Block | Responsibility | Source path |
|-------|----------------|-------------|
| Window | Builds the header and tabs after login. Adds the Admin tab only for an Admin. Handles the File menu | `gui/app.py` |
| Login | Login screen. First-run screen that creates the first Admin | `gui/login_view.py` |
| Dashboard | Totals, cheapest market per product, products not priced today | `gui/dashboard_tab.py` |
| Log Price | Entry form for a price. Shows the alert level after saving | `gui/log_price_tab.py` |
| Records | Search, filters, colour-coded table, edit and delete | `gui/records_tab.py` |
| Statistics and Alerts | Per-product statistics, Spike and Watch list, weekly report preview and save | `gui/stats_tab.py` |
| My Basket | Basket items, budget, best market, split plan | `gui/basket_tab.py` |
| Admin | Sub-tabs for Users, Products, Markets and Settings, with an edit dialog for products | `gui/admin_tab.py` |
| Shared helpers | Table with colours, message boxes, error logging, theme | `gui/widgets.py` |

## Level 2: manager (`manager.py`)
`BazarManager` groups its methods in these areas. Each area is marked by a comment in the file.

| Area | Main methods | Rule enforced |
|------|--------------|---------------|
| Loading and saving | `reload`, `save_all` | Reads all five files. Writes all five files after each change |
| Login and accounts | `create_admin`, `login`, `logout`, `add_member`, `remove_member`, `reset_password`, `change_password` | First Admin only when no users exist. Admin only for member changes |
| Products | `add_product`, `update_product`, `set_reference_price`, `remove_product` | Admin only. No delete while records exist |
| Markets | `add_market`, `remove_market` | Admin only. No removal while records exist |
| Records | `add_record`, `update_record`, `delete_record`, `filter_records` | Members edit own records. Admin deletes. No same-day duplicate per user |
| Baskets and settings | `set_basket_item`, `set_budget`, `update_settings` | Own basket only. Admin changes settings |
| Summaries | `dashboard_summary`, `products_not_priced_today`, `alert_level_for` | Read-only views |

Next: [6. Runtime view](06-runtime-view.md).
