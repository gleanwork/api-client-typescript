# PlatformUsageDepartmentPool

A department with at least one configured pooled budget rule.

## Example Usage

```typescript
import { PlatformUsageDepartmentPool } from "@gleanwork/api-client/models/components";

let value: PlatformUsageDepartmentPool = {
  department_id: "<id>",
};
```

## Fields

| Field                                                                                                                                 | Type                                                                                                                                  | Required                                                                                                                              | Description                                                                                                                           |
| ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------- |
| `departmentId`                                                                                                                        | *string*                                                                                                                              | :heavy_check_mark:                                                                                                                    | Opaque department ID. The users and departments APIs return the same ID for the same department. A renamed department gets a new ID.<br/> |