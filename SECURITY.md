# Security policy

## Reporting a vulnerability

Please report privately through GitHub:
**Security → Report a vulnerability** on this repository
(https://github.com/chanchalvdev/agentops-ai/security/advisories/new).

Include steps to reproduce. You can expect an acknowledgement within 3 working
days and an update on the fix within 14 days.

## In scope

- Escapes from the workspace sandbox (file access outside the workspace,
  commands outside the allowlist, writes that skip human approval)
- Prompt injection that bypasses budgets, permissions or approval gates
- Leaks of documents or traces across tenants
- Rate-limit or authentication bypasses in the API

## Supported versions

Only the latest commit on `main` receives security fixes.
