---
status: accepted
date: 2026-10-30
decision-makers: project maintainers
---

# Use NumPy for statistics and basket totals

## Context and Problem Statement

The alert rule needs a mean and a sample standard deviation (`plan.md`, section 5). The basket total is a dot product of quantities and prices (`plan.md`, section 5). The course lists NumPy as a library to use, and asks that the logic stays visible rather than hidden in a library (`plan.md`, sections 11 and 18). Which parts of the arithmetic should use NumPy?

## Decision Drivers

* The course asks for NumPy to be used
* The alert rule and the cheapest-market choice must stay easy to read
* Few dependencies

## Considered Options

* NumPy for the arithmetic only, with the rules in plain Python
* Only the standard library `statistics` module
* NumPy for everything, including the alert rule

## Decision Outcome

Chosen option: "NumPy for the arithmetic only, with the rules in plain Python", because `analytics.py` uses NumPy for the mean, median, minimum, maximum, sample standard deviation (`ddof=1`) and the basket dot product, while the alert rule, the filters, the choice of the cheapest market and the permission checks stay in plain Python. `reports.py` also uses NumPy for an average.

### Consequences

* Good, because the statistics code is short, and the alert rule and the cheapest-market choice are easy to read.
* Bad, because one third-party package must be installed before the app runs.

### Confirmation

`analytics.alert_level` compares plain numbers, and NumPy appears only in the mean, standard deviation, median and dot product calls. `requirements.txt` pins `numpy>=1.24`.

## Pros and Cons of the Options

### Only the standard library `statistics` module

* Good, because there is no third-party install.
* Bad, because the course asks for NumPy to be used (`plan.md`, section 18) (inferred as the reason it was not chosen).

### NumPy for everything, including the alert rule

* Good, because the code is shorter and vectorised.
* Bad, because it hides the rule from the reader. `plan.md`, section 11, keeps the rule in plain Python on purpose.

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `analytics.py`, `reports.py`, `requirements.txt`, `plan.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed. The earliest evidence is the first commit that adds `analytics.py` (`a21e358`, 2026-10-30).

Risk: behaviour can differ between NumPy versions. The code pins only the minimum version, 1.24.
