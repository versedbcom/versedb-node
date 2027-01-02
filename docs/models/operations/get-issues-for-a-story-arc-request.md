# GetIssuesForAStoryArcRequest

## Example Usage

```typescript
import { GetIssuesForAStoryArcRequest } from "@versedbcom/sdk/models/operations";

let value: GetIssuesForAStoryArcRequest = {
  storyArcId: 16,
  limit: 20,
  page: 1,
};
```

## Fields

| Field                                                 | Type                                                  | Required                                              | Description                                           | Example                                               |
| ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- | ----------------------------------------------------- |
| `storyArcId`                                          | *number*                                              | :heavy_check_mark:                                    | The story arc ID.                                     | 16                                                    |
| `limit`                                               | *number*                                              | :heavy_minus_sign:                                    | Issues per page (default 20, maximum 50).             | 20                                                    |
| `page`                                                | *number*                                              | :heavy_minus_sign:                                    | Page number; meta.last_page says where the list ends. | 1                                                     |