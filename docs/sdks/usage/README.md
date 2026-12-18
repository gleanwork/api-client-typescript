# Admin.Usage

## Overview

### Available Operations

* [getPools](#getpools) - Get pooled budget settings and capacity
* [updatePools](#updatepools) - Update pooled budget modes, dedicated rankings, and default alerts

## getPools

Retrieve pooled-budget configuration, 100-pool cap usage, configured IdP group modes and dedicated priority rankings, pooled departments, and workspace-wide POOLED_BUDGET_DEFAULT alert thresholds. Requires admin.usage.limits:read and permission to read workspace billing; pooled budgets must be enabled for the workspace.


### Example Usage

<!-- UsageSnippet language="typescript" operationID="platform-admin-usage-pools-get" method="get" path="/api/admin/usage/pools" -->
```typescript
import { Glean } from "@gleanwork/api-client";

const glean = new Glean({
  apiToken: process.env["GLEAN_API_TOKEN"] ?? "",
});

async function run() {
  const result = await glean.admin.usage.getPools();

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { GleanCore } from "@gleanwork/api-client/core.js";
import { adminUsageGetPools } from "@gleanwork/api-client/funcs/adminUsageGetPools.js";

// Use `GleanCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const glean = new GleanCore({
  apiToken: process.env["GLEAN_API_TOKEN"] ?? "",
});

async function run() {
  const res = await adminUsageGetPools(glean);
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("adminUsageGetPools failed:", res.error);
  }
}

run();
```

### React hooks and utilities

This method can be used in React components through the following hooks and
associated utilities.

> Check out [this guide][hook-guide] for information about each of the utilities
> below and how to get started using React hooks.

[hook-guide]: ../../../REACT_QUERY.md

```tsx
import {
  // Query hooks for fetching data.
  useAdminUsageGetPools,
  useAdminUsageGetPoolsSuspense,

  // Utility for prefetching data during server-side rendering and in React
  // Server Components that will be immediately available to client components
  // using the hooks.
  prefetchAdminUsageGetPools,
  
  // Utility to invalidate the query cache for this query in response to
  // mutations and other user actions.
  invalidateAllAdminUsageGetPools,
} from "@gleanwork/api-client/react-query/adminUsageGetPools.js";
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[components.PlatformUsagePoolsResponse](../../models/components/platformusagepoolsresponse.md)\>**

### Errors

| Error Type                        | Status Code                       | Content Type                      |
| --------------------------------- | --------------------------------- | --------------------------------- |
| errors.PlatformProblemDetailError | 400, 401, 403, 404, 408, 429      | application/problem+json          |
| errors.PlatformProblemDetailError | 500, 503                          | application/problem+json          |
| errors.GleanError                 | 4XX, 5XX                          | \*/\*                             |

## updatePools

Update pooled IdP group modes (VISIBILITY_ONLY, STANDARD, or DEDICATED), dedicated pool priority ordering, and workspace-wide POOLED_BUDGET_DEFAULT notification thresholds. When both idp_group_updates and dedicated_rankings are supplied, mode updates are applied before priority ranking updates. Adding STANDARD or DEDICATED IdP groups beyond the 100-pool cap returns 409 Conflict. Requires admin.usage.limits:write and permission to edit workspace billing; pooled budgets must be enabled for the workspace.


### Example Usage

<!-- UsageSnippet language="typescript" operationID="platform-admin-usage-pools-update" method="patch" path="/api/admin/usage/pools" -->
```typescript
import { Glean } from "@gleanwork/api-client";

const glean = new Glean({
  apiToken: process.env["GLEAN_API_TOKEN"] ?? "",
});

async function run() {
  const result = await glean.admin.usage.updatePools({
    idp_group_updates: [
      {
        idp_group_id: "g1.T0tUQTplbmdpbmVlcmluZw",
        mode: "DEDICATED",
      },
    ],
    dedicated_rankings: [
      "g1.T0tUQTplbmdpbmVlcmluZw",
    ],
    pooled_budget_default_actions: [
      {
        type: "NOTIFY",
        at_percent: 80,
      },
    ],
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { GleanCore } from "@gleanwork/api-client/core.js";
import { adminUsageUpdatePools } from "@gleanwork/api-client/funcs/adminUsageUpdatePools.js";

// Use `GleanCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const glean = new GleanCore({
  apiToken: process.env["GLEAN_API_TOKEN"] ?? "",
});

async function run() {
  const res = await adminUsageUpdatePools(glean, {
    idp_group_updates: [
      {
        idp_group_id: "g1.T0tUQTplbmdpbmVlcmluZw",
        mode: "DEDICATED",
      },
    ],
    dedicated_rankings: [
      "g1.T0tUQTplbmdpbmVlcmluZw",
    ],
    pooled_budget_default_actions: [
      {
        type: "NOTIFY",
        at_percent: 80,
      },
    ],
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("adminUsageUpdatePools failed:", res.error);
  }
}

run();
```

### React hooks and utilities

This method can be used in React components through the following hooks and
associated utilities.

> Check out [this guide][hook-guide] for information about each of the utilities
> below and how to get started using React hooks.

[hook-guide]: ../../../REACT_QUERY.md

```tsx
import {
  // Mutation hook for triggering the API call.
  useAdminUsageUpdatePoolsMutation
} from "@gleanwork/api-client/react-query/adminUsageUpdatePools.js";
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [components.PlatformUpdateUsagePoolsRequestUnion](../../models/components/platformupdateusagepoolsrequestunion.md)                                                             | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[components.PlatformUsagePoolsResponse](../../models/components/platformusagepoolsresponse.md)\>**

### Errors

| Error Type                             | Status Code                            | Content Type                           |
| -------------------------------------- | -------------------------------------- | -------------------------------------- |
| errors.PlatformProblemDetailError      | 400, 401, 403, 404, 408, 409, 413, 429 | application/problem+json               |
| errors.PlatformProblemDetailError      | 500, 503                               | application/problem+json               |
| errors.GleanError                      | 4XX, 5XX                               | \*/\*                                  |