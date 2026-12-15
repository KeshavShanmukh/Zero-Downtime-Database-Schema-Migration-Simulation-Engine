# Migration-Planner: Compatibility-Review

## Purpose

This reference documents the Compatibility-Review review considerations for the Migration-Planner subsystem in DriftGuard.

## Review checklist

- Identify the inputs and outputs involved in this subsystem.
- Review expected behavior for ordinary and boundary-case inputs.
- Check how invalid or unsupported inputs are reported.
- Consider interactions with the other DriftGuard subsystems.
- Review whether configuration and defaults are clearly documented.
- Check whether generated diagnostics and reports communicate relevant findings.
- Record any limitations that require additional implementation work.

## Change review

For changes affecting this subsystem:

1. Keep the behavior consistent with the existing project architecture.
2. Avoid introducing external API or cloud dependencies.
3. Preserve compatibility with the supported Python version.
4. Document intentional behavior changes.
5. Review the resulting source changes before merging.

## Scope

This document is a subsystem-specific engineering review guide. It does not claim that unimplemented capabilities are already supported.
