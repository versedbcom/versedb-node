# LookupByDistributorCodeMatch

## Example Usage

```typescript
import { LookupByDistributorCodeMatch } from "@versedbcom/sdk/models/operations";

let value: LookupByDistributorCodeMatch = {
  issueId: 5432,
  seriesName: "Amazing Spider-Man",
  seriesId: 123,
  issueNumber: "1",
  coverUrl: "https://...",
  isNsfw: false,
  isDigital: false,
  variantName: "<value>",
  suggestedVariantId: null,
  variants: [
    {
      variantId: 789,
      variantName: "Cover B",
      coverUrl: "https://...",
      isNsfw: false,
      upc: "75960608936700121",
      lunarCode: "0518MA0102",
      universalCode: "DC10251017",
      diamondCode: "MAY180902",
    },
  ],
  publisherName: "Marvel",
  releaseDate: "1990-04-01",
  startYear: 1963,
};
```

## Fields

| Field                                                                                                                   | Type                                                                                                                    | Required                                                                                                                | Description                                                                                                             | Example                                                                                                                 |
| ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------- |
| `issueId`                                                                                                               | *number*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     | 5432                                                                                                                    |
| `seriesName`                                                                                                            | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     | Amazing Spider-Man                                                                                                      |
| `seriesId`                                                                                                              | *number*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     | 123                                                                                                                     |
| `issueNumber`                                                                                                           | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     | 1                                                                                                                       |
| `coverUrl`                                                                                                              | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     | https://...                                                                                                             |
| `isNsfw`                                                                                                                | *boolean*                                                                                                               | :heavy_check_mark:                                                                                                      | The issue's own cover is flagged NSFW.                                                                                  | false                                                                                                                   |
| `isDigital`                                                                                                             | *boolean*                                                                                                               | :heavy_check_mark:                                                                                                      | Sold only digitally, with no print edition.                                                                             | false                                                                                                                   |
| `variantName`                                                                                                           | *any*                                                                                                                   | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |                                                                                                                         |
| `suggestedVariantId`                                                                                                    | *number*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     | null                                                                                                                    |
| `variants`                                                                                                              | [operations.LookupByDistributorCodeMatchVariant](../../models/operations/lookup-by-distributor-code-match-variant.md)[] | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     |                                                                                                                         |
| `publisherName`                                                                                                         | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     | Marvel                                                                                                                  |
| `releaseDate`                                                                                                           | *string*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     | 1990-04-01                                                                                                              |
| `startYear`                                                                                                             | *number*                                                                                                                | :heavy_check_mark:                                                                                                      | N/A                                                                                                                     | 1963                                                                                                                    |