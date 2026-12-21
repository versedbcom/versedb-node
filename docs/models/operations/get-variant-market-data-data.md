# GetVariantMarketDataData

## Example Usage

```typescript
import { GetVariantMarketDataData } from "@versedbcom/sdk/models/operations";

let value: GetVariantMarketDataData = {
  issueId: 5432,
  variantId: 991,
  marketEnabled: true,
  currency: "USD",
  values: {
    lastSalePrice: 20,
    lastSaleCurrency: "USD",
    lastSaleDate: "2026-10-01",
    avg30d: 19.5,
    avg60d: 21,
    avg1y: 22.4,
    salesCount: 12,
  },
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
};
```

## Fields

| Field                                                                                                                 | Type                                                                                                                  | Required                                                                                                              | Description                                                                                                           | Example                                                                                                               |
| --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| `issueId`                                                                                                             | *number*                                                                                                              | :heavy_check_mark:                                                                                                    | N/A                                                                                                                   | 5432                                                                                                                  |
| `variantId`                                                                                                           | *number*                                                                                                              | :heavy_check_mark:                                                                                                    | N/A                                                                                                                   | 991                                                                                                                   |
| `marketEnabled`                                                                                                       | *boolean*                                                                                                             | :heavy_check_mark:                                                                                                    | Whether the variant's issue has market data. When false, its sale figures are null and its prices by grade are empty. | true                                                                                                                  |
| `currency`                                                                                                            | [operations.GetVariantMarketDataCurrency](../../models/operations/get-variant-market-data-currency.md)                | :heavy_check_mark:                                                                                                    | The currency every computed amount is in.                                                                             | USD                                                                                                                   |
| `values`                                                                                                              | [operations.Values](../../models/operations/values.md)                                                                | :heavy_check_mark:                                                                                                    | The variant's sale figures; null when it has no sales.                                                                |                                                                                                                       |
| `pricesByGrade`                                                                                                       | [operations.GetVariantMarketDataPricesByGrade](../../models/operations/get-variant-market-data-prices-by-grade.md)[]  | :heavy_check_mark:                                                                                                    | Prices by grade for the variant's own sales: raw, each raw condition band, then the slabs.                            |                                                                                                                       |