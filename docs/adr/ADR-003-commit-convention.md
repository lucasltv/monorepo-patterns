# ADR-003: Commit Convention — Conventional Commits

- **Status:** Accepted
- **Date:** 2025-01-01
- **Authors:** @your-handle

---

## Context

Without a commit convention, the git history becomes hard to navigate. We need a standard that:

- Makes each commit's purpose immediately clear
- Enables automated tooling (linting, changelog generation)
- Is consistent across the entire team

## Decision

We will adopt the **Conventional Commits** specification, enforced via `commitlint` and `husky` git hooks.

## Alternatives Considered

### Option A: No convention

**Cons:**
- Inconsistent history
- No automation possible

### Option B: Gitmoji

**Pros:**
- Visually distinctive

**Cons:**
- Subjective emoji choice leads to inconsistency
- Not machine-parseable in a standard way

### Option C: Conventional Commits ✅

**Pros:**
- Widely adopted industry standard
- Machine-parseable (enables commitlint, release automation)
- Breaking changes are explicit via `!` or `BREAKING CHANGE` footer

**Cons:**
- Slightly more verbose
- Requires discipline and tooling to enforce

## Consequences

### Positive
- `git log --oneline` becomes a readable summary of changes
- Breaking changes are never accidentally missed

### Negative
- New contributors need to learn the format

### Risks & Mitigations

| Risk | Mitigation |
|------|------------|
| Developer frustration with rejected commits | Document format in CONTRIBUTING.md with examples; provide commitizen CLI |

## References

- [Conventional Commits Specification](https://www.conventionalcommits.org/)
- [commitlint](https://commitlint.js.org/)
