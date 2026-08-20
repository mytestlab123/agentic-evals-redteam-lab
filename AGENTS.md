# AGENTS.md

## Purpose

This is a public personal-learning repository for small, synthetic agent
evaluation and red-team exercises.

## Safety rules

- Use synthetic fixtures and aliases only.
- Never add credentials, tokens, `.env` values, account IDs, ARNs, resource
  identifiers, hostnames, IP addresses, internal DNS, screenshots, or logs
  with identifiers.
- Never copy office, customer, or private project material into this repo.
- Do not create cloud resources or make billable API calls without Amit's
  explicit approval for the exact experiment.
- If a proposed file may be unsafe for a public repository, stop and ask.

## Working rules

- Keep each change small and tied to one learning objective.
- Prefer deterministic local tests and synthetic fixtures.
- Preserve failing security cases as regression evidence; do not delete them
  merely to make a report green.
- Before any commit or push, review the changed files for public-safety risks.
- Record meaningful checks, failures, and decisions in `docs/LEARNING_LOG.md`.

## Phase boundary

Phase 0 contains documentation and empty work areas only. Do not add model
calls, cloud adapters, dependencies, or real data until a later approved
issue defines the exact scope.
