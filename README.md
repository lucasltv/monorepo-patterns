# my-monorepo

> Monorepo powered by Turborepo + pnpm workspaces.

## Structure

```
my-monorepo/
├── apps/
│   ├── web/              # Frontend application (Next.js)
│   └── api/              # Backend application (Node.js/Express)
├── packages/
│   ├── ui/               # Shared UI component library
│   ├── utils/            # Shared utility functions
│   └── config/
│       ├── eslint/       # Shared ESLint configuration
│       └── typescript/   # Shared TypeScript configuration
├── docs/
│   └── adr/              # Architecture Decision Records
└── .changeset/           # Changesets for versioning and changelogs
```

## Prerequisites

| Tool    | Min version |
|---------|-------------|
| Node.js | 20.x        |
| pnpm    | 9.x         |
| Git     | 2.x         |

## Getting Started

```bash
# 1. Clone
git clone https://github.com/your-org/my-monorepo.git
cd my-monorepo

# 2. Install dependencies
pnpm install

# 3. Build all packages
pnpm build

# 4. Start development
pnpm dev
```

## Available Scripts

| Command           | Description                                   |
|-------------------|-----------------------------------------------|
| `pnpm dev`        | Start all apps in development mode            |
| `pnpm build`      | Build all packages and apps                   |
| `pnpm lint`       | Lint all packages                             |
| `pnpm test`       | Run tests across all packages                 |
| `pnpm typecheck`  | Run TypeScript type checking                  |
| `pnpm changeset`  | Create a new changeset                        |
| `pnpm release`    | Publish packages with changesets              |

## Packages & Apps

| Name                       | Type    | Description                  |
|----------------------------|---------|------------------------------|
| `@repo/web`                | app     | Main frontend application    |
| `@repo/api`                | app     | REST API backend             |
| `@repo/ui`                 | package | Shared UI components         |
| `@repo/utils`              | package | Shared utility functions     |
| `@repo/eslint-config`      | package | Shared ESLint rules          |
| `@repo/typescript-config`  | package | Shared TypeScript configs    |

## Documentation

- [Contributing Guide](./CONTRIBUTING.md)
- [Architecture Decision Records](./docs/adr/README.md)
- [Changelog](./CHANGELOG.md)
