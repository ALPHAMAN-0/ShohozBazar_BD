---
status: accepted
date: 2026-10-30
decision-makers: project maintainers
---

# Keep rules and permissions in BazarManager

## Context and Problem Statement

The role rules are set in `plan.md`, section 3. For example, a Member cannot delete a record. The plan says the manager must enforce these rules, not only the interface. The core modules must also be testable without a display (`plan.md`, section 6). Where should the rules and the permission checks live?

## Decision Drivers

* A call that bypasses the window must not break a role rule
* Rules can be tested without Tk
* The interface stays thin

## Considered Options

* `BazarManager` in `manager.py` holds the data and the rules, and is the only object the interface calls
* Check the roles in each interface handler
* Separate service and repository layers

## Decision Outcome

Chosen option: "`BazarManager` in `manager.py`", because the plan requires the manager to enforce the rules, and the permission and rule tests then run without a window. Each permission check raises `PermissionDeniedError` (defined in `validators.py`). The interface also hides or disables buttons, but that is only a convenience.

### Consequences

* Good, because permission and rule tests run without a window, for example in `tests/test_manager.py`.
* Good, because the interface stays thin: its tabs call manager methods and show the results.
* Bad, because `manager.py` is large (663 lines). It covers users, products, markets, records, baskets, settings and summaries.

### Confirmation

`manager.py` checks the role in `_require_login`, `_require_admin` and `_require_owner` before every change, and `tests/test_manager.py` exercises these checks without a display.

## Pros and Cons of the Options

### Check the roles in each interface handler

* Good, because there is less code and no extra layer.
* Bad, because a call that bypasses the interface breaks the rule, and the tests need Tk.
* Bad, because the plan requires the manager to enforce the rules (`plan.md`, section 3).

### Separate service and repository layers

* Good, because it separates the layers more cleanly in a larger app.
* Bad, because it is much more code for a one-week project (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `manager.py`, `validators.py`, `models.py`, `tests/test_manager.py`, `plan.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed. The earliest evidence is the first commit that adds `manager.py` (`ecadbe4`, 2026-10-30).

Risk: every new rule has to be added to the manager, or the interface can drift from the rules.
