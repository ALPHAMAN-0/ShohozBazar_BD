# ADR-0002: Build a desktop app with Python and Tkinter

**Date**: 2026-10-30
**Status**: accepted
**Deciders**: repository maintainers
**Backfilled**: yes, reconstructed from the code on 2026-12-05. The original decision date is unknown; 2026-10-30 is the date of the TDD evidence report, which describes the work built on this choice.

## Context
The project is a university group project with a one-week build scope (`plan.md`, section 2).
The users are a student mess or a family household that logs prices on one computer
(`plan.md`, section 1). The team works on Windows and macOS (`plan.md`, section 6). Tkinter
ships with Python, so the interface needs no extra install (see the comment in
`requirements.txt`). The app runs with `python main.py`.

## Decision
We use Python 3.10 or newer, with the standard Tkinter toolkit, for a desktop window. There is
no web server and no browser front end.

## Alternatives Considered
### Alternative 1: Web application (for example Flask or Django)
- **Pros**: Several devices could use one copy.
- **Cons**: Needs a server and a hosting setup. A database is needed too.
- **Why not**: `plan.md` lists the online multi-device version as future work (sections 2 and 19).

### Alternative 2: Console menu
- **Pros**: Simplest. Needs no display.
- **Cons**: The plan lists a console menu as future work. The screens in `plan.md` section 10
  are tabs.
- **Why not**: (inferred) the course demo needed a graphical interface.

### Alternative 3: Third-party GUI toolkit (for example PyQt or Kivy)
- **Pros**: Richer widgets.
- **Cons**: An extra install on each lab PC.
- **Why not**: (inferred) not stated in the repository. Zero extra install is the likely reason.

## Consequences
### Positive
- One language and one runtime. No build step.
- `main.py` prints an install hint and exits with status 1 when Tk is missing.

### Negative
- Widget styling is limited. The `clam` theme is used so that row colours also show on Windows
  (`gui/widgets.py`).
- Bangla text depends on the fonts of the operating system. A setting hides Bangla names
  (`plan.md`, section 4).

### Risks
- A computer without Tk cannot start the app until Tk is installed.
