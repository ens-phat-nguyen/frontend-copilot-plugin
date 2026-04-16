---
applyTo: "**/*.tsx,**/*.ts"
---

# Import Conventions

## Path Aliases

Use the `{{PATH_ALIAS}}` path alias for all cross-module imports. **Never** use relative
`../../../` paths to reach outside the current feature folder.

```ts
import { useEntityQuery } from "{{PATH_ALIAS}}{{GQL_GENERATED_PATH}}";
import MyComponent from "{{PATH_ALIAS}}{{CONTAINERS_PATH}}/Patients/components/MyComponent";
import { useCustomHook } from "{{PATH_ALIAS}}{{SHARED_PATH}}/hooks/useCustomHook";
import type { Patient } from "{{PATH_ALIAS}}{{CONTAINERS_PATH}}/Patients/interfaces";
```

### Available Aliases

{{ALIAS_MAP}}

## Import Order

ESLint enforces the following order — keep groups separated by a blank line:

1. **External packages** — React, {{UI_LIBRARY}}, Apollo, third-party libs
2. **Internal aliased imports** — anything starting with `{{PATH_ALIAS}}`
3. **Relative imports** — only for files within the same feature folder

```ts
// 1. External
import { useState, useCallback } from "react";
import { Button, Form } from "antd";
import { useApolloClient } from "@apollo/client";
import dayjs from "dayjs";

// 2. Internal aliased
import { useGetEntityQuery } from "{{PATH_ALIAS}}graphql/generated/schemas";
import { useUIStore } from "{{PATH_ALIAS}}{{STORES_PATH}}";
import type { Entity } from "{{PATH_ALIAS}}{{CONTAINERS_PATH}}/Entity/interfaces";

// 3. Relative (same feature only)
import EntityAvatar from "./EntityAvatar";
import { formatEntityName } from "../utils/entity-helpers";
```

## Type-Only Imports

Prefer `import type` for pure type imports to keep runtime bundles lean:

```ts
import type { ApolloError } from "@apollo/client";
import type {
  Entity,
  EntityStatus,
} from "{{PATH_ALIAS}}{{CONTAINERS_PATH}}/Entity/interfaces";
```

## Strings

- Use **single quotes** for all string literals.
- Use **template literals** instead of string concatenation:

```ts
// ✅
const message = `Welcome back, ${user.name}!`;

// ❌
const message = "Welcome back, " + user.name + "!";
```
