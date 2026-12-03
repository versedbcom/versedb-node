# GetVariantMarketDataResponse

## Example Usage

```typescript
import { GetVariantMarketDataResponse } from "@versedbcom/sdk/models/operations";

let value: GetVariantMarketDataResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    data: {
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
    },
  },
};
```

## Fields

| Field                                                                                                           | Type                                                                                                            | Required                                                                                                        | Description                                                                                                     |
| --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                       | Record<string, *string*[]>                                                                                      | :heavy_check_mark:                                                                                              | N/A                                                                                                             |
| `result`                                                                                                        | [operations.GetVariantMarketDataResponseBody](../../models/operations/get-variant-market-data-response-body.md) | :heavy_check_mark:                                                                                              | N/A                                                                                                             |