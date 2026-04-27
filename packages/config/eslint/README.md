# @repo/eslint-config

Shared ESLint configuration for all packages and apps in this monorepo.

## Usage

```bash
pnpm --filter @repo/web add -D @repo/eslint-config
```

```js
// .eslintrc.js
module.exports = {
  extends: ["@repo/eslint-config/next"],
};
```

## Available Configs

| Config                        | Based on              | Use for               |
|-------------------------------|-----------------------|-----------------------|
| `@repo/eslint-config/base`    | eslint + typescript   | Any TS package        |
| `@repo/eslint-config/react`   | base + react rules    | React libraries       |
| `@repo/eslint-config/next`    | react + next.js rules | Next.js apps          |
| `@repo/eslint-config/node`    | base + node rules     | Node.js backends      |

## Modifying Rules

Rule changes affect the entire monorepo. Open a PR with context and tag the team for review before merging.
