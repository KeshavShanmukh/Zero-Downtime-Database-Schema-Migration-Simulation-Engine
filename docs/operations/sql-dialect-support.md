# SQL Dialect Support Reference

DriftGuard documents support for PostgreSQL, MySQL/InnoDB, SQLite 3, Microsoft SQL Server, and Oracle SQL.

## Dialect-specific syntax
- PostgreSQL: dollar-quoted strings and standard identifier quoting.
- MySQL: backtick identifiers and conditional comments.
- SQLite: SQLite-compatible schema and transaction syntax.
- SQL Server: bracket identifiers and GO batch separators.
- Oracle: Oracle SQL syntax and dialect-aware output.

## Parser workflow
1. Tokenize the input using the SQL lexer.
2. Parse tokens into SQL syntax structures.
3. Apply supported statements to a catalog where required.
4. Print or transpile using the requested target dialect.

## Review checklist
- Confirm the source dialect.
- Confirm the target dialect.
- Review identifier quoting.
- Review transaction and batch boundaries.
- Inspect unsupported-feature diagnostics.
