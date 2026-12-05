# C4 Level 2: Container, BazarWatch BD

This diagram zooms into the system. The app is one desktop process. Its data lives in plain files
in the project's `data/` folder, and the weekly report and the error log are files as well. The
sample data generator is a separate script that the user runs by hand. It is for technical people.

```mermaid
flowchart TB
    admin(["<b>Admin</b><br/>[Person]"])
    member(["<b>Member</b><br/>[Person]"])
    tcb["<b>TCB Price List</b><br/>[External System]<br/>Reference prices, copied by hand"]
    subgraph boundary ["BazarWatch BD [Software System]"]
        app["<b>Desktop App</b><br/>[Container: Python 3.10+ and Tkinter]<br/>Logs prices, labels alerts, finds the cheapest market, plans the basket and saves the report"]
        gen["<b>Sample Data Generator</b><br/>[Container: Python script]<br/>Writes seeded illustrative data for a first run"]
        data[("<b>Data Folder</b><br/>[Container: UTF-8 JSON and CSV files]<br/>Products, price records, users, baskets and settings")]
        reports[("<b>Reports Folder</b><br/>[Container: UTF-8 text files]<br/>Weekly reports named by end date")]
        log[("<b>Error Log</b><br/>[Container: plain text file]<br/>Tracebacks of unexpected errors")]
    end

    admin -->|"Manages the app using<br/>[Tk window]"| app
    member -->|"Logs prices and plans the basket using<br/>[Tk window]"| app
    tcb -.->|"Reference prices typed in by the Admin<br/>(inferred: no network link)"| app
    app -->|"Reads and writes users, products, records, baskets and settings using<br/>[JSON and CSV files]"| data
    app -->|"Writes the weekly report using<br/>[UTF-8 file]"| reports
    app -->|"Writes unexpected errors using<br/>[logging to file]"| log
    gen -->|"Writes illustrative sample data using<br/>[JSON and CSV files]"| data

    classDef c4person fill:#08427b,stroke:#052e56,color:#ffffff
    classDef c4container fill:#438dd5,stroke:#2e6295,color:#ffffff
    classDef c4external fill:#999999,stroke:#6b6b6b,color:#ffffff
    class admin,member c4person
    class app,gen,data,reports,log c4container
    class tcb c4external
    style boundary fill:none,stroke:#444444,stroke-dasharray:5 5
```

## Elements

| Element | Type | Technology | Responsibility |
|---------|------|------------|----------------|
| Admin | Person | Desktop window | Manages users, products, markets, settings and alert thresholds |
| Member | Person | Desktop window | Logs prices, edits own records, plans own basket |
| TCB Price List | External System | Printed or published list | Reference prices. The app does not connect to it |
| Desktop App | Container | Python 3.10+ and Tkinter (NumPy for statistics) | The window, the rules and the file access for one user session |
| Sample Data Generator | Container | Python script, seeded random numbers | Writes the same illustrative data on each run. Refuses to overwrite without `--force` |
| Data Folder | Container | UTF-8 JSON and CSV files in `data/` | Holds the five data files. Read and written only by the Desktop App's Storage component and by the generator |
| Reports Folder | Container | UTF-8 text files in `reports/` | Holds weekly reports. Created on the first save of a report |
| Error Log | Container | Plain text in `data/error.log` | Records unexpected errors with their tracebacks. Not rotated |

## Relationships

| From | To | Description | Protocol / technology |
|------|----|-------------|-----------------------|
| Admin | Desktop App | Manages users, products, markets and settings | Tk window |
| Member | Desktop App | Logs prices, plans the basket, saves the report | Tk window |
| TCB Price List | Desktop App | Reference prices are typed in by the Admin | Manual entry |
| Desktop App | Data Folder | Reads and writes the five data files | JSON and CSV files, UTF-8 |
| Desktop App | Reports Folder | Writes the weekly report | UTF-8 text file |
| Desktop App | Error Log | Writes unexpected errors | Python logging to a file |
| Sample Data Generator | Data Folder | Writes illustrative sample data, only with `--force` when data exists | JSON and CSV files, UTF-8 |

**Evidence:** `main.py`, `config.py` (paths), `storage.py`, `reports.py`, `gui/widgets.py` (`setup_error_log`), `generate_sample_data.py`, `.gitignore`
