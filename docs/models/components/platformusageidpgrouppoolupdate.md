# PlatformUsageIdpGroupPoolUpdate

Desired pooled-budget mode for an IdP group.

## Example Usage

```typescript
import { PlatformUsageIdpGroupPoolUpdate } from "@gleanwork/api-client/models/components";

let value: PlatformUsageIdpGroupPoolUpdate = {
  idp_group_id: "<id>",
  mode: "STANDARD",
};
```

## Fields

| Field                                                                                                                                                                                                                     | Type                                                                                                                                                                                                                      | Required                                                                                                                                                                                                                  | Description                                                                                                                                                                                                               |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `idpGroupId`                                                                                                                                                                                                              | *string*                                                                                                                                                                                                                  | :heavy_check_mark:                                                                                                                                                                                                        | Opaque IdP group ID. The same group always gets the same ID. Callers must not parse or build it.<br/>                                                                                                                     |
| `mode`                                                                                                                                                                                                                    | [components.PlatformUsagePoolMode](../../models/components/platformusagepoolmode.md)                                                                                                                                      | :heavy_check_mark:                                                                                                                                                                                                        | Pooled-budget mode of a configured IdP billing group. VISIBILITY_ONLY lists the group without enforcing a pooled limit or consuming a 100-pool cap slot. STANDARD and DEDICATED count toward the workspace 100-pool cap.<br/> |