# PlatformUpdateUsagePoolsRequestUnion

Partial update for pooled budget settings. Supply at least one of idp_group_updates, dedicated_rankings, or pooled_budget_default_actions.



## Supported Types

### `components.PlatformUpdateUsagePoolsRequest1`

```typescript
const value: components.PlatformUpdateUsagePoolsRequest1 = {
  idp_group_updates: [],
};
```

### `components.PlatformUpdateUsagePoolsRequest2`

```typescript
const value: components.PlatformUpdateUsagePoolsRequest2 = {
  dedicated_rankings: [
    "<value 1>",
  ],
};
```

### `components.PlatformUpdateUsagePoolsRequest3`

```typescript
const value: components.PlatformUpdateUsagePoolsRequest3 = {
  pooled_budget_default_actions: [
    {
      type: "NOTIFY",
      at_percent: 3108.13,
    },
  ],
};
```

