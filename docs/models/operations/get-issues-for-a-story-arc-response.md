# GetIssuesForAStoryArcResponse

## Example Usage

```typescript
import { GetIssuesForAStoryArcResponse } from "@versedbcom/sdk/models/operations";

let value: GetIssuesForAStoryArcResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
    "key1": [
      "<value 1>",
    ],
  },
  result: {
    data: [],
    links: {
      first: "<value>",
      last: "<value>",
      prev: "<value>",
      next: "<value>",
    },
    meta: {
      currentPage: 1,
      from: 1,
      lastPage: 25,
      links: [],
      path: "/mnt",
      perPage: 20,
      to: 20,
      total: 500,
      hasReadingOrder: true,
      orderedCount: 310928,
    },
  },
};
```

## Fields

| Field                                                                                                               | Type                                                                                                                | Required                                                                                                            | Description                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                           | Record<string, *string*[]>                                                                                          | :heavy_check_mark:                                                                                                  | N/A                                                                                                                 |
| `result`                                                                                                            | [operations.GetIssuesForAStoryArcResponseBody](../../models/operations/get-issues-for-a-story-arc-response-body.md) | :heavy_check_mark:                                                                                                  | N/A                                                                                                                 |