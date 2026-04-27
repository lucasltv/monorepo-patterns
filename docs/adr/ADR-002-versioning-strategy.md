# ADR-002: Versioning Strategy — Changesets

- **Status:** Accepted
- **Date:** 2025-01-01
- **Authors:** @your-handle

---

## Context

With multiple publishable packages in the monorepo, we need a consistent strategy for:

- Incrementing package versions (semver)
- Generating changelogs automatically
- Coordinating releases of interdependent packages

## Decision

We will use **Changesets** (`@changesets/cli`). Every PR that modifies a publishable package must include a changeset file.

## Alternatives Considered

### Option A: Manual versioning

**Cons:**
- Error-prone
- Changelogs are inconsistent or missing
- Hard to coordinate across packages

### Option B: semantic-release

**Pros:**
- Fully automated from commit messages

**Cons:**
- Less flexible for multi-package coordination
- Cannot review what will be released before it happens

### Option C: Changesets ✅

**Pros:**
- Explicit: each PR declares its own version impact
- Changelogs reviewable in PRs before merge
- Handles multi-package version bumps automatically

**Cons:**
- Requires contributors to run `pnpm changeset` before merging

## Consequences

### Positive
- Clear audit trail per change
- `CHANGELOG.md` per package, always up to date
- Changelogs generated automatically at release time

### Negative
- PRs without a changeset blocked by CI check

### Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| Contributors forget to add a changeset | CI check validates changeset presence for affected packages |

## References

- [Changesets Documentation](https://github.com/changesets/changesets)
