# BazarWatch BD: documentation

BazarWatch BD is a desktop app, written in Python with Tkinter and NumPy, for a household or a student
mess in Bangladesh. It logs what they pay for everyday items, labels unusual prices as Normal, Watch or
Spike, finds the cheapest market for each item, and plans each user's weekly basket against a budget.
The repository is named ShohozBazar_BD, and the app calls itself BazarWatch BD.

## The five pillars

| # | Pillar | What it answers | Start here |
|---|--------|-----------------|------------|
| 1 | Docs as Code | How these docs are written, reviewed and kept current | [01-docs-as-code](01-docs-as-code/README.md) |
| 2 | arc42 | The whole architecture, in 12 standard sections | [02-arc42](02-arc42/README.md) |
| 3 | C4 model | Architecture diagrams: context, containers, components, code and deployment | [03-c4-model](03-c4-model/README.md) |
| 4 | ADR (MADR) | Why each significant technical decision was made | [04-adr](04-adr/README.md) |
| 5 | RTM | Requirement, design, code and test, and the gaps | [05-rtm](05-rtm/README.md) |

## Where to start

| You are... | Read |
|------------|------|
| New to the project | [arc42 section 1, introduction](02-arc42/01-introduction-and-goals.md), then [C4 Level 1](03-c4-model/01-system-context.md) and [C4 Level 2](03-c4-model/02-container.md) |
| About to change the code | [Docs as Code guide](01-docs-as-code/README.md) and the [ADR index](04-adr/README.md) |
| Reviewing or testing | [Traceability matrix](05-rtm/README.md) |
| Running the app | [arc42 section 7, deployment view](02-arc42/07-deployment-view.md) |

## Other documentation

The project's own documents are not part of the five pillars. They are kept as they are.

- [Project README](../README.md): the user guide, the quick start, the demo data and the project layout.
- [Project plan](../plan.md): the course specification that the app was built against.
- [TDD evidence report for version 1.0](releases/v1.0/bazarwatch-bd.tdd.md): the tests and the review
  passes recorded for version 1.0 (kept in `releases/`, not maintained by this documentation).

## Status

| Generated | Commit | Scope |
|-----------|--------|-------|
| 2026-12-06 | `aaaaa2c` | Whole repository. Migrated from the earlier layout (arc42 in `architecture/`, ADRs in `adr/`, the matrix in `requirements/`) to the five pillars. Added the C4 model, the ADR 0007 and the requirements FR-19, FR-20, NFR-06 and NFR-07 |
