# C4 Level 3: Component, Desktop App

This diagram zooms into the Desktop App container. Its parts are plain Python modules. The
interface calls the manager, the analytics and the report builder. The manager calls the
storage. Only the storage reads and writes the data files. This page is for developers.

## Desktop App

```mermaid
flowchart TB
    entry["<b>Entry Point</b><br/>[Component: Python script]<br/>Starts the window, or explains a missing Tk"]
    data[("<b>Data Folder</b><br/>[Container: JSON and CSV files]")]
    reports[("<b>Reports Folder</b><br/>[Container: text files]")]
    log[("<b>Error Log</b><br/>[Container: text file]")]
    subgraph appBoundary ["Desktop App [Container: Python and Tkinter]"]
        ui["<b>Tk Interface</b><br/>[Component: Tkinter, gui/]<br/>Tabs, dialogs and the File menu"]
        mgr["<b>Manager</b><br/>[Component: BazarManager]<br/>Holds the data and enforces permissions and rules"]
        ana["<b>Analytics</b><br/>[Component: Python and NumPy]<br/>Statistics, alert levels, cheapest market, basket plan and budget status"]
        rep["<b>Report Builder</b><br/>[Component: Python]<br/>Builds and saves the weekly text report"]
        val["<b>Validators</b><br/>[Component: Python]<br/>Input checks and the BazarError exception tree"]
        auth["<b>Auth</b><br/>[Component: hashlib and hmac]<br/>Salted PBKDF2 password hashing and checking"]
        mod["<b>Models</b><br/>[Component: Python classes]<br/>Product, PriceRecord, User and Admin"]
        sto["<b>Storage</b><br/>[Component: Python, json and csv]<br/>Reads and writes the five data files safely"]
        cfg["<b>Config</b><br/>[Component: Python constants]<br/>Paths, limits, thresholds and the default catalogue"]
    end

    entry -->|"Starts the window using<br/>[Tkinter]"| ui
    ui -->|"Calls every action using<br/>[Python calls]"| mgr
    ui -->|"Reads alert levels, statistics and cheapest markets from"| ana
    ui -->|"Builds and saves the weekly report with"| rep
    ui -->|"Writes unexpected tracebacks to<br/>[logging]"| log
    mgr -->|"Computes alert levels using"| ana
    mgr -->|"Hashes and checks passwords with"| auth
    mgr -->|"Checks every input with"| val
    mgr -->|"Holds products, records and users as"| mod
    mgr -->|"Loads and saves all five files through"| sto
    ana -->|"Reads the budget bands from"| cfg
    rep -->|"Uses alert levels and cheapest markets from"| ana
    rep -->|"Writes the report to<br/>[UTF-8 file]"| reports
    val -->|"Reads the limits from"| cfg
    mod -->|"Reads the default thresholds from"| cfg
    sto -->|"Builds objects from rows using"| mod
    sto -->|"Reads the file paths from"| cfg
    sto -->|"Reads and writes<br/>[JSON and CSV, UTF-8]"| data

    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4component fill:#85bbf0,stroke:#5d82a8,color:#000000
    class data,reports,log c4container
    class entry,ui,mgr,ana,rep,val,auth,mod,sto,cfg c4component
    style appBoundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Entry Point | Component | `main.py` | Starts the window. Prints an install hint and exits with status 1 when Tk is missing |
| Tk Interface | Component | `gui/` (tabs in separate modules) | Login, the tabs, dialogs and the File menu. Shows the manager's results |
| Manager | Component | `manager.py` (`BazarManager`) | Holds all data in memory. Checks the role before each change. The only object the interface calls for actions |
| Analytics | Component | `analytics.py` | Statistics, the alert rule, the cheapest market, the basket plan and the budget status |
| Report Builder | Component | `reports.py` | Builds the weekly text report and saves it to the reports folder |
| Validators | Component | `validators.py` | Checks each input and defines the exception tree (`BazarError` and its children) |
| Auth | Component | `auth.py` | Salted PBKDF2-HMAC-SHA256 hashing, and a constant-time comparison |
| Models | Component | `models.py` | Product, PerishableProduct, PriceRecord, User and Admin, with their rules |
| Storage | Component | `storage.py` | Reads the five data files, reports bad rows and writes the files safely |
| Config | Component | `config.py` | Paths, units, categories, limits, default products and default settings |
| Data Folder | Container | `data/` | The five data files (see [C4 Level 2](02-container.md)) |
| Reports Folder | Container | `reports/` | Weekly report files |
| Error Log | Container | `data/error.log` | Tracebacks of unexpected errors |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Entry Point | Tk Interface | Starts the window | Tkinter |
| Tk Interface | Manager | Calls every action (add, edit, delete, login, save settings) | Python calls |
| Tk Interface | Analytics | Reads alert levels, statistics and cheapest markets for the tabs | Python calls |
| Tk Interface | Report Builder | Builds and saves the weekly report | Python calls |
| Tk Interface | Error Log | Writes unexpected tracebacks | Python logging |
| Manager | Analytics | Computes the alert level of a record | Python calls |
| Manager | Auth | Hashes and checks passwords | Python calls |
| Manager | Validators | Checks every input before it is stored | Python calls |
| Manager | Models | Holds the objects | Python objects |
| Manager | Storage | Loads at start-up and saves all five files after each change | Python calls |
| Analytics | Config | Reads the budget bands | Python import |
| Report Builder | Analytics | Uses the alert levels and the cheapest markets | Python calls |
| Report Builder | Reports Folder | Writes the report file | UTF-8 text |
| Validators | Config | Reads the limits | Python import |
| Models | Config | Reads the default thresholds | Python import |
| Storage | Models | Builds objects from the file rows | Python objects |
| Storage | Config | Reads the file paths | Python import |
| Storage | Data Folder | Reads and writes the JSON and CSV files | UTF-8 files |

**Evidence:** `main.py`, `gui/app.py`, `gui/widgets.py`, `manager.py`, `analytics.py`, `reports.py`, `validators.py`, `auth.py`, `models.py`, `storage.py`, `config.py`

## Data Folder, Reports Folder and Error Log

Not applicable: these are data stores, not components. Their formats are described in [C4 Level 2](02-container.md) and in [arc42 section 8](../02-arc42/08-crosscutting-concepts.md).
