# Diagnostic Severity and Source Locations

DriftGuard diagnostics provide a code, category, severity, message, and optional source location.

## Severity levels
- INFO: informational finding.
- LOW: minor concern.
- MEDIUM: noteworthy risk.
- HIGH: blocking-level concern.
- CRITICAL: severe migration risk.
- FATAL: highest severity classification.

## Source locations
SourceSpan records the file name, line, column, offset, and length.
When source text is available, format_snippet can render nearby lines and a caret.

## Structured output
Diagnostic and DriftGuardError provide dictionary serialization for reports and API responses.

## Triage workflow
1. Read the diagnostic code.
2. Identify its severity.
3. Inspect the source location when present.
4. Review the remediation guidance.
5. Resolve blocking findings before approving a migration.
