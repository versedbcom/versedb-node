# ValuesByVariant

## Example Usage

```typescript
import { ValuesByVariant } from "@versedbcom/sdk/models/operations";

let value: ValuesByVariant = {
  variantId: 991,
  lastSalePrice: 20,
  lastSaleCurrency: "USD",
  lastSaleDate: "2026-10-01",
  avg30d: 19.5,
  avg60d: 21,
  avg1y: 22.4,
  salesCount: 12,
};
```

## Fields

| Field                                                                        | Type                                                                         | Required                                                                     | Description                                                                  | Example                                                                      |
| ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| `variantId`                                                                  | *number*                                                                     | :heavy_check_mark:                                                           | The variant; null for the standard edition (the sales that name no variant). | 991                                                                          |
| `lastSalePrice`                                                              | *number*                                                                     | :heavy_check_mark:                                                           | The most recent sale price.                                                  | 20                                                                           |
| `lastSaleCurrency`                                                           | *string*                                                                     | :heavy_check_mark:                                                           | The most recent sale's currency; null when there is no last sale price.      | USD                                                                          |
| `lastSaleDate`                                                               | *string*                                                                     | :heavy_check_mark:                                                           | The day of the most recent sale.                                             | 2026-10-01                                                                   |
| `avg30d`                                                                     | *number*                                                                     | :heavy_check_mark:                                                           | Average sale price over the last 30 days.                                    | 19.5                                                                         |
| `avg60d`                                                                     | *number*                                                                     | :heavy_check_mark:                                                           | Average sale price over the last 60 days.                                    | 21                                                                           |
| `avg1y`                                                                      | *number*                                                                     | :heavy_check_mark:                                                           | Average sale price over the last year.                                       | 22.4                                                                         |
| `salesCount`                                                                 | *number*                                                                     | :heavy_check_mark:                                                           | The sales behind these figures.                                              | 12                                                                           |