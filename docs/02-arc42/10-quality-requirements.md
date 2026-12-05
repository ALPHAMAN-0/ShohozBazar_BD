# 10. Quality requirements

This section shows the quality tree, the quality scenarios and the values that the code fixes. The
requirements behind them are in the [RTM](../05-rtm/README.md#non-functional-requirements).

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
  r --> r1["Data safety on save (QS-01)"]
  r --> r2["Recovery from bad files (QS-02)"]
  f --> f1["Alert rules (QS-03)"]
  f --> f2["Cheapest market and basket maths"]
  s --> s1["Role rules in the manager (QS-04)"]
  s --> s2["Hashed passwords"]
  u --> u1["Errors shown and the app stays open (QS-05)"]
  u --> u2["Dropdowns instead of typed names"]
  m --> m1["Core testable without a display"]
  m --> m2["Unit tests and lint rules"]
  p --> p1["Python 3.10 or newer and Tk 8.6 or newer"]
```

## Quality scenarios

| ID | Attribute | Stimulus | Response | Measure or evidence | Related requirement |
|----|-----------|----------|----------|---------------------|---------------------|
| QS-01 | Data safety | The app stops during a save | The last complete file is still in place. No half-written file is left | Test: no `.tmp` file remains after a save (`tests/test_storage.py`; [TDD report](../releases/v1.0/bazarwatch-bd.tdd.md), section 4) | NFR-01 |
| QS-02 | Recovery | A JSON file is corrupt at start-up | The file is renamed to a backup name, the defaults are loaded and a warning is shown | `tests/test_storage.py`, `tests/test_unreadable_files.py` | NFR-01, FR-17 |
| QS-03 | Alert correctness | A Member logs a price above both the z limit and the percent limit | The record is labelled Spike | `tests/test_analytics.py` | FR-04 |
| QS-04 | Role rule | A Member tries to delete a record | `PermissionDeniedError` is raised. The record and the file are unchanged | `tests/test_manager.py` | NFR-02, FR-07 |
| QS-05 | Usability | A user types a price of zero or a future date | A message explains the problem. The app stays open. Nothing is saved | `tests/test_validators.py` | NFR-04, NFR-06 |
| QS-06 | Performance | A few hundred records are loaded and the report is built | Not measured. No timing test exists in the repository | Target not defined | None |

## Values fixed in code

| Item | Value | Source |
|------|-------|--------|
| Default z limit, normal products | 2.0 standard deviations | `config.py` (`DEFAULT_Z_THRESHOLD`) |
| Default percent limit, normal products | 15 | `config.py` (`DEFAULT_PCT_THRESHOLD`) |
| Default z limit, perishable products | 2.5 | `config.py` (`DEFAULT_PERISHABLE_Z_THRESHOLD`) |
| Default percent limit, perishable products | 25 | `config.py` (`DEFAULT_PERISHABLE_PCT_THRESHOLD`) |
| Minimum history for a z-score | 5 prices | `config.py` (`min_history`) |
| Recent window for the cheapest market and the basket | 14 days | `config.py` (`recent_days`) |
| Budget status bands | up to 90 percent is Within budget, up to 100 percent is Close to budget, above that is Over budget | `config.py` (`BUDGET_CLOSE_PERCENT`, `BUDGET_FULL_PERCENT`) |
| Price range | 0.01 to 100,000 | `config.py` (`MIN_PRICE`, `MAX_PRICE`) |
| Password hash | PBKDF2-HMAC-SHA256, 200,000 rounds, 16-byte salt, 32-byte key | `auth.py` |
| Minimum password length | 6 characters | `config.py` (`MIN_PASSWORD_LENGTH`) |
| Perishable products | Onion, potato, green chilli, broiler chicken and pangas fish | `config.py` (`DEFAULT_PRODUCTS`, `perishable`) |

**Evidence:** `config.py`, `auth.py`, `analytics.py`, `storage.py`, `validators.py`, `tests/test_storage.py`, `tests/test_analytics.py`, `tests/test_manager.py`, `tests/test_validators.py`
