# Contributing Guide

Please read this guide before opening issues or pull requests.

## Table of Contents

- [Development Workflow](#development-workflow)
- [Commit Convention](#commit-convention)
- [Branching Strategy](#branching-strategy)
- [Creating a Changeset](#creating-a-changeset)
- [Pull Request Process](#pull-request-process)
- [Adding a New Package](#adding-a-new-package)

---

## Development Workflow

```bash
# Install all dependencies from root
pnpm install

# Run a specific app
pnpm --filter @repo/web dev

# Run a specific package script
pnpm --filter @repo/utils build

# Add a dependency to a specific package
pnpm --filter @repo/web add axios

# Add a shared internal package as dependency
pnpm --filter @repo/web add @repo/ui
```

---

## Commit Convention

This project follows [Conventional Commits](https://www.conventionalcommits.org/).

### Format

```
<type>(<scope>): <short description>

[optional body]

[optional footer(s)]
```

### Types

| Type       | When to use                                              |
|------------|----------------------------------------------------------|
| `feat`     | New feature                                              |
| `fix`      | Bug fix                                                  |
| `docs`     | Documentation only                                       |
| `style`    | Formatting, missing semicolons (no logic change)         |
| `refactor` | Code change that is not a fix or feature                 |
| `test`     | Adding or updating tests                                 |
| `chore`    | Build process, dependency updates, tooling               |
| `perf`     | Performance improvement                                  |
| `ci`       | CI/CD configuration changes                              |

### Examples

```bash
feat(ui): add Button component with variant support
fix(api): handle null response on user fetch
docs(adr): add ADR-003 for state management choice
chore(deps): update turborepo to 2.x
```

### Breaking Changes

Add `!` after the type and describe in the footer:

```
feat(api)!: change authentication endpoint path

BREAKING CHANGE: /auth/login is now /v2/auth/login
```

---

## Branching Strategy

| Branch      | Purpose                  |
|-------------|--------------------------|
| `main`      | Production-ready code    |
| `develop`   | Integration branch       |
| `feat/<n>`  | New features             |
| `fix/<n>`   | Bug fixes                |
| `chore/<n>` | Maintenance tasks        |

---

## Creating a Changeset

Every PR that changes a publishable package **must** include a changeset.

```bash
# 1. Stage your changes
git add .

# 2. Create a changeset
pnpm changeset

# Follow the interactive prompt:
#   - Select affected packages
#   - Choose bump type: patch | minor | major
#   - Write a summary of the change

# 3. Commit the generated file
git add .changeset/
git commit -m "chore: add changeset"
```

### Bump Types

| Type    | When to use                         | Example              |
|---------|-------------------------------------|----------------------|
| `patch` | Bug fix, internal refactor          | `1.0.0` → `1.0.1`   |
| `minor` | New backward-compatible feature     | `1.0.0` → `1.1.0`   |
| `major` | Breaking change                     | `1.0.0` → `2.0.0`   |

---

## Pull Request Process

1. Branch off `develop`
2. Make your changes and write tests
3. Create a changeset if a publishable package was modified
4. Open a PR targeting `develop`
5. Fill in the PR template
6. Wait for CI to pass
7. Request review from at least one team member
8. Squash and merge after approval

---

## Adding a New Package

```bash
# 1. Create the folder
mkdir packages/my-new-package

# 2. Initialize
cd packages/my-new-package && pnpm init

# 3. Name it following the convention: @repo/<name>

# 4. Extend the shared tsconfig
# See packages/config/typescript/README.md

# 5. Add it to the root README.md table
```
