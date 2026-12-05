# 6. Runtime view

Four important scenarios. Each diagram follows the code path described in
[05](05-building-block-view.md).

## Scenario 1: start the app and log in
On start, the manager loads all five files. If there are no users, the first-run screen asks for
the first Admin. Otherwise the login screen is shown.

```mermaid
sequenceDiagram
  participant U as User
  participant App as BazarApp
  participant Mgr as BazarManager
  participant Sto as Storage
  participant Auth as auth
  U->>App: start main.py
  App->>Mgr: create manager
  Mgr->>Sto: load products, users, baskets, settings, records
  Sto-->>Mgr: data and startup warnings
  App-->>U: login screen or first-run screen
  U->>App: username and password
  App->>Mgr: login
  Mgr->>Auth: verify password
  Auth-->>Mgr: match or no match
  Mgr->>Sto: save all files (stores last login time)
  Mgr-->>App: the user
  App-->>U: tabs for the user role
```

Warnings from the load, such as a corrupt file that was set aside, are shown once after the window
opens (`gui/app.py`, `_warn_about_data_problems`).

## Scenario 2: a Member logs a price
```mermaid
sequenceDiagram
  participant U as Member
  participant Tab as LogPriceTab
  participant Mgr as BazarManager
  participant Val as validators
  participant Sto as Storage
  participant An as analytics
  U->>Tab: product, market, date, price
  Tab->>Mgr: add_record
  Mgr->>Val: check date and price
  Mgr->>Mgr: refuse a same-day duplicate for this user
  Mgr->>Sto: save records (.tmp file, then replace)
  Tab->>Mgr: alert_level_for the new record
  Mgr->>An: alert_level with history
  An-->>Mgr: level, z value, percent over reference
  Mgr-->>Tab: level, z value, percent
  Tab-->>U: colour-coded Normal, Watch or Spike
```

If a check fails, the manager raises a `BazarError`. The tab shows the message and the app stays
open. Nothing is saved.

## Scenario 3: plan the weekly basket
The basket tab asks the analytics module for a plan. The plan uses the average price of each
market over the recent window (14 days by default). The total for each market is a NumPy dot
product of the quantities and prices, and only markets that price every item are included.

```mermaid
sequenceDiagram
  participant U as Member
  participant Tab as BasketTab
  participant Mgr as BazarManager
  participant An as analytics
  participant NP as NumPy
  U->>Tab: open My Basket
  Tab->>Mgr: get basket and settings
  Mgr-->>Tab: items, budget, markets, records
  Tab->>An: basket_plan with items and recent days
  An->>NP: dot product of quantities and averages
  NP-->>An: totals per market
  An-->>Tab: best market, split plan, saving, unpriced items
  Tab->>An: budget_status for the best total
  An-->>Tab: Within budget, Close to budget or Over budget
  Tab-->>U: plan and budget status
```

The call to `budget_status` is (inferred) from `plan.md`, section 5, and `analytics.py`. The
basket tab code was read only in part.

## Scenario 4: save the weekly report
```mermaid
sequenceDiagram
  participant U as Admin or Member
  participant Tab as StatsTab
  participant Rep as reports
  participant FS as Reports folder
  U->>Tab: choose the report date and save
  Tab->>Rep: save_weekly_report with records, products, settings and markets
  Rep->>Rep: build text for the 7 days to the date, against the 7 days before
  Rep->>FS: write weekly_report with the date in the name, UTF-8
  Rep-->>Tab: path of the saved file
  Tab-->>U: message with the path
```

The reports folder is created when the first report is saved. It is not in the repository.

Previous: [5. Building block view](05-building-block-view.md). Next:
[7. Deployment view](07-deployment-view.md).
