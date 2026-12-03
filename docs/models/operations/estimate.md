# Estimate

The estimated value range; null when the issue has no estimate.

## Example Usage

```typescript
import { Estimate } from "@versedbcom/sdk/models/operations";

let value: Estimate = {
  low: 30,
  mid: 42.1,
  high: 55.5,
  trendPercent: 4.25,
  trust: {
    salesCount: 1234,
    windowDays: 90,
    mostRecentSaleDate: "2026-10-30",
  },
};
```

## Fields

| Field                                                      | Type                                                       | Required                                                   | Description                                                | Example                                                    |
| ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- | ---------------------------------------------------------- |
| `low`                                                      | *number*                                                   | :heavy_check_mark:                                         | The low estimate.                                          | 30                                                         |
| `mid`                                                      | *number*                                                   | :heavy_check_mark:                                         | The middle estimate.                                       | 42.1                                                       |
| `high`                                                     | *number*                                                   | :heavy_check_mark:                                         | The high estimate.                                         | 55.5                                                       |
| `trendPercent`                                             | *number*                                                   | :heavy_check_mark:                                         | The newest price snapshot's trend, in percent.             | 4.25                                                       |
| `trust`                                                    | [operations.Trust](../../models/operations/trust.md)       | :heavy_check_mark:                                         | The sales behind the estimate; null until a sale backs it. |                                                            |