# 1. Introduction and goals

## Purpose
BazarWatch BD helps a household or a student mess understand everyday food prices in
Bangladesh. Users log what they paid at the market. The app compares each price with the
item's recent history and with an official reference price, and labels it Normal, Watch or
Spike. It also shows the cheapest market for each item and plans each user's weekly basket
against a budget (`README.md`, "What it does").

Source: `README.md`, `plan.md` (sections 1 and 2).

## Key features
- Log a price: pick a product, a market and a date, then type the price.
- Records tab: search and filter records. A Member edits their own records. An Admin edits any
  record and deletes records.
- Statistics and alerts: per-product statistics and a list of Spike and Watch records.
- Cheapest market: the average price of each market over the last 14 days by default.
- Basket: one basket and one weekly budget per user, a best single market, a split plan and
  the saving from the split.
- Weekly report: a plain-text report of the 7 days to a chosen date, compared with the 7 days
  before. It is saved to a reports folder.
- Admin tab: users, products, markets and settings, including the alert thresholds.
- Sample data: a seeded generator with illustrative prices (`generate_sample_data.py`).

Two roles exist: Admin and Member. The table of permissions is in [03](03-context-and-scope.md)
and in `plan.md`, section 3.

## Quality goals
| Priority | Goal | Why it matters | Evidence in the repository |
|----------|------|----------------|----------------------------|
| 1 | Data safety | A lost or half-written price history defeats the app | Safe writes in `storage.py`. Corrupt files are set aside, not overwritten. Skipped CSV rows are kept. |
| 2 | Correct alert and price rules | Users act on the Spike and Watch labels | Rules in `analytics.py`, tested in `tests/test_analytics.py` |
| 3 | Role rules enforced in the core | The Admin-only rules must hold even if the interface is bypassed | Checks in `manager.py`, tested in `tests/test_manager.py` |
| 4 | Simple to run and to explain | Team members must explain every module (`plan.md`, section 16) | One runtime dependency (NumPy), plain data files, short setup in `README.md` |

## Stakeholders
| Stakeholder | Role | Main concern |
|-------------|------|--------------|
| Admin (the mess manager or the household head) | Runs the app and manages it | Correct users, products, markets and thresholds |
| Member (a mess member or a family member) | Logs prices and plans the basket | Quick entry and clear alert labels |
| Course instructor and markers | Assess the project | Behaviour that matches `plan.md`, the report outline (`plan.md`, section 17) and the tests |
| Project team | Build, test and explain the code | Clear modules and a documented design |
| Public readers of the repository | Review the code | Accurate docs (inferred) |

Next: [2. Architecture constraints](02-architecture-constraints.md).
