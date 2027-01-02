# GetIssuesForAStoryArcResponseBody

Success

## Example Usage

```typescript
import { GetIssuesForAStoryArcResponseBody } from "@versedbcom/sdk/models/operations";

let value: GetIssuesForAStoryArcResponseBody = {
  data: [
    {
      id: 1,
      issueNumber: "<value>",
      releaseDate: "<value>",
      imageUrl: "https://aware-hippodrome.org/",
      coverNsfw: false,
      series: {
        id: 1,
        name: "<value>",
        startYear: 965231,
      },
      issueOrder: 897870,
      isPrologue: true,
      isEpilogue: false,
      isTieIn: true,
    },
  ],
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
};
```

## Fields

| Field                                                                                                | Type                                                                                                 | Required                                                                                             | Description                                                                                          |
| ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------- |
| `data`                                                                                               | [operations.GetIssuesForAStoryArcData](../../models/operations/get-issues-for-a-story-arc-data.md)[] | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `links`                                                                                              | [operations.GetIssuesForAStoryArcLinks](../../models/operations/get-issues-for-a-story-arc-links.md) | :heavy_check_mark:                                                                                   | N/A                                                                                                  |
| `meta`                                                                                               | [operations.GetIssuesForAStoryArcMeta](../../models/operations/get-issues-for-a-story-arc-meta.md)   | :heavy_check_mark:                                                                                   | N/A                                                                                                  |