# ADR-0001: Record architecture decisions

**Date**: 2026-12-05
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-12-05 is the date of this record.

## Context
The design choices of this project were spread over `plan.md`, `README.md`, the TDD
evidence report and module docstrings. There was no ADR folder. Team members must be able to
explain every module (`plan.md`, section 16), so the reasons behind a choice need a home that
is reviewed together with the code.

## Decision
We record each significant architecture decision as a short Markdown ADR in `docs/adr/`,
in the Nygard format, numbered in order. An accepted ADR is never rewritten. A changed
decision gets a new ADR that supersedes the old one.

## Alternatives Considered
### Alternative 1: Keep decisions only in plan.md and README
- **Pros**: One file already exists. Nothing new to maintain.
- **Cons**: `plan.md` is the course specification. It mixes requirements with choices, and it
  has no status or history for a decision.
- **Why not**: (inferred) a specification does not separate a decision from a requirement.

### Alternative 2: Keep decisions in an external wiki or issue tracker
- **Pros**: Easy to edit in a browser.
- **Cons**: Not in the repository. Not reviewed with the code that changes.
- **Why not**: (inferred) the docs-as-code approach keeps the record next to the code.

## Consequences
### Positive
- Design reasons are visible in review, next to the code that they affect.
- The numbered list shows how the design grew over time.

### Negative
- Each significant change needs one more file to write and review.

### Risks
- ADRs go stale if nobody updates them. The rules in `docs/README.md` ask for a new ADR
  for each new decision.
