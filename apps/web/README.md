# @repo/web

Frontend application built with Next.js.

## Stack

- **Framework:** Next.js 14 (App Router)
- **Styling:** Tailwind CSS
- **Components:** `@repo/ui`
- **Utilities:** `@repo/utils`

## Development

```bash
# From root
pnpm --filter @repo/web dev

# From this directory
pnpm dev
```

## Environment Variables

Copy `.env.example` to `.env.local`:

| Variable                 | Description                                      | Required |
|--------------------------|--------------------------------------------------|----------|
| `NEXT_PUBLIC_API_URL`    | Base URL of the API                              | Yes      |
| `NEXT_PUBLIC_APP_ENV`    | Environment (`development`, `production`)        | Yes      |

## Scripts

| Command          | Description                    |
|------------------|--------------------------------|
| `pnpm dev`       | Start dev server on port 3000  |
| `pnpm build`     | Production build               |
| `pnpm start`     | Start production server        |
| `pnpm lint`      | Run ESLint                     |
| `pnpm typecheck` | Run TypeScript compiler check  |

## Project Structure

```
apps/web/
├── app/          # Next.js App Router pages and layouts
├── components/   # Local components (not shared)
├── hooks/        # React custom hooks
├── lib/          # Utilities and config local to this app
├── public/       # Static assets
└── styles/       # Global CSS
```
