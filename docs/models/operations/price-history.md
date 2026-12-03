# PriceHistory

## Example Usage

```typescript
import { PriceHistory } from "@versedbcom/sdk/models/operations";

let value: PriceHistory = {
  date: "2026-01-05",
  avgPrice: 40.5,
  salesCount: 3,
  gradeType: "raw",
  gradeValue: null,
};
```

## Fields

| Field                                              | Type                                               | Required                                           | Description                                        | Example                                            |
| -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- | -------------------------------------------------- |
| `date`                                             | *string*                                           | :heavy_check_mark:                                 | The snapshot's day.                                | 2026-01-05                                         |
| `avgPrice`                                         | *number*                                           | :heavy_check_mark:                                 | The average sale price, in USD.                    | 40.5                                               |
| `salesCount`                                       | *number*                                           | :heavy_check_mark:                                 | N/A                                                | 3                                                  |
| `gradeType`                                        | *string*                                           | :heavy_check_mark:                                 | `raw`, or the grading company the snapshot prices. | raw                                                |
| `gradeValue`                                       | *number*                                           | :heavy_check_mark:                                 | The grade a graded snapshot prices; null for raw.  | null                                               |