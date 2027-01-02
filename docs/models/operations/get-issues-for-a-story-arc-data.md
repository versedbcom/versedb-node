# GetIssuesForAStoryArcData

## Example Usage

```typescript
import { GetIssuesForAStoryArcData } from "@versedbcom/sdk/models/operations";

let value: GetIssuesForAStoryArcData = {
  id: 1,
  issueNumber: "<value>",
  releaseDate: "<value>",
  imageUrl: "https://accomplished-vista.net",
  coverNsfw: false,
  series: {
    id: 1,
    name: "<value>",
    startYear: 965231,
  },
  issueOrder: null,
  isPrologue: true,
  isEpilogue: false,
  isTieIn: true,
};
```

## Fields

| Field                                                                                                  | Type                                                                                                   | Required                                                                                               | Description                                                                                            | Example                                                                                                |
| ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------ |
| `id`                                                                                                   | *number*                                                                                               | :heavy_check_mark:                                                                                     | N/A                                                                                                    | 1                                                                                                      |
| `issueNumber`                                                                                          | *string*                                                                                               | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |
| `releaseDate`                                                                                          | *string*                                                                                               | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |
| `imageUrl`                                                                                             | *string*                                                                                               | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |
| `coverNsfw`                                                                                            | *boolean*                                                                                              | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |
| `series`                                                                                               | [operations.GetIssuesForAStoryArcSeries](../../models/operations/get-issues-for-a-story-arc-series.md) | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |
| `issueOrder`                                                                                           | *number*                                                                                               | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |
| `isPrologue`                                                                                           | *boolean*                                                                                              | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |
| `isEpilogue`                                                                                           | *boolean*                                                                                              | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |
| `isTieIn`                                                                                              | *boolean*                                                                                              | :heavy_check_mark:                                                                                     | N/A                                                                                                    |                                                                                                        |