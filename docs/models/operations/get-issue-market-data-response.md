# GetIssueMarketDataResponse

## Example Usage

```typescript
import { GetIssueMarketDataResponse } from "@versedbcom/sdk/models/operations";

let value: GetIssueMarketDataResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
    ],
  },
  result: {
    data: {
      issueId: 5432,
      marketEnabled: true,
      currency: "USD",
      estimate: {
        low: 30,
        mid: 42.1,
        high: 55.5,
        trendPercent: 4.25,
        trust: {
          salesCount: 1234,
          windowDays: 90,
          mostRecentSaleDate: "2026-10-30",
        },
      },
      pricesByGrade: [],
      valuesByVariant: [],
      census: [
        {
          company: "cgc",
          totalGraded: 1500,
          updatedAt: "2026-10-01",
          grades: [
            {
              grade: 9.8,
              population: 400,
            },
          ],
        },
      ],
      priceHistory: [],
    },
  },
};
```

## Fields

| Field                                                                                                       | Type                                                                                                        | Required                                                                                                    | Description                                                                                                 |
| ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                   | Record<string, *string*[]>                                                                                  | :heavy_check_mark:                                                                                          | N/A                                                                                                         |
| `result`                                                                                                    | [operations.GetIssueMarketDataResponseBody](../../models/operations/get-issue-market-data-response-body.md) | :heavy_check_mark:                                                                                          | N/A                                                                                                         |