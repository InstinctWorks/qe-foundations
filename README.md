# QE Foundations

A Python quality-engineering toolkit covering test-data generation, data validation, SQL-based data-quality checks, and logging — built as a collaborative training exercise during Revature's QE Foundations course (Project 1).

This is coursework, not production software: the goal was to practice utility design, exception handling, logging, unit testing, and SQL data validation in a realistic (if small) QA scenario, working in pairs across several days.

## Collaborators

Built by Antoine Tran and George (georggeo23), with the SQL validation suite completed as a pair-programming exercise (see [`qe_foundations/docs/retrospective.md`](qe_foundations/docs/retrospective.md) and [`qe_foundations/docs/pairing_log.md`](qe_foundations/docs/pairing_log.md)).

## What's implemented

- **`qe_foundations/utils/`** — reusable string, number, date, and test-data generation helpers (`slugify`, `mask_email`, `is_valid_email`, `clamp`, `add_days`, `days_between`, `make_users`). Verified by `smoke_utils.py`.
- **`qe_foundations/validation/`** — a SQL-rule runner: it loads seed data into SQLite, parses validation rules out of [`sql/validation_queries.sql`](sql/validation_queries.sql), runs each one, and reports PASS/FAIL/INFO with logging. Covered by 6 passing `unittest` tests in [`qe_foundations/tests/test_validation.py`](qe_foundations/tests/test_validation.py).
- **`sql/validation_queries.sql`** — 12 data-quality rules (completeness, validity, consistency, accuracy) plus 2 "expectation" rules that confirm specific known-good rows exist.
- Logging (console at INFO, file at DEBUG) via `qe_foundations.validation.runner.setup_logging`.

## What's not implemented (by design)

- **`qe_foundations/ingestion/readers.py`** — the CSV/JSON/XML reader functions (`read_csv_records`, `read_json_records`, `read_xml_records`) are left as `NotImplementedError` stubs. They were a separate ingestion exercise that this pass of the project did not reach, and they are left unfinished here rather than completed just to make the repository look done. The surrounding ingestion package (`contexts.py`, `exceptions.py`, `loader.py`, `validation.py`) is otherwise in place and ready for those readers once implemented.
- The three "stretch" SQL rules (`S-01`–`S-03`, commented out at the bottom of `sql/validation_queries.sql`) were not attempted.

## Why the validation suite reports failures

The seed data in [`qe_foundations/data/test_runs_seed.sql`](qe_foundations/data/test_runs_seed.sql) intentionally plants data-quality defects (missing fields, bad timestamps, out-of-range retry counts, inconsistent statuses, and so on). Running the full rule suite is expected to report a mix of results:

- 12 rules currently **FAIL** — each one catching a specific planted defect (e.g. `R-01` flags 3 runs with a missing `executed_by`; `R-06` flags retry counts of `-1` and `7`). This is correct, expected behavior, not a bug: it's proof the rules work. [`qe_foundations/docs/defect_checklist.md`](qe_foundations/docs/defect_checklist.md) records the predicted vs. actual defective `run_id`s for every rule.
- 2 rules (`E-01`, `E-02`) **PASS** — these aren't violation checks, they confirm specific known-good rows exist in the seed data.

## Prerequisites

- Python 3.10+
- `pip`

## Setup

```bash
python -m venv .venv
```

Activate it:

```bash
# Windows PowerShell
.\.venv\Scripts\Activate.ps1

# Git Bash on Windows
source .venv/Scripts/activate

# Linux/macOS
source .venv/bin/activate
```

Install dependencies:

```bash
python -m pip install -r requirements.txt       # runtime (requests)
python -m pip install -r requirements-dev.txt   # + pytest
```

## Running

**Smoke test** (verifies the environment and the `utils` package):

```bash
python smoke_utils.py
```

Expected: `7/7 checks passed`.

**Unit tests** (the validation runner, using `unittest`):

```bash
python -m unittest qe_foundations.tests.test_validation -v
```

Expected: `OK` (6 tests). The same tests also run under `pytest`:

```bash
python -m pytest qe_foundations/tests -v
```

**SQL validation suite** (loads the seed data into a throw-away in-memory SQLite database and runs every rule):

```bash
python -m qe_foundations.validation
```

This exits with code `1` because, by design, several rules fail against the planted defects (see above). To run the suite in a demo/CI context without that exit code:

```bash
python -m qe_foundations.validation --allow-failures
```

Other useful modes:

```bash
python -m qe_foundations.validation --show R-04              # preview one rule's rows
python -m qe_foundations.validation --query "SELECT * FROM test_runs LIMIT 5"
python -m qe_foundations.validation --setup-only --db test_runs.db   # build a file you can open in DB Browser for SQLite
```

A log file is written to `logs/validation.log` (DEBUG detail; ignored by git).

## Continuous integration

[`.github/workflows/tests.yml`](.github/workflows/tests.yml) runs the smoke test and the `unittest` suite on every push to `main` and on every pull request.

## Repository structure

```
qe_foundations/
  utils/           string, number, date, and test-data generation helpers
  ingestion/       CSV/JSON/XML ingestion scaffolding (readers unimplemented, see above)
  validation/      SQL rule parser + runner (runner.py), custom exceptions
  data/            seed SQL (schema + intentionally defective seed rows)
  tests/           unittest suite for the validation runner
  docs/            pairing log, retrospective, defect checklist/reports, PR checklist
sql/
  validation_queries.sql   the 12+2 validation rules (SQL, with @rule/@expect headers)
check_exercise.py          self-check script for this exercise (see note below)
smoke_utils.py              smoke test for qe_foundations.utils
requirements.txt / requirements-dev.txt
.github/workflows/tests.yml
```

> **Note on `check_exercise.py`:** this is the course's self-check script, meant to be run *during* the exercise, on the feature branch, before merging. Some of its Git-workflow checks (e.g. "you are on main", commit count) will correctly fail if you run it after the feature branch has already been merged — that's expected, not a regression.

## Known limitations

- `qe_foundations/ingestion/readers.py` is intentionally unfinished (see above).
- The SQL validation suite always reports failures against the sample seed data — that's the point of the exercise, not a defect in the runner.
- No CI workflow runs the SQL validation suite itself (`python -m qe_foundations.validation`), since a non-zero exit is its expected, successful outcome; the workflow instead runs the smoke test and unit tests, which have unambiguous pass/fail results.

## Project status

Complete as a training exercise through the SQL validation milestone (utilities, logging, SQL rule suite, unit tests, documentation). The data-ingestion readers are a known, intentionally unfinished piece.

## Technologies

Python, SQLite, `unittest`, `pytest`, GitHub Actions.
