# Architecture (arc42)

BazarWatch BD is a desktop program written in Python with Tkinter. A household or a student mess
logs the prices it pays for everyday items in Bangladesh. The app labels each price Normal, Watch
or Spike against the item's recent history and an official reference price, finds the cheapest
market for each item, plans each user's weekly basket against a budget, and writes a weekly text
report. All data stays in five plain files. The app makes no network calls.

| § | Section | Summary for this project |
|---|---------|--------------------------|
| 1 | [Introduction and goals](01-introduction-and-goals.md) | What the app does, its key features, four quality goals and the stakeholder roles |
| 2 | [Architecture constraints](02-architecture-constraints.md) | Python 3.10+, Tk 8.6+, NumPy as the only package, five local files, a course project |
| 3 | [Context and scope](03-context-and-scope.md) | Admin and Member use the window; the TCB price list is copied in by hand; no network |
| 4 | [Solution strategy](04-solution-strategy.md) | A Tkinter desktop app, plain files, one manager for the rules, safe saves |
| 5 | [Building block view](05-building-block-view.md) | The modules of the app, the interface tabs and the manager's areas |
| 6 | [Runtime view](06-runtime-view.md) | Start and login, logging a price, planning the basket, saving the report |
| 7 | [Deployment view](07-deployment-view.md) | Run from the project folder on a user's computer; no build or hosting |
| 8 | [Crosscutting concepts](08-crosscutting-concepts.md) | Roles, validation, error handling, logging, persistence, configuration, testing |
| 9 | [Architecture decisions](09-architecture-decisions.md) | The seven ADRs, in one table |
| 10 | [Quality requirements](10-quality-requirements.md) | Quality tree, quality scenarios and the values fixed in code |
| 11 | [Risks and technical debt](11-risks-and-technical-debt.md) | Demo credentials, lost updates, clock dependence, documented counts |
| 12 | [Glossary](12-glossary.md) | Domain terms (alert levels, basket, TCB) and the acronyms used here |

## Quick tour

For a ten-minute overview, read [section 1](01-introduction-and-goals.md), then
[section 3](03-context-and-scope.md), [section 4](04-solution-strategy.md) and
[section 5](05-building-block-view.md). The diagrams are on the [C4 model](../03-c4-model/README.md)
pages. The decisions are in the [ADR index](../04-adr/README.md). The requirements and their trace
to code and tests are in the [RTM](../05-rtm/README.md).

**Evidence:** `README.md`, `main.py`, `manager.py`, `storage.py`, `analytics.py`, `reports.py`
