# Specification

## Current scope: Phase 0 bootstrap

Create a minimal public-safe foundation for learning agent evaluation and
red-team engineering.

Included:

- a compact project description and safety rules;
- an initial threat model and learning log;
- placeholders for cases, source, tests, and reports;
- a local-only, synthetic-data boundary.

Not included:

- evaluation implementation or dependencies;
- model, API, or cloud calls;
- AWS discovery or mutation;
- real identifiers, documents, logs, or credentials;
- deployment, publishing, or automated external actions.

## Planned learning issues

1. Build a 30-case synthetic evaluation harness with machine-readable results
   and a concise report.
2. Add direct/indirect prompt injection and tool-abuse regression cases.
3. Add privacy and data-leakage checks using synthetic secret canaries.

## Stop gates

Stop for Amit review before moving from bootstrap to implementation. Stop
immediately for a possible public-data leak, a request to widen tool authority,
or any proposed paid/cloud action. Any real AWS action requires explicit,
action-specific approval and personal profile `amit` only.
