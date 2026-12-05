# Documentation index

This folder holds the design documentation of BazarWatch BD. The repository is named
ShohozBazar_BD. The app's user guide is in the project [README](../README.md), and the course
plan is in [plan.md](../plan.md).

## What is in each folder

| Folder or file | What it holds |
|----------------|---------------|
| [architecture/](architecture/README.md) | The architecture in arc42 form, in 12 sections with a short index |
| [adr/](adr/README.md) | Architecture Decision Records. Each one records a decision, its context and its consequences |
| [requirements/traceability-matrix.md](requirements/traceability-matrix.md) | Each requirement, linked to its design, its code and its tests |
| [releases/v1.0/bazarwatch-bd.tdd.md](releases/v1.0/bazarwatch-bd.tdd.md) | The TDD evidence report for version 1.0. It records the tests and the review passes |

## Docs as code

These rules apply to every change in this folder:

- Docs live in the repository, next to the code they describe. They are Markdown files, and
  diagrams are Mermaid, which renders on GitHub.
- A change to the code that changes its design is made in the same pull request as the matching
  docs update.
- A new architectural decision gets a new ADR with the next number. An accepted ADR is never
  rewritten. To change a decision, write a new ADR and mark the old one as superseded.
- Each new requirement gets a row in the traceability matrix, with its design, code and test links.
- Dates in the docs are real dates from a file in the repository. Use `unknown` when no date exists.
- Docs are reviewed in the same way as code.
