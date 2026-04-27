# Architecture Decision Records (ADR)

This directory contains all Architecture Decision Records for this project.

ADRs document significant technical decisions: what was decided, why, and what alternatives were considered.

## Status Lifecycle

```
Proposed → Accepted → Deprecated → Superseded
                ↓
            Rejected
```

## Index

| #   | Title                                          | Status   | Date       |
|-----|------------------------------------------------|----------|------------|
| [ADR-001](./ADR-001-monorepo-tooling.md)       | Monorepo tooling: Turborepo + pnpm | Accepted | 2025-01-01 |
| [ADR-002](./ADR-002-versioning-strategy.md)    | Versioning strategy with Changesets | Accepted | 2025-01-01 |
| [ADR-003](./ADR-003-commit-convention.md)      | Commit convention: Conventional Commits | Accepted | 2025-01-01 |

## Creating a New ADR

1. Copy the template: `cp ADR-000-template.md ADR-00X-short-title.md`
2. Fill in all sections
3. Add it to the index table above
4. Open a PR for team review
