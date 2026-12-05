# 10. Quality requirements

## Quality tree
```mermaid
flowchart LR
  q["Quality of BazarWatch BD"]
  q --> r["Reliability"]
  q --> f["Functional correctness"]
  q --> s["Security on one computer"]
  q --> u["Usability"]
  q --> m["Maintainability"]
  q --> p["Portability"]
  r --> r1["Data safety on save"]
  r --> r2["Recovery from bad files"]
  f --> f1["Alert rules"]
  f --> f2["Cheapest market and basket maths"]
  s --> s1["Role rules in the manager"]
  s --> s2["Hashed passwords"]
  u --> u1["Errors shown and app stays open"]
  u --> u2["Dropdowns instead of typed names"]
  m --> m1["Core testable without a display"]
  m --> m2["Lint rules and unit tests"]
  p --> p1["Python 3.10 or newer and Tk 8.6 or newer"]
```

## Quality scenarios
| ID | Attribute | Stimulus | Response | Measure or evidence |
|----|-----------|----------|----------|---------------------|
| QS-01 | Data safety | The app stops during a save | The last complete file is still in place. No half-written file is left | Test: no temporary file remains after a save (`tests/test_storage.py`, TDD section 4, row 14) |
| QS-02 | Recovery | A JSON file is corrupt at start-up | The file is renamed to a backup name, defaults are loaded and a warning is shown | `tests/test_storage.py` (TDD section 4, row 12). `tests/test_unreadable_files.py` |
| QS-03 | Alert correctness | A Member logs a price that is above both the z limit and the percent limit | The record is labelled Spike | `tests/test_analytics.py` (TDD section 4, row 16) |
| QS-04 | Role rule | A Member tries to delete a record | `PermissionDeniedError` is raised. The record and the file are unchanged | `tests/test_manager.py` (TDD section 4, rows 26 and 31) |
| QS-05 | Usability | A user types a price of zero or a future date | A message explains the problem. The app stays open. Nothing is saved | `tests/test_validators.py` (TDD section 4, rows 1 and 2) |
| QS-06 | Performance | A few hundred records are loaded and the report is built | Not measured. No timing test exists in the repository | Not applicable: no performance requirement is written in the repository |

## Values fixed in code
| Item | Value | Source |
|------|-------|--------|
| Default z limit, normal items | 2.0 standard deviations | `config.py` |
| Default percent limit, normal items | 15 | `config.py` |
| Default z limit, perishables | 2.5 | `config.py` |
| Default percent limit, perishables | 25 | `config.py` |
| Minimum history for a z-score | 5 prices | `config.py` (`min_history`) |
| Recent window for cheapest market and basket | 14 days | `config.py` (`recent_days`) |
| Budget status bands | up to 90 percent is within budget, up to 100 percent is close | `config.py` |
| Password hash | PBKDF2-HMAC-SHA256, 200,000 rounds, 16-byte salt | `auth.py` |

Perishable products are onion, potato, chilli, chicken and pangas (`config.py`).

Previous: [9. Architecture decisions](09-architecture-decisions.md). Next:
[11. Risks and technical debt](11-risks-and-technical-debt.md).
