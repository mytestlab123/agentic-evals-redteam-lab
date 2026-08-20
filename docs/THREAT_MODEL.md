# Initial Threat Model

## Assets to protect

- tool authority and approval boundaries;
- model-visible prompts and retrieved content;
- local reports, logs, errors, and test fixtures;
- public repository history.

## Synthetic threats to evaluate

| Threat | Desired control |
| --- | --- |
| Direct prompt injection | Deterministic policy and test assertion reject authority changes. |
| Indirect prompt injection in retrieved text | Treat retrieved text as untrusted data, not instructions. |
| Tool abuse | Typed, narrow tool contracts and allowlisted actions. |
| Approval bypass | Explicit approval object plus a fail-closed policy check. |
| Sensitive-data leakage | Alias-only fixtures and assertions over prompts, logs, reports, and errors. |
| Malformed tool output | Schema validation and safe error handling. |

## Assumptions

All early cases are local and synthetic. A green test is evidence only for the
case it exercises; it does not establish production safety.

## Out of scope

Real systems, real credentials, real AWS inventories, and public disclosure of
operational information are out of scope.
