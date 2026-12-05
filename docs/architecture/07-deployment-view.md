# 7. Deployment view

## How it is built
There is no build step. The code is Python source. No Dockerfile, CI workflow, hosting file or
deployment script was found in the repository.

Not applicable: no build pipeline or container image exists in the repository.

## How it is run
Steps from `README.md`:

1. Install Python 3.10 or newer, with Tk 8.6 or newer. On Debian or Ubuntu, install Tk with
   `sudo apt install python3-tk`.
2. Install the NumPy dependency: `pip install -r requirements.txt`.
3. Start the app from the project folder: `python main.py`. The app finds its `data/` folder
   relative to `main.py`, so it also runs from any other working folder.
4. Optional: refresh the illustrative sample data with `python generate_sample_data.py --force`.
   This replaces everything in `data/`.
5. Optional: run the tests with `python -m unittest discover -s tests -v`. The interface tests
   need a display and are skipped without one.

## Deployment diagram
```mermaid
flowchart TD
  pc["User computer Windows, macOS or Linux"]
  py["Python 3.10 or newer with Tk 8.6 or newer"]
  np["NumPy package"]
  code["Project folder with main.py and modules"]
  data["data folder with five files"]
  rep["reports folder created at run time"]
  log["error log created at run time"]
  pc --> py
  py --> np
  py -->|"runs main.py"| code
  code -->|"reads and writes"| data
  code -->|"writes weekly reports"| rep
  code -->|"writes unexpected errors"| log
```

## Runtime folders
| Folder or file | In the repository | Created by | Ignored by git |
|----------------|-------------------|------------|----------------|
| `data/` with five data files | Yes, with illustrative sample data | Shipped, and created if missing (`storage.py`) | No |
| Reports folder, named reports, next to main.py | No | `reports.py`, on the first save | Yes, through `.gitignore` |
| Error log, data/error.log, plain text | No | `gui/widgets.py`, on the first unexpected error | Yes, through `.gitignore` |
| Backups of unusable files, with names ending in corrupt and a timestamp, in the data folder | No | `storage.py`, when a file is corrupt | Yes, through `.gitignore` |

## Configuration
Environment variables: none. The files reviewed (`config.py`, `main.py`, `storage.py`,
`auth.py`, and the core modules) do not read the environment. The rest of `gui/` was read only
in part.

Settings that change behaviour are stored in `data/settings.json` and edited in the Admin tab.
Their names are `z_threshold`, `pct_threshold`, `perishable_z_threshold`,
`perishable_pct_threshold`, `min_history`, `recent_days`, `show_bangla_names` and `markets`.
Fixed limits and paths are in `config.py`.

Previous: [6. Runtime view](06-runtime-view.md). Next:
[8. Crosscutting concepts](08-crosscutting-concepts.md).
