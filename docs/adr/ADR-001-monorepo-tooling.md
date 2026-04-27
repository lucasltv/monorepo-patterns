# ADR-001: Monorepo Tooling — Turborepo + pnpm

- **Status:** Accepted
- **Date:** 2025-01-01
- **Authors:** @your-handle

---

## Context

The project has multiple applications and shared packages. We need a toolchain that handles:

- Incremental builds (only rebuild what changed)
- Parallel task execution
- Shared dependency management
- Local and remote caching
- Good DX without complex configuration

## Decision

We will use **Turborepo** as the task orchestration layer and **pnpm workspaces** for dependency management.

## Alternatives Considered

### Option A: Nx

**Pros:**
- Mature ecosystem with generators and migrations
- Deep IDE integrations

**Cons:**
- Heavy configuration overhead
- Opinionated project structure
- Steeper learning curve

### Option B: Lerna + npm workspaces

**Pros:**
- Long-standing project, well-known

**Cons:**
- Slower builds compared to Turborepo
- Less active development
- npm workspaces slower than pnpm

### Option C: Turborepo + pnpm workspaces ✅

**Pros:**
- Simple `turbo.json` configuration
- Excellent remote caching support
- pnpm is faster and more disk-efficient
- Strong community adoption

**Cons:**
- Remote cache requires Vercel account or self-hosted solution
- Less opinionated (less scaffolding)

## Consequences

### Positive
- Incremental cached builds — CI times reduce significantly
- pnpm prevents phantom dependencies
- Simple mental model: tasks in `turbo.json`, run from root

### Negative
- Team needs to understand pnpm workspace protocol (`workspace:*`)
- Remote cache setup required for full CI benefit

### Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| pnpm unfamiliarity in the team | Document common commands in CONTRIBUTING.md |

## References

- [Turborepo Documentation](https://turbo.build/repo/docs)
- [pnpm Workspaces](https://pnpm.io/workspaces)
