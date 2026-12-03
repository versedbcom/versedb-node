# GetVariantDetailsResponse

## Example Usage

```typescript
import { GetVariantDetailsResponse } from "@versedbcom/sdk/models/operations";

let value: GetVariantDetailsResponse = {
  headers: {
    "key": [],
  },
  result: {
    data: {
      id: 901,
      issueId: 5432,
      variantName: "Cover B",
      coverUrl: "https://...-cover_lg.webp",
      images: {
        thumb: "https://...-thumb.webp",
        coverSm: "https://...-cover_sm.webp",
        coverMd: "https://...-cover_md.webp",
        coverLg: "https://...-cover_lg.webp",
      },
      variantType: "standard",
      ratio: "1:25",
      price: "4.99",
      currencyCode: "USD",
      formattedPrice: "$4.99",
      ean: "75960609999300111",
      releaseDate: "2025-04-09",
      printRun: 3000,
      coverLetter: "B",
      shops: [
        {
          id: 12,
          name: "Third Eye Comics",
          slug: "third-eye-comics",
        },
      ],
      upc: "75960620863700211",
      isbn: "9781534399921",
      sku: "SAGA-1-B",
      lunarCode: "0525IM0001",
      universalCode: "UC12345",
      diamondCode: "MAY250001",
      printing: 2,
      comicEvents: [
        {
          id: 7,
          name: "San Diego Comic-Con",
          slug: "sdcc",
          type: "exclusive",
          label: "San Diego Comic-Con exclusive",
          printRun: 500,
          notes: "Limited to 500 copies",
        },
      ],
      creators: [],
      variantNameI18n: {
        "ja": {
          value: "講談社",
          source: "madb",
          reading: "こうだんしゃ",
        },
      },
    },
  },
};
```

## Fields

| Field                                                                                                    | Type                                                                                                     | Required                                                                                                 | Description                                                                                              |
| -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                | Record<string, *string*[]>                                                                               | :heavy_check_mark:                                                                                       | N/A                                                                                                      |
| `result`                                                                                                 | [operations.GetVariantDetailsResponseBody](../../models/operations/get-variant-details-response-body.md) | :heavy_check_mark:                                                                                       | N/A                                                                                                      |