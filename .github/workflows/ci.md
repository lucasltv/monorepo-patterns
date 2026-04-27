# CI Workflow

This document describes the CI pipeline defined in `ci.yml`.

## Triggers

| Event               | Branches          |
|---------------------|-------------------|
| Push                | `main`, `develop` |
| Pull Request        | `main`, `develop` |

## Jobs

### 1. `lint`

Runs ESLint across all packages using Turborepo cache.

```
pnpm lint
```

### 2. `typecheck`

Runs TypeScript compiler check across all packages.

```
pnpm typecheck
```

### 3. `test`

Runs the test suite across all packages.

```
pnpm test
```

### 4. `build`

Builds all packages and apps. Depends on `lint`, `typecheck`, and `test`.

```
pnpm build
```

### 5. `changeset-check`

On PRs only. Validates that a changeset is present when a publishable package was modified.

## Caching

Turborepo remote cache is enabled via `TURBO_TOKEN` and `TURBO_TEAM` secrets.  
Set these in **Settings → Secrets and variables → Actions**.

## Required Secrets

| Secret        | Description                        |
|---------------|------------------------------------|
| `TURBO_TOKEN` | Turborepo remote cache token       |
| `TURBO_TEAM`  | Turborepo team slug                |
