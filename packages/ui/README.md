# @repo/ui

Shared UI component library used across all frontend applications in this monorepo.

## Installation

This is an internal package. Add it to any app:

```bash
pnpm --filter @repo/web add @repo/ui
```

## Usage

```tsx
import { Button, Input, Card } from "@repo/ui";

export function MyPage() {
  return (
    <Card>
      <Input placeholder="Enter value" />
      <Button variant="primary">Submit</Button>
    </Card>
  );
}
```

## Available Components

| Component | Description                          |
|-----------|--------------------------------------|
| `Button`  | Button with variant and size support |
| `Input`   | Text input with label and error state|
| `Card`    | Container with optional header       |
| `Modal`   | Accessible modal dialog              |
| `Badge`   | Status badge with color variants     |

## Development

```bash
# Preview components in isolation
pnpm --filter @repo/ui storybook
```

## Adding a New Component

1. Create the file under `src/components/`
2. Export it from `src/index.ts`
3. Write a Storybook story under `src/stories/`
4. Create a changeset (minor bump for new component)
