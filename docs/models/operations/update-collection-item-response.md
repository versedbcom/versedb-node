# UpdateCollectionItemResponse

## Example Usage

```typescript
import { UpdateCollectionItemResponse } from "@versedbcom/sdk/models/operations";

let value: UpdateCollectionItemResponse = {
  headers: {
    "key": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    data: {
      id: 1001,
      userId: 42,
      collectableType: "Issue",
      collectableId: 5432,
      variantId: 789,
      variant: {
        id: 789,
        name: "Cover B",
        type: "cover_variant",
        coverUrl: "https://...-cover_md.webp",
        coverUrlLg: "https://...-cover_lg.webp",
        ratio: "1:25",
        printing: 1,
        isNsfw: false,
      },
      coverKind: "catalog",
      condition: "NM",
      purchasedAt: "2024-01-15T00:00:00.000000Z",
      notes: "First print",
      format: "single",
      storageLocation: "Long box 3",
      belongsTo: "Alex",
      pricePaid: "3.99",
      isVariant: false,
      variantDescription: "Cover B",
      variantType: "cover",
      graded: null,
      gradeScore: "9.8",
      gradingCompany: "CGC",
      gradingNumber: "1234567001",
      labelType: "universal",
      pageQuality: "white",
      graderNotes: "Light spine stress",
      purchaseSource: "lcs",
      comicShopId: 17,
      comicShop: {
        id: 17,
        name: "Comic Corner",
        slug: "comic-corner",
        city: "Portland",
        stateProvince: "OR",
      },
      acquisitionMethod: "purchased",
      purchaseStore: "Comic Corner",
      customLabel: "Keys",
      baggedAt: "2024-01-15T00:00:00.000000Z",
      personalRating: 4.5,
      tags: [
        "keys",
      ],
      loan: {
        id: 3,
        loanedTo: "Sam",
        loanedAt: "2024-01-15",
        dueAt: "2024-02-15",
        isOverdue: false,
        daysUntilDue: 12,
      },
      isSigned: true,
      signedBy: "Stan Lee",
      signatureWitness: "CGC",
      signatureAuthenticated: false,
      isCgcSs: false,
      printNumber: "1",
      estimatedValue: "125.00",
      valueLastUpdated: "2024-01-15T00:00:00.000000Z",
      status: "owned",
      forSale: false,
      forTrade: true,
      soldAt: "2024-01-15T00:00:00.000000Z",
      priceSold: "150.00",
      coverScanUrl: "https://...-cover_md.webp",
      coverScanUrlLg: "https://...-cover_lg.webp",
      coverScanUploadedAt: "2024-01-15T10:30:00.000000Z",
      createdAt: "2024-01-15T10:30:00.000000Z",
      updatedAt: "2024-01-15T10:30:00.000000Z",
      collectable: null,
      customFields: [
        {
          id: 12,
          name: "Submission Status",
          type: "choice",
          value: "Sent",
          choiceId: "c_8f3k2m1q",
        },
      ],
    },
  },
};
```

## Fields

| Field                                                                                                          | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                      | Record<string, *string*[]>                                                                                     | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `result`                                                                                                       | [operations.UpdateCollectionItemResponseBody](../../models/operations/update-collection-item-response-body.md) | :heavy_check_mark:                                                                                             | N/A                                                                                                            |