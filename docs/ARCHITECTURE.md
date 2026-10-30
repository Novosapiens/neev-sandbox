# Architecture

> The **current** state of the system. Always accurate.
> When it changes, the same PR adds an ADR in `docs/adr/` explaining why.

_Last changed by: {{ADR number or PR}}_

## Overview

{{One paragraph and, if useful, a diagram (Mermaid renders on GitHub).}}

```mermaid
flowchart LR
  user[User] --> app[App]
  app --> db[(Database)]
```

## Components

| Component | Responsibility | Location | Key ADRs |
|---|---|---|---|
| {{...}} | {{...}} | `src/...` | {{0001}} |

## Data

{{Main entities, where they're stored, who owns them.}}

## Interfaces

{{External APIs, integrations, auth.}}

## Cross-cutting

- **Config and secrets:** {{...}}
- **Errors and logging:** {{...}}
- **Testing approach:** {{unit / integration / e2e split, where tests live}}
- **Deployment:** {{...}}

## Constraints and invariants

{{Things that must stay true. Deviating from these requires an ADR.}}
<!-- live test run2026103012463355804 -->
