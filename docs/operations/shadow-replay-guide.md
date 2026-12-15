# Shadow Database Replay Workflow

DriftGuard provides a shadow execution simulator and SQLite in-memory cross-verification.

## Replay concepts
- Execute migration scenarios against a shadow representation.
- Model transaction boundaries.
- Exercise savepoints and rollback behavior.
- Inspect constraint violations and replay failures.

## Suggested workflow
1. Prepare the source schema and migration.
2. Select the SQL dialect.
3. Run the simulation command.
4. Review replay findings and generated reports.
5. Investigate divergence before approving deployment.

## Transaction review
Pay particular attention to BEGIN, COMMIT, SAVEPOINT, and ROLLBACK behavior.
Review foreign-key actions and strict type validation when relevant.

## Report outputs
The project supports executive Markdown, JSON, and standalone HTML reporting.
