# 6. Runtime view

This section follows four scenarios that matter most: starting and logging in, a Member logging a
price, planning the basket, and saving the weekly report. The participants use the names of the
[C4 model](../03-c4-model/README.md).

## Scenario 1: start the app and log in

On start, the manager loads all five files. If there are no users, the first-run screen asks for the
first Admin. Otherwise the login screen is shown.

```mermaid
sequenceDiagram
  participant U as Admin or Member
  participant UI as Tk Interface
  participant Mgr as Manager
  participant Sto as Storage
  participant Auth as Auth
  U->>UI: start main.py
  UI->>Mgr: create manager
  Mgr->>Sto: load products, users, baskets, settings and records
  Sto-->>Mgr: data and startup warnings
  UI-->>U: login screen, or first-run screen when no users exist
  U->>UI: username and password
  UI->>Mgr: login
  Mgr->>Auth: verify password
  Auth-->>Mgr: match or no match
  Mgr->>Sto: save all files (stores the last login time)
  Mgr-->>UI: the user
  UI-->>U: tabs for the user's role
```

A wrong username and a wrong password give the same message (`manager.py`, `login`). Warnings from
the load, such as a corrupt file that was set aside, are shown once after the window opens
(`gui/app.py`, `_warn_about_data_problems`).

**Evidence:** `gui/app.py`, `gui/login_view.py`, `manager.py` (`__init__`, `reload`, `login`), `storage.py`

## Scenario 2: a Member logs a price

The member chooses a product, a market, a date and a price. The manager checks the input and refuses
a second price for the same product, market and date from the same user. It then saves the record and
returns the alert level, which the interface shows in colour.

```mermaid
sequenceDiagram
  participant U as Member
  participant UI as Tk Interface
  participant Mgr as Manager
  participant Val as Validators
  participant Sto as Storage
  participant An as Analytics
  U->>UI: product, market, date and price
  UI->>Mgr: add_record
  Mgr->>Val: check the date and the price
  Mgr->>Mgr: refuse a duplicate for this user, product, market and date
  Mgr->>Sto: save all files (.tmp file, then replace)
  UI->>Mgr: alert_level_for the new record
  Mgr->>An: alert_level with the history
  An-->>Mgr: level, z value and percent over reference
  Mgr-->>UI: level, z value and percent
  UI-->>U: Normal, Watch or Spike, in colour
```

If a check fails, the manager raises a `BazarError`. The interface shows the message, the app stays
open and nothing is saved.

**Evidence:** `manager.py` (`add_record`, `alert_level_for`), `validators.py`, `analytics.py` (`alert_level`), `gui/log_price_tab.py`, `storage.py`

## Scenario 3: plan the weekly basket

The basket tab asks the analytics module for a plan. The plan uses the average price of each market
over the recent window (14 days by default). The total for each market is a NumPy dot product of the
quantities and the prices, and only markets that price every item are included. The budget status
compares the split-plan total with the budget.

```mermaid
sequenceDiagram
  participant U as Member
  participant UI as Tk Interface
  participant Mgr as Manager
  participant An as Analytics
  participant NP as NumPy
  U->>UI: open My Basket
  UI->>Mgr: get the basket, the settings and the records
  Mgr-->>UI: items, budget, markets and records
  UI->>An: basket_plan with the items and the recent days
  An->>NP: dot product of quantities and average prices
  NP-->>An: totals per market
  An-->>UI: best market, split plan, saving and unpriced items
  UI->>An: budget_status for the split-plan total
  An-->>UI: Within budget, Close to budget or Over budget
  UI-->>U: plan and budget status
```

**Evidence:** `gui/basket_tab.py` (`budget_status` call), `analytics.py` (`basket_plan`, `budget_status`), `manager.py` (`get_basket`)

## Scenario 4: save the weekly report

The Statistics and Alerts tab asks the report builder to save the report for a chosen date. The builder
compares the 7 days up to that date with the 7 days before, writes a UTF-8 text file named with the
date, and returns its path.

```mermaid
sequenceDiagram
  participant U as Admin or Member
  participant UI as Tk Interface
  participant Rep as Report Builder
  participant FS as Reports Folder
  U->>UI: choose the report date and save
  UI->>Rep: save_weekly_report with records, products, settings and markets
  Rep->>Rep: build the text for the 7 days, against the 7 days before
  Rep->>FS: write weekly_report with the date in the name, UTF-8
  Rep-->>UI: path of the saved file
  UI-->>U: message with the path
```

The reports folder is created when the first report is saved, and it is not in the repository.

**Evidence:** `gui/stats_tab.py`, `reports.py` (`save_weekly_report`, the file name pattern and `mkdir`), `.gitignore`

## Previous and next

Previous: [section 5, building block view](05-building-block-view.md). Next: [section 7, deployment view](07-deployment-view.md).
