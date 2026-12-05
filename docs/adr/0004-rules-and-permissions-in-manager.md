# ADR-0004: Keep rules and permissions in BazarManager

**Date**: 2026-10-30
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-10-30 is the date of the TDD evidence report, which describes the work built on this choice.

## Context
The role rules are set in `plan.md`, section 3. For example, a Member cannot delete a record.
The plan says the manager must enforce these rules, not only the interface
(`plan.md`, section 3). The core modules must be testable without a display (`plan.md`,
section 6, and `README.md`).

## Decision
`BazarManager` in `manager.py` holds the data in memory. It is the only object the GUI calls.
Each permission check raises `PermissionDeniedError` (defined in `validators.py`). The GUI
also hides or disables buttons, but that is only a convenience.

## Alternatives Considered
### Alternative 1: Check roles in each GUI handler
- **Pros**: Less code and no extra layer.
- **Cons**: A call that bypasses the interface breaks the rule. Tests need Tk.
- **Why not**: `plan.md`, section 3, requires the manager to enforce the rules.

### Alternative 2: Separate service and repository layers
- **Pros**: Cleaner separation for a larger app.
- **Cons**: Much more code for a one-week project.
- **Why not**: (inferred) the scale of the project does not justify it.

## Consequences
### Positive
- Permission and rule tests run without a window, for example in `tests/test_manager.py`.
- The GUI stays thin. Its tabs call manager methods and show the results.

### Negative
- `manager.py` is large, about 660 lines. It covers users, products, markets, records,
  baskets, settings and summaries.

### Risks
- Every new rule has to be added to the manager, or the GUI can drift from the rules.
