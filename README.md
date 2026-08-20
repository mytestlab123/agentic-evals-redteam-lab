# Agentic Evals Red-Team Lab

A small, public, personal learning repository for evaluating agent behavior
with synthetic data only.

This lab will build repeatable checks for normal requests, unsafe requests,
approval requirements, prompt injection, tool abuse, and accidental data
leakage. The goal is understandable engineering, not a production service.

## Current phase

Phase 0 establishes the safety contract and project layout. No evaluation
harness, cloud connection, model call, or dependency is included yet.

## Learning path

1. Create a local synthetic evaluation harness with deterministic pass/fail
   rules.
2. Add synthetic prompt-injection and tool-abuse cases.
3. Prove synthetic identifiers and secret canaries do not leak into prompts,
   logs, reports, or exceptions.

See `SPEC.md` for scope and stop gates, `docs/THREAT_MODEL.md` for the
initial threats, and `docs/LEARNING_LOG.md` for evidence from each exercise.

## Public safety

Never place real credentials, account identifiers, ARNs, resource names,
hostnames, IP addresses, internal documents, or operational logs here. Use
aliases such as `ACCOUNT_A`, `EC2_RESOURCE_01`, and `S3_RESOURCE_01`.
