# GetIssueMarketDataData

## Example Usage

```typescript
import { GetIssueMarketDataData } from "@versedbcom/sdk/models/operations";

let value: GetIssueMarketDataData = {
  issueId: 5432,
  marketEnabled: true,
  currency: "USD",
  estimate: null,
  pricesByGrade: [
    {
      kind: "raw",
      company: "cgc",
      grade: 9.8,
      band: "nm",
      gradeMin: 9,
      gradeMax: 10,
      censusPopulation: 400,
      fmv: 40,
      fmv30d: 41.5,
      trendPercent: 2.5,
      lastSalePrice: 38,
      lastSaleCurrency: "USD",
      lastSaleDate: "2026-10-30",
      avg30d: 39.2,
      avg60d: 40.1,
      avg1y: 37.8,
    },
  ],
  valuesByVariant: [],
  census: [],
  priceHistory: [
    {
      date: "2026-01-05",
      avgPrice: 40.5,
      salesCount: 3,
      gradeType: "raw",
      gradeValue: null,
    },
  ],
};
```

## Fields

| Field                                                                                                            | Type                                                                                                             | Required                                                                                                         | Description                                                                                                      | Example                                                                                                          |
| ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------- |
| `issueId`                                                                                                        | *number*                                                                                                         | :heavy_check_mark:                                                                                               | N/A                                                                                                              | 5432                                                                                                             |
| `marketEnabled`                                                                                                  | *boolean*                                                                                                        | :heavy_check_mark:                                                                                               | Whether the issue has market data. When false, `estimate` is null and every list is empty.                       | true                                                                                                             |
| `currency`                                                                                                       | [operations.GetIssueMarketDataCurrency](../../models/operations/get-issue-market-data-currency.md)               | :heavy_check_mark:                                                                                               | The currency every computed amount is in.                                                                        | USD                                                                                                              |
| `estimate`                                                                                                       | [operations.Estimate](../../models/operations/estimate.md)                                                       | :heavy_check_mark:                                                                                               | The estimated value range; null when the issue has no estimate.                                                  |                                                                                                                  |
| `pricesByGrade`                                                                                                  | [operations.GetIssueMarketDataPricesByGrade](../../models/operations/get-issue-market-data-prices-by-grade.md)[] | :heavy_check_mark:                                                                                               | Prices by grade for the standard edition: raw, each raw condition band, then the slabs.                          |                                                                                                                  |
| `valuesByVariant`                                                                                                | [operations.ValuesByVariant](../../models/operations/values-by-variant.md)[]                                     | :heavy_check_mark:                                                                                               | The sale figures of each edition with sales; empty when the issue has one edition.                               |                                                                                                                  |
| `census`                                                                                                         | [operations.Census](../../models/operations/census.md)[]                                                         | :heavy_check_mark:                                                                                               | The grading companies' census counts.                                                                            |                                                                                                                  |
| `priceHistory`                                                                                                   | [operations.PriceHistory](../../models/operations/price-history.md)[]                                            | :heavy_check_mark:                                                                                               | The last year of price snapshots, oldest first; empty when the issue has no price history.                       |                                                                                                                  |