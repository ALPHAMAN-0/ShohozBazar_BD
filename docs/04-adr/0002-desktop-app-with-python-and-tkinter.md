---
status: accepted
date: 2026-10-30
decision-makers: project maintainers
---

# Build a desktop app with Python and Tkinter

## Context and Problem Statement

The project is a university course group project with a one-week build scope (`plan.md`, section 2). The users are a student mess or a family household that logs prices on one computer (`plan.md`, section 1). The team works on Windows and macOS (`plan.md`, section 6). How should the interface be built so that the app runs on a plain Python install?

## Decision Drivers

* Runs on the team's Windows and macOS machines with no extra install
* Fits a one-week build scope
* The rules can be tested without a window (`plan.md`, section 6)

## Considered Options

* Python 3.10 or newer with the standard Tkinter toolkit, in a desktop window
* Web application (for example Flask or Django)
* Console menu
* Third-party GUI toolkit (for example PyQt or Kivy)

## Decision Outcome

Chosen option: "Python 3.10 or newer with the standard Tkinter toolkit", because Tkinter ships with Python, so the interface needs no extra install (see the comment in `requirements.txt`), and the app starts with `python main.py`. There is no web server and no browser front end.

### Consequences

* Good, because there is one language and one runtime, and no build step.
* Good, because `main.py` prints an install hint and exits with status 1 when Tk is missing.
* Bad, because widget styling is limited. The `clam` theme is used so that row colours also show on Windows (`gui/widgets.py`).
* Bad, because Bangla text depends on the fonts of the operating system. A setting hides the Bangla names (`plan.md`, section 4).

### Confirmation

`requirements.txt` lists NumPy as the only package, `main.py` starts `BazarApp` from `gui/app.py`, and the core modules (`analytics.py`, `manager.py`, `storage.py` and the others) do not import Tkinter.

## Pros and Cons of the Options

### Web application (for example Flask or Django)

* Good, because several devices could use one copy.
* Bad, because it needs a server, a hosting setup and a database.
* Neutral, because the online multi-device version is future work (`plan.md`, sections 2 and 19).

### Console menu

* Good, because it is the simplest option and needs no display.
* Bad, because the plan lists a console menu as future work, and the screens in `plan.md`, section 10, are tabs.

### Third-party GUI toolkit (for example PyQt or Kivy)

* Good, because it has richer widgets.
* Bad, because it is an extra install on each lab computer (inferred).

## More Information

Backfilled on 2026-12-05 from the code and converted to MADR on 2026-12-06. Evidence: `main.py`, `gui/app.py`, `requirements.txt`, `plan.md`. The original reasoning was not recorded; points marked (inferred) are reconstructed. The earliest evidence is the project plan, added on 2026-10-30.

Risk: a computer without Tk cannot start the app until Tk is installed.
