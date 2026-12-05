# 7. Deployment view

This section describes how the app is built, where it runs and how it is configured. The repository
has no build pipeline, so the deployment is a folder on the user's computer.

## How it is built

Not applicable: there is no build step. The code is Python source. The repository has no Dockerfile,
no CI workflow under `.github/`, no hosting file and no deployment script.

## How it is run

The steps in `README.md`, "Quick start", are:

1. Install Python 3.10 or newer, with Tk 8.6 or newer. On Debian or Ubuntu, install Tk with
   `sudo apt install python3-tk`. On Windows and macOS, Tk comes with Python.
2. Install the NumPy dependency with `pip install -r requirements.txt`.
3. Start the app from the project folder with `python main.py`. The app finds its `data/` folder
   relative to `main.py`, so it also runs from any other working folder.
4. Optional: refresh the illustrative sample data with `python generate_sample_data.py --force`.
   This replaces everything in `data/`, including prices entered by hand.
5. Optional: run the tests with `python -m unittest discover -s tests -v`. The interface tests need a
   display and are skipped without one.

## Deployment diagram

The [C4 deployment diagram](../03-c4-model/05-deployment.md) shows the user's computer, the Python
runtime with NumPy, and the folders the app creates or uses.

## Environments

Only one environment is visible: a user's own computer, where the app runs. There is no test, staging
or production environment in the repository.

## Runtime folders

| Item | In the repository | Created by | Ignored by git |
|------|-------------------|------------|----------------|
| `data/` with the five data files | Yes, with the illustrative sample data | Shipped, and created if missing (`storage.py`) | No |
| `reports/` with the weekly reports | No | `reports.py`, on the first saved report | Yes (`.gitignore`) |
| `data/error.log`, the error log | No | `gui/widgets.py`, on the first unexpected error | Yes (`.gitignore`) |
| `data/*.corrupt-*`, backups of unusable files | No | `storage.py`, when a file is corrupt | Yes (`.gitignore`) |

## Configuration

The app reads no environment variables. Its settings are stored in `data/settings.json` and are
edited in the Admin tab. Fixed limits and paths are in `config.py`.

| Setting | Purpose | Default (`config.py`) |
|---------|---------|-----------------------|
| `z_threshold` | Standard deviations above the history for a normal product | 2.0 |
| `pct_threshold` | Percent above the reference price for a normal product | 15 |
| `perishable_z_threshold` | Standard deviations above the history for a perishable product | 2.5 |
| `perishable_pct_threshold` | Percent above the reference price for a perishable product | 25 |
| `min_history` | Prices needed in the history before the z-score is used | 5 |
| `recent_days` | Days in the recent window for the cheapest market and the basket | 14 |
| `show_bangla_names` | Show the Bangla product names | true |
| `markets` | The market list | Karwan Bazar, Mohammadpur Krishi Market, Shwapno |

**Evidence:** `README.md` ("Quick start", "Requirements"), `config.py`, `requirements.txt`, `pyproject.toml`, `.gitignore`, `storage.py`, `gui/widgets.py`
