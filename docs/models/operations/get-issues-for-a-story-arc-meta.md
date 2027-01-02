# GetIssuesForAStoryArcMeta

## Example Usage

```typescript
import { GetIssuesForAStoryArcMeta } from "@versedbcom/sdk/models/operations";

let value: GetIssuesForAStoryArcMeta = {
  currentPage: 1,
  from: 1,
  lastPage: 25,
  links: [
    {
      url: "https://sandy-other.info",
      label: "<value>",
      active: false,
    },
  ],
  path: "/usr/bin",
  perPage: 20,
  to: 20,
  total: 500,
  hasReadingOrder: true,
  orderedCount: 817121,
};
```

## Fields

| Field                                                                                                | Type                                                                                                 | Required                                                                                             | Description                                                                                          | Example                                                                                              |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `currentPage`                                                                                        | *number*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  | 1                                                                                                    |
| `from`                                                                                               | *number*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  | 1                                                                                                    |
| `lastPage`                                                                                           | *number*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  | 25                                                                                                   |
| `links`                                                                                              | [operations.GetIssuesForAStoryArcLink](../../models/operations/get-issues-for-a-story-arc-link.md)[] | :heavy_check_mark:                                                                                   | N/A                                                                                                  |                                                                                                      |
| `path`                                                                                               | *string*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  |                                                                                                      |
| `perPage`                                                                                            | *number*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  | 20                                                                                                   |
| `to`                                                                                                 | *number*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  | 20                                                                                                   |
| `total`                                                                                              | *number*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  | 500                                                                                                  |
| `hasReadingOrder`                                                                                    | *boolean*                                                                                            | :heavy_check_mark:                                                                                   | N/A                                                                                                  |                                                                                                      |
| `orderedCount`                                                                                       | *number*                                                                                             | :heavy_check_mark:                                                                                   | N/A                                                                                                  |                                                                                                      |