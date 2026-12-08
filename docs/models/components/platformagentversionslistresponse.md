# PlatformAgentVersionsListResponse

One page of saved versions of an agent.

## Example Usage

```typescript
import { PlatformAgentVersionsListResponse } from "@gleanwork/api-client/models/components";

let value: PlatformAgentVersionsListResponse = {
  results: [
    {
      version_id: "<id>",
      display_name: "Kimberly_Hoppe11",
      created_at: new Date("2025-06-27T22:58:44.313Z"),
    },
  ],
  has_more: false,
  request_id: "<id>",
};
```

## Fields

| Field                                                                                | Type                                                                                 | Required                                                                             | Description                                                                          |
| ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------ |
| `results`                                                                            | [components.PlatformAgentVersion](../../models/components/platformagentversion.md)[] | :heavy_check_mark:                                                                   | Versions of the agent, newest first.                                                 |
| `hasMore`                                                                            | *boolean*                                                                            | :heavy_check_mark:                                                                   | Whether more versions are available after this page.                                 |
| `nextCursor`                                                                         | *string*                                                                             | :heavy_minus_sign:                                                                   | Opaque cursor for the next page; null or absent when has_more is false.              |
| `requestId`                                                                          | *string*                                                                             | :heavy_check_mark:                                                                   | Platform-generated request ID for support correlation.                               |