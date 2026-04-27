# @repo/utils

Shared utility functions and helpers used across all apps and packages.

## Installation

```bash
pnpm --filter @repo/web add @repo/utils
```

## Usage

```ts
import { formatDate, slugify, isNonNullable } from "@repo/utils";

const slug = slugify("Hello World"); // "hello-world"
const date = formatDate(new Date(), "dd/MM/yyyy"); // "27/04/2025"
```

## Available Utilities

### String

| Function             | Description                              |
|----------------------|------------------------------------------|
| `slugify(str)`       | Converts a string to a URL-safe slug     |
| `truncate(str, max)` | Truncates string with ellipsis           |
| `capitalize(str)`    | Capitalizes first letter                 |

### Date

| Function               | Description                           |
|------------------------|---------------------------------------|
| `formatDate(d, fmt)`   | Formats a date using a pattern        |
| `isToday(date)`        | Checks if a date is today             |
| `diffInDays(a, b)`     | Returns the difference in days        |

### Type Guards

| Function             | Description                                   |
|----------------------|-----------------------------------------------|
| `isNonNullable(val)` | Narrows `T \| null \| undefined` to `T`       |
| `isString(val)`      | Type guard for strings                        |
| `isNumber(val)`      | Type guard for numbers                        |

## Adding a New Utility

1. Add the function to the appropriate file under `src/`
2. Export it from `src/index.ts`
3. Write a unit test in `src/__tests__/`
4. Create a changeset (patch for new helper, minor for new module)
