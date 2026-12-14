# ICC Bank ATM — corrected for Python 3.15.3

A dark-themed Tkinter + SQLite ATM: create an account, log in with a PIN, see
the balance and the last ledger entries, deposit, withdraw, transfer, change the
PIN, print a mini statement, and open a plain-text login recovery file if a PIN
is forgotten. Messages appear in a strip inside the window — there are no pop-up
dialogs. The banking rules live in `atm_core.py` (no display needed), the screens
in `ATMmain.py`.

This copy is the same application, made clean on **Python 3.15.3**: it runs with
no errors and no deprecation warnings.

## Files

| File | What it is |
| --- | --- |
| `ATMmain.py` | Tkinter front end — one window, one main loop, dark theme, no dialogs |
| `atm_core.py` | All banking logic, every SQLite statement, and the recovery file |
| `ATMdatabase.db` | Your existing database (one account: `Deep12`) |
| `test_atm_core.py` | 45 tests for the banking logic, no display needed |
| `test_atm_gui.py` | 42 tests for the screens (hidden window, or a stand-in when headless) |
| `run.cmd` | Windows launcher: finds Python 3.15, starts the app, writes `run-log.txt` |
| `run-tests.cmd` | Windows launcher: runs both test suites with warnings as errors |
| `pyproject.toml` | Project metadata; `requires-python = ">=3.15"` |
| `requirements.txt` | Nothing to install — there is no third-party dependency |

## Run it

Windows: double-click `run.cmd`.

Any platform:

```
python ATMmain.py
```

`python ATMmain.py --version` prints the version and exits. The database sits
next to the code; set the `ATM_DB` environment variable to keep it somewhere
else. `ATM_recovery_login_data.txt` is written next to it whenever a PIN is
created or changed, and the login screen's "Forgot your PIN?" page shows where
it is.

## Run the tests

```
python test_atm_core.py
python test_atm_gui.py
```

or `run-tests.cmd` on Windows. Both are run with deprecation warnings treated as
errors, so anything Python 3.15 only warns about fails the run:

```
python -W error::DeprecationWarning test_atm_core.py
```

## What was changed for Python 3.15

The application already ran, but a few things in 3.15 touch it. Each is fixed at
the place it matters, and no behaviour changed.

1. **`re.Pattern.match()` is soft-deprecated in 3.15** in favour of
   `re.Pattern.prefixmatch()` (same behaviour). The two places that parse the
   version 1 ledger now go through one helper, `prefix_match()`, which uses
   `prefixmatch()` where the interpreter has it and falls back to `match()` on
   3.14 and older — so the same file runs on both without a warning.
2. **`sqlite3.connect()` takes only the database path positionally in 3.15**;
   every other argument is keyword-only. `timeout=5` was already passed by name,
   which is correct on 3.15 and on every earlier version. Left as it was.
3. **UTF-8 is the default encoding (PEP 686).** The recovery file already passed
   `encoding="utf-8"` on every open, which is what PEP 686 makes the default;
   `main()` now also reconfigures the console streams to UTF-8 with
   `errors="replace"`, so printing a name typed in Devanagari, Bengali or Tamil
   cannot crash on a Windows console that still uses a legacy code page.
4. **The tkinter import is guarded.** It is already an explicit named import
   (no wildcard); it now sits in a `try`/`except ImportError` that explains a
   Python built without Tk instead of raising a bare traceback, and `Tk()`
   failing (no display) prints a message and returns 1.
5. **`typing.NamedTuple` keyword syntax was removed in 3.15.** `NewAccount`
   already uses the class syntax, which is the supported form. Left as it was.

Two changes are about running, not about the language:

- **`run.cmd` is straight-line.** The previous launcher called a bare `python`,
  which opens the Microsoft Store on a machine with no Python on PATH. This one
  tries `py -3.15`, then `py -3`, then `python`, explains what to install if none
  is found, writes the app's output to `run-log.txt`, and always ends on a pause.
  It has no labels or `goto`, so it cannot close itself if line endings change
  in transit.
- **`run-tests.cmd`** was added so both suites can be run with one double-click.

## Verified

- `python -W error::DeprecationWarning test_atm_core.py` — 45 tests pass.
- `python -W error::DeprecationWarning test_atm_gui.py` — 42 tests pass.
- All four modules compile with `python -m py_compile`.
- A non-ASCII name (`Ütkar Nair`) registers and comes back unchanged from the
  UTF-8 recovery file.

The code also runs on Python 3.10–3.14 thanks to the `prefixmatch` fallback, but
3.15.3 is the version it is written for.
