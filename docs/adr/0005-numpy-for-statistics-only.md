# ADR-0005: Use NumPy for statistics and basket totals

**Date**: 2026-10-30
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-10-30 is the date of the TDD evidence report, which describes the work built on this choice.

## Context
The alert rule needs a mean and a sample standard deviation (`plan.md`, section 5). The basket
total is a dot product of quantities and prices (`plan.md`, section 5). The course lists NumPy
as a library to use, and asks that the logic stay visible rather than hidden in a library
(`plan.md`, sections 11 and 18). `requirements.txt` asks for `numpy>=1.24`.

## Decision
`analytics.py` uses NumPy for the mean, median, minimum, maximum, sample standard deviation
(`ddof=1`) and the basket dot product. The alert rule, the filters, the choice of the cheapest
market and the permission checks stay in plain Python.

## Alternatives Considered
### Alternative 1: Only the standard library statistics module
- **Pros**: No third-party install.
- **Cons**: No vector dot product for basket totals. The course asks for NumPy.
- **Why not**: (inferred) the course requirement for library use (`plan.md`, section 18).

### Alternative 2: NumPy for everything, including the alert rule
- **Pros**: Shorter, vectorised code.
- **Cons**: Hides the rule from the reader.
- **Why not**: `plan.md`, section 11, keeps the rule in plain Python on purpose.

## Consequences
### Positive
- Short statistics code. The alert rule and the cheapest-market choice stay easy to read.

### Negative
- One third-party package must be installed before the app runs.

### Risks
- Behaviour can differ between NumPy versions. The code pins only a minimum version (1.24).
