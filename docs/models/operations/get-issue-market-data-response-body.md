# GetIssueMarketDataResponseBody

Success

## Example Usage

```typescript
import { GetIssueMarketDataResponseBody } from "@versedbcom/sdk/models/operations";

let value: GetIssueMarketDataResponseBody = {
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
};
```

## Fields

| Field                                                                                      | Type                                                                                       | Required                                                                                   | Description                                                                                |
| ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------ |
| `data`                                                                                     | [operations.GetIssueMarketDataData](../../models/operations/get-issue-market-data-data.md) | :heavy_check_mark:                                                                         | N/A                                                                                        |