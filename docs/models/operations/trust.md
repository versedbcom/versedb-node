# Trust

The sales behind the estimate; null until a sale backs it.

## Example Usage

```typescript
import { Trust } from "@versedbcom/sdk/models/operations";

let value: Trust = {
  salesCount: 1234,
  windowDays: 90,
  mostRecentSaleDate: "2026-10-30",
};
```

## Fields

| Field                                  | Type                                   | Required                               | Description                            | Example                                |
| -------------------------------------- | -------------------------------------- | -------------------------------------- | -------------------------------------- | -------------------------------------- |
| `salesCount`                           | *number*                               | :heavy_check_mark:                     | The sales behind the estimate.         | 1234                                   |
| `windowDays`                           | *number*                               | :heavy_check_mark:                     | The days of sales the estimate covers. | 90                                     |
| `mostRecentSaleDate`                   | *string*                               | :heavy_check_mark:                     | The day of the most recent sale.       | 2026-10-30                             |