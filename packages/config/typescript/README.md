# @repo/typescript-config

Shared `tsconfig.json` base configurations for all packages and apps in this monorepo.

## Usage

```json
{
  "extends": "@repo/typescript-config/base.json",
  "compilerOptions": {
    "outDir": "dist",
    "rootDir": "src"
  },
  "include": ["src"]
}
```

## Available Configs

| File                  | Use for                        |
|-----------------------|--------------------------------|
| `base.json`           | Any TypeScript package         |
| `nextjs.json`         | Next.js applications           |
| `react-library.json`  | React component libraries      |
| `node.json`           | Node.js backends               |

## Defaults Applied

| Option                       | Value      |
|------------------------------|------------|
| `strict`                     | `true`     |
| `noUncheckedIndexedAccess`   | `true`     |
| `moduleResolution`           | `bundler`  |
| `target`                     | `ES2022`   |

> Changes to these defaults affect the entire monorepo — discuss before modifying.
