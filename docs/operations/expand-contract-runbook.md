# Expand-and-Contract Migration Runbook

The migration synthesizer uses four phases to reduce compatibility risk.

## 1. Expand
Introduce the new schema structures while preserving the old application contract.

## 2. Backfill
Populate new structures in controlled batches. Select a positive integer batch size and monitor progress.

## 3. Switch
Move application reads and writes to the new representation after compatibility has been established.

## 4. Contract
Remove obsolete structures only after old application versions and dependencies are no longer using them.

## Operational checklist
- Identify old and new schema contracts.
- Review generated migration statements.
- Confirm dual-write or synchronization behavior where needed.
- Review backfill batch sizing.
- Verify application compatibility before switching.
- Delay destructive cleanup until the old contract is retired.
