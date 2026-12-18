# PlatformUsagePoolsResource

Pooled budget settings, capacity, and default alert thresholds.

## Example Usage

```typescript
import { PlatformUsagePoolsResource } from "@gleanwork/api-client/models/components";

let value: PlatformUsagePoolsResource = {
  grouping_mode: "DEPARTMENT",
  capacity: {
    used_count: 670291,
    max_count: 567750,
  },
  idp_groups: [],
  departments: [],
};
```

## Fields

| Field                                                                                                                                                                           | Type                                                                                                                                                                            | Required                                                                                                                                                                        | Description                                                                                                                                                                     |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `groupingMode`                                                                                                                                                                  | [components.PlatformUsagePoolGroupingMode](../../models/components/platformusagepoolgroupingmode.md)                                                                            | :heavy_check_mark:                                                                                                                                                              | Active workspace user-grouping mode for pooled budgets.                                                                                                                         |
| `capacity`                                                                                                                                                                      | [components.PlatformUsagePoolCapacity](../../models/components/platformusagepoolcapacity.md)                                                                                    | :heavy_check_mark:                                                                                                                                                              | Shared-pool capacity usage against the workspace cap.                                                                                                                           |
| `idpGroups`                                                                                                                                                                     | [components.PlatformUsageIdpGroupPool](../../models/components/platformusageidpgrouppool.md)[]                                                                                  | :heavy_check_mark:                                                                                                                                                              | Configured IdP billing groups for the workspace permission-groups datasource when grouping_mode is IDP_GROUP; empty otherwise. DEDICATED groups appear in priority rank order.<br/> |
| `departments`                                                                                                                                                                   | [components.PlatformUsageDepartmentPool](../../models/components/platformusagedepartmentpool.md)[]                                                                              | :heavy_check_mark:                                                                                                                                                              | Departments with pooled budget rules when grouping_mode is DEPARTMENT; empty otherwise.<br/>                                                                                    |
| `pooledBudgetDefaultActions`                                                                                                                                                    | [components.PlatformUsagePoolNotifyAction](../../models/components/platformusagepoolnotifyaction.md)[]                                                                          | :heavy_minus_sign:                                                                                                                                                              | Workspace-wide POOLED_BUDGET_DEFAULT notification thresholds applied to pooled budgets, sorted ascending by at_percent.<br/>                                                    |