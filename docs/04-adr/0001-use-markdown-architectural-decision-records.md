---
status: accepted
date: 2026-12-05
decision-makers: project maintainers
---

# Use Markdown Architectural Decision Records

## Context and Problem Statement

Architectural decisions in this project were not written down, so the reasons behind the current design are hard to recover. The design choices were spread over `plan.md`, `README.md`, the TDD evidence report and module docstrings. How should decisions be recorded so that they stay next to the code and are easy to review?

## Considered Options

* MADR (Markdown Architectural Decision Records) in `docs/04-adr/`
* Nygard-style ADRs
* A wiki page outside the repository
* No written records

## Decision Outcome

Chosen option: "MADR in `docs/04-adr/`", because it is plain Markdown that lives in the repository, is reviewed with the code it describes, and has a known structure that records the options and the trade-offs, not only the result.

### Consequences

* Good, because every significant decision has a dated, reviewable record.
* Good, because new contributors can read why the design is the way it is.
* Bad, because each significant change needs a short extra document.

### Confirmation

A change to the architecture comes with a new ADR in the same commit (or pull request) as the code change. The [ADR index](README.md) lists every record, and [arc42 section 9](../02-arc42/09-architecture-decisions.md) links each one.

## Pros and Cons of the Options

### Nygard-style ADRs

* Good, because a record is short: context, decision, status and consequences.
* Bad, because it has no standard place for the options that were considered.

### A wiki page outside the repository

* Good, because it is easy to edit in a browser.
* Bad, because it is not in the repository and is not reviewed with the code that changes.

### No written records

* Good, because nothing extra has to be written.
* Bad, because the reasons for the design are lost when the team changes.

## More Information

This record replaces `0001-record-architecture-decisions.md`, the Nygard-format record for the same decision written on 2026-12-05. Converted to MADR on 2026-12-06. Evidence: the commit that first adds the `docs/adr/` folder (`aaaaa2c`, 2026-12-05). MADR: https://adr.github.io/madr/
