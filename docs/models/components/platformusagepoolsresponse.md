# PlatformUsagePoolsResponse

Response envelope for pooled budget settings operations.

## Example Usage

```typescript
import { PlatformUsagePoolsResponse } from "@gleanwork/api-client/models/components";

let value: PlatformUsagePoolsResponse = {
  usage_pools: {
    grouping_mode: "DEPARTMENT",
    capacity: {
      used_count: 670291,
      max_count: 567750,
    },
    idp_groups: [
      {
        idp_group_id: "<id>",
        mode: "VISIBILITY_ONLY",
      },
    ],
    departments: [],
  },
  request_id: "<id>",
};
```

## Fields

| Field                                                                                          | Type                                                                                           | Required                                                                                       | Description                                                                                    |
| ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------- |
| `usagePools`                                                                                   | [components.PlatformUsagePoolsResource](../../models/components/platformusagepoolsresource.md) | :heavy_check_mark:                                                                             | Pooled budget settings, capacity, and default alert thresholds.                                |
| `requestId`                                                                                    | *string*                                                                                       | :heavy_check_mark:                                                                             | Server-assigned request identifier.                                                            |