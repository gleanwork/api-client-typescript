# PlatformUsagePoolNotifyAction

Workspace-wide pooled budget notification threshold.

## Example Usage

```typescript
import { PlatformUsagePoolNotifyAction } from "@gleanwork/api-client/models/components";

let value: PlatformUsagePoolNotifyAction = {
  type: "NOTIFY",
  at_percent: 1307.53,
};
```

## Fields

| Field                                                                                                        | Type                                                                                                         | Required                                                                                                     | Description                                                                                                  |
| ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------ |
| `type`                                                                                                       | [components.PlatformUsagePoolNotifyActionType](../../models/components/platformusagepoolnotifyactiontype.md) | :heavy_check_mark:                                                                                           | Notification action kind for workspace-wide pooled budget alerts.                                            |
| `atPercent`                                                                                                  | *number*                                                                                                     | :heavy_check_mark:                                                                                           | Integer usage percentage in (0, 100] that triggers admin alerts.                                             |