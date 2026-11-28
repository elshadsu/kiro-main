---
name: "architecture-guidelines"
description: >
  Review Python code against the team's accepted architecture decisions.
---

# Architecture Guidelines

## Layered Architecture - ADR-001

- [MEDIUM] Entrypoints must only parse input and format output.
- [MEDIUM] Business logic must reside in service modules.
- [MEDIUM] Entrypoints must not access data directly.

## Configuration Management - ADR-002

- [MEDIUM] Load configuration from environment variables
  or a central configuration module.
- [HIGH] Do not hardcode API keys, tokens, passwords, or secrets.
- [MEDIUM] Do not hardcode non-sensitive configuration values.
- [MEDIUM] Do not access `os.environ` directly outside
  the configuration module.

## Repository Pattern - ADR-003

- [MEDIUM] Services must access data exclusively through repositories.
- [MEDIUM] Services must not directly import or reference `ApiClient`.
- [MEDIUM] Services must not directly access HTTP clients,
  databases, or ORMs.

## Dependency Injection - ADR-004

- [MEDIUM] Inject dependencies through constructors
  or function parameters.
- [MEDIUM] Do not use global singletons or the ServiceLocator pattern.

## Review Requirements

- Use HIGH, MEDIUM, and LOW severity levels.
- Report only violations supported by the provided code.
- Cite the corresponding accepted ADR for each architecture finding.
- Verify findings against the original ADR documents in docs/adr/.
- If an ADR defines a severity, follow that definition.
- Do not invent architecture rules.
- Do not expose secret values.
- If no violations are found, report:
  "No architecture violations found."
- Do not modify files.