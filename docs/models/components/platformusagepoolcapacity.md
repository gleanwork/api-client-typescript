# PlatformUsagePoolCapacity

Shared-pool capacity usage against the workspace cap.

## Example Usage

```typescript
import { PlatformUsagePoolCapacity } from "@gleanwork/api-client/models/components";

let value: PlatformUsagePoolCapacity = {
  used_count: 396137,
  max_count: 450079,
};
```

## Fields

| Field                                                                                                                                                                  | Type                                                                                                                                                                   | Required                                                                                                                                                               | Description                                                                                                                                                            |
| ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `usedCount`                                                                                                                                                            | *number*                                                                                                                                                               | :heavy_check_mark:                                                                                                                                                     | Number of pools currently counting toward the workspace cap (STANDARD and DEDICATED IdP groups in IDP_GROUP mode, or distinct pooled departments in DEPARTMENT mode).<br/> |
| `maxCount`                                                                                                                                                             | *number*                                                                                                                                                               | :heavy_check_mark:                                                                                                                                                     | Maximum number of shared pools allowed for new pool creation (100).                                                                                                    |