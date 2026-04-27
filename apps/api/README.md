# @repo/api

REST API backend built with Node.js and Express.

## Stack

- **Runtime:** Node.js 20
- **Framework:** Express
- **Validation:** zod
- **Utilities:** `@repo/utils`

## Development

```bash
# From root
pnpm --filter @repo/api dev

# From this directory
pnpm dev
```

## Environment Variables

Copy `.env.example` to `.env`:

| Variable       | Description                          | Required |
|----------------|--------------------------------------|----------|
| `PORT`         | Server port (default: 4000)          | No       |
| `DATABASE_URL` | PostgreSQL connection string         | Yes      |
| `JWT_SECRET`   | Secret for JWT signing               | Yes      |
| `NODE_ENV`     | Environment name                     | Yes      |

## Scripts

| Command          | Description                        |
|------------------|------------------------------------|
| `pnpm dev`       | Start dev server with hot reload   |
| `pnpm build`     | Compile TypeScript to `dist/`      |
| `pnpm start`     | Run compiled output                |
| `pnpm lint`      | Run ESLint                         |
| `pnpm typecheck` | Run TypeScript compiler check      |
| `pnpm test`      | Run test suite                     |

## Project Structure

```
apps/api/
├── src/
│   ├── controllers/  # Route handlers
│   ├── middlewares/  # Express middlewares
│   ├── routes/       # Route definitions
│   ├── services/     # Business logic
│   ├── models/       # Data models / DB schemas
│   └── index.ts      # Entry point
└── tests/            # Unit and integration tests
```

## API Documentation

Swagger/OpenAPI docs available at `/api/docs` in development mode.
