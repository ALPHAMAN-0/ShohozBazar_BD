# 3. Context and scope

## Business context
| Partner | Input to the system | Output from the system |
|---------|--------------------|------------------------|
| Admin | Users, products, markets, reference prices, alert thresholds, price records | Statistics, alerts, reports, the Admin tab |
| Member | Price records, own basket and budget, own password | Own records, alert levels, basket plan, cheapest markets, reports |
| TCB daily market price list | Reference prices. The Admin copies them by hand. No import exists | None |

The Trading Corporation of Bangladesh (TCB) publishes the reference price list. The code
names it in `config.py`. The app does not connect to TCB. Automatic import is future work
(`plan.md`, section 19).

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

Source: `plan.md`, section 3, and `README.md`, "Roles and permissions".

## Technical context
```mermaid
flowchart LR
  admin["Admin user"]
  member["Member user"]
  app["BazarWatch BD desktop app"]
  data["Data folder with JSON and CSV files"]
  reports["Reports folder with weekly text files"]
  logfile["Error log file"]
  tcb["TCB daily price list read by hand"]
  admin -->|"uses the tabs"| app
  member -->|"uses the tabs"| app
  app -->|"reads and writes"| data
  app -->|"writes"| reports
  app -->|"writes unexpected errors"| logfile
  tcb -.->|"typed in by the Admin"| app
```

The app runs on one computer. No network connection is made by the modules reviewed.

## Interfaces
| Interface | Direction | Format | Code |
|-----------|-----------|--------|------|
| Window, keyboard and mouse | in and out | Tk events and widgets | `gui/` |
| Data files | read and write | JSON (`products.json`, `users.json`, `baskets.json`, `settings.json`) and CSV (`price_records.csv`), UTF-8 | `storage.py` |
| Weekly report | write | Plain text, UTF-8, named by the end date | `reports.py` |
| Error log | write | Logging lines with timestamp and level | `gui/widgets.py` (`setup_error_log`) |
| Sample data command | in | Arguments `--force`, `--end-date` and `--data-dir` | `generate_sample_data.py` |

Previous: [2. Architecture constraints](02-architecture-constraints.md). Next:
[4. Solution strategy](04-solution-strategy.md).
