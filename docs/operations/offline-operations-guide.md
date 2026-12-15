# Offline Operations Guide

DriftGuard is designed to run without external API or cloud dependencies.

## Environment
- Python 3.11 or newer.
- Project dependencies are declared in pyproject.toml.
- SQLite shadow verification uses Python's sqlite3 support.

## Common commands
Run scenarios:
python -m driftguard scenarios --run all

Run a simulation:
python -m driftguard simulate schema.sql migration.sql --dialect postgresql

Generate an expand-and-contract plan:
python -m driftguard expand-contract schema.sql migration.sql --dialect postgresql

Generate synthetic data:
python -m driftguard synth schema.sql --rows 50 --workload 25 --format sql

Generate a query plan:
python -m driftguard plan schema.sql queries.sql --migration migration.sql --rows 500000

Launch the local web interface:
python -m driftguard serve --port 8765

## Operational guidance
Keep input SQL files under version control, retain generated reports, and review findings before deployment.
