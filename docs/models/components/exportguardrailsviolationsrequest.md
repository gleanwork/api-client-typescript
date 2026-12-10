# ExportGuardrailsViolationsRequest

Request body to initiate a guardrails violations export. Uses the same filter criteria as the guardrails violations list. Omit filters to export all violations.


## Example Usage

```typescript
import { ExportGuardrailsViolationsRequest } from "@gleanwork/api-client/models/components";

let value: ExportGuardrailsViolationsRequest = {
  fileName: "example.file",
};
```

## Fields

| Field                                                                                                                                                                    | Type                                                                                                                                                                     | Required                                                                                                                                                                 | Description                                                                                                                                                              |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `filters`                                                                                                                                                                | [components.AgentGuardrailsViolationFilters](../../models/components/agentguardrailsviolationfilters.md)                                                                 | :heavy_minus_sign:                                                                                                                                                       | Filter criteria for guardrails violations. Each category accepts a list of string IDs. Unknown filter fields are rejected with HTTP 400.<br/>                            |
| `fileName`                                                                                                                                                               | *string*                                                                                                                                                                 | :heavy_check_mark:                                                                                                                                                       | Name for the export, without the `.jsonl` extension. Stored as-is; the `.jsonl` extension is appended only to the download file name at download time.<br/>              |
| `includeFields`                                                                                                                                                          | *string*[]                                                                                                                                                               | :heavy_minus_sign:                                                                                                                                                       | Names of fields to write to each NDJSON row. Omit to export every available field; pass an explicit list to narrow the output. An empty list is rejected with HTTP 400.<br/> |