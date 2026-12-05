# Architecture (arc42)

This folder describes BazarWatch BD with the arc42 template (https://arc42.org), one file per
section. The repository is named ShohozBazar_BD. The app calls itself BazarWatch BD in its
window title, its README and `pyproject.toml`.

BazarWatch BD is a desktop program written in Python with Tkinter. A household or student mess
logs the prices it pays for everyday items in Bangladesh. The app flags unusual prices as
Normal, Watch or Spike, finds the cheapest market for each item, plans a weekly basket against
a budget, and writes a weekly text report. All data stays in local files. The app makes no
network calls in the files reviewed.

## Sections

1. [Introduction and goals](01-introduction-and-goals.md)
2. [Architecture constraints](02-architecture-constraints.md)
3. [Context and scope](03-context-and-scope.md)
4. [Solution strategy](04-solution-strategy.md)
5. [Building block view](05-building-block-view.md)
6. [Runtime view](06-runtime-view.md)
7. [Deployment view](07-deployment-view.md)
8. [Crosscutting concepts](08-crosscutting-concepts.md)
9. [Architecture decisions](09-architecture-decisions.md)
10. [Quality requirements](10-quality-requirements.md)
11. [Risks and technical debt](11-risks-and-technical-debt.md)
12. [Glossary](12-glossary.md)

Requirements and their trace to design, code and tests are in
[../requirements/traceability-matrix.md](../requirements/traceability-matrix.md).
