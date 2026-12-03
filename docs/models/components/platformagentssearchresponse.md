# PlatformAgentsSearchResponse

## Example Usage

```typescript
import { PlatformAgentsSearchResponse } from "@gleanwork/api-client/models/components";

let value: PlatformAgentsSearchResponse = {
  agents: [],
  has_more: false,
  request_id: "<id>",
};
```

## Fields

| Field                                                                   | Type                                                                    | Required                                                                | Description                                                             |
| ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- | ----------------------------------------------------------------------- |
| `agents`                                                                | [components.PlatformAgent](../../models/components/platformagent.md)[]  | :heavy_check_mark:                                                      | Agents on this page that match the search request.                      |
| `hasMore`                                                               | *boolean*                                                               | :heavy_check_mark:                                                      | Whether more matching agents are available after this page.             |
| `nextCursor`                                                            | *string*                                                                | :heavy_minus_sign:                                                      | Opaque cursor for the next page; null or absent when has_more is false. |
| `requestId`                                                             | *string*                                                                | :heavy_check_mark:                                                      | Platform-generated request ID for support correlation.                  |