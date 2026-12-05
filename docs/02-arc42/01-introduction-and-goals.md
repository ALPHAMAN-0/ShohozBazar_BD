# 1. Introduction and goals

This section says what the system does, which requirements matter most, the quality goals in
priority order, and who uses the system.

## What the system does

BazarWatch BD helps a household or a student mess understand everyday food prices in Bangladesh.
Users log what they paid at the market. The app compares each price with the item's recent history
and with an official reference price, and labels it Normal, Watch or Spike. It shows the cheapest
market for each item over the last 14 days, and it plans each user's weekly basket against a budget
(`README.md`, "What it does").

## Key features

The full list of requirements is in the [RTM](../05-rtm/README.md). The main features are:

- **Log a price.** Pick a product and a market from lists, enter a date and a price, and see the
  alert level at once (FR-03, FR-04).
- **Records.** Search and filter the records. A Member edits their own records, and an Admin edits
  any record and deletes records (FR-05, FR-06, FR-07).
- **Statistics and alerts.** Per-product statistics and a list of the Spike and Watch records
  (FR-04, FR-12).
- **Cheapest market.** The cheapest market for each product over the last 14 days (FR-13).
- **My basket.** One basket and one weekly budget per user, with the best single market, a split
  plan and the saving from the split (FR-14, FR-19).
- **Dashboard.** Headline counts, the cheapest market per product and the products not priced
  today (FR-20).
- **Weekly report.** A plain-text report of the 7 days to a chosen date, saved as a file
  (FR-15).
- **Admin tab.** Users, products, markets, settings and the alert thresholds (FR-08 to FR-11,
  FR-16).

## Roles

There are two roles, Admin and Member. The permission table is in
[section 3](03-context-and-scope.md#permissions).

## Quality goals

| Priority | Quality goal (ISO 25010) | Motivation | Requirement |
|----------|--------------------------|------------|-------------|
| 1 | Reliability | `plan.md`, section 8, sets rules for missing, corrupt and malformed files. A half-written price history would defeat the app | NFR-01 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 2 | Functional correctness | Users act on the Spike and Watch labels, so the alert rules must be right (`README.md`, "How the alerts work") | FR-04 ([RTM](../05-rtm/README.md#functional-requirements)) |
| 3 | Security | The role rules must hold even if the window is bypassed, and a password must not be readable from the data file (`plan.md`, sections 3 and 8) | NFR-02, NFR-03 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 4 | Maintainability | Every team member must be able to explain and modify all the code (`plan.md`, section 16) | NFR-07 ([RTM](../05-rtm/README.md#non-functional-requirements)) |
| 5 | Usability | A mistake shows a message and the app stays open (`plan.md`, section 9) | NFR-04 ([RTM](../05-rtm/README.md#non-functional-requirements)) |

## Stakeholders

| Role | Expectation |
|------|-------------|
| Admin (the mess manager or the household head) | Correct users, products, markets and thresholds |
| Member (a mess member or a family member) | Quick entry of prices, and clear alert labels |
| Course assessor (the course instructor and markers) | Behaviour that matches the project plan, and tests that pass (`plan.md`, sections 16 and 17) |
| Maintainer (the project team) | Clear modules and a documented design |
| Public reader of the repository | Accurate documentation of the code |

**Evidence:** `README.md`, `plan.md` (sections 1, 2, 8, 9, 16), `config.py`, `analytics.py`, `manager.py`
