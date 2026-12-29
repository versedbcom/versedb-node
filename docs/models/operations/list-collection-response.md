# ListCollectionResponse

## Example Usage

```typescript
import { ListCollectionResponse } from "@versedbcom/sdk/models/operations";

let value: ListCollectionResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
  },
  result: {
    data: [
      {
        id: 1001,
        userId: 42,
        collectableType: "Issue",
        collectableId: 5432,
        variantId: null,
        variant: {
          id: 789,
          name: "Cover B",
          type: "cover_variant",
          coverUrl: "https://...-cover_md.webp",
          coverUrlLg: "https://...-cover_lg.webp",
          ratio: "1:25",
          printing: 1,
          isNsfw: true,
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
        graded: true,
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
        personalRating: "4.5",
        tags: [
          "keys",
        ],
        loan: null,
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
        forTrade: null,
        soldAt: "2024-01-15T00:00:00.000000Z",
        priceSold: "150.00",
        coverScanUrl: "https://...-cover_md.webp",
        coverScanUrlLg: "https://...-cover_lg.webp",
        coverScanUploadedAt: "2024-01-15T10:30:00.000000Z",
        createdAt: "2024-01-15T10:30:00.000000Z",
        updatedAt: "2024-01-15T10:30:00.000000Z",
        collectable: {
          id: 5432,
          slug: "amazing-spider-man-1",
          seriesId: 123,
          issueNumber: "1",
          name: "The Chameleon Strikes!",
          coverDate: "2018-09-01",
          releaseDate: "2018-07-11",
          focDate: "2018-06-18",
          isUnreleased: true,
          coverUrl: "https://...-cover_lg.webp",
          images: {
            thumb: "https://...-thumb.webp",
            coverSm: "https://...-cover_sm.webp",
            coverMd: "https://...-cover_md.webp",
            coverLg: "https://...-cover_lg.webp",
          },
          isReprint: true,
          isDigital: false,
          contentRatingLabel: "Teen",
          minAge: 13,
          isNsfw: true,
          averageRating: 4.5,
          nameI18n: {
            "ja": {
              value: "講談社",
              source: "madb",
              reading: "こうだんしゃ",
            },
          },
          series: {
            id: 123,
            name: "The Amazing Spider-Man",
            slug: "the-amazing-spider-man-2018",
            startYear: 2018,
            endYear: 2022,
            volumeNumber: 5,
            publicationType: "regular_series",
            format: "Standard",
            cachedIssuesCount: 93,
            coverUrl: "https://...-cover_lg.webp",
            images: {
              coverSm: "https://...-cover_sm.webp",
              coverMd: "https://...-cover_md.webp",
              coverLg: "https://...-cover_lg.webp",
            },
            publisherName: "Marvel",
          },
          keyIssueReasons: [],
        },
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
    ],
    links: {
      first: "<value>",
      last: "<value>",
      prev: "<value>",
      next: null,
    },
    meta: {
      currentPage: 1,
      from: 1,
      lastPage: 25,
      links: [
        {
          url: "https://regular-gripper.net/",
          label: "<value>",
          active: false,
        },
      ],
      path: "/etc/namedb",
      perPage: 20,
      to: 20,
      total: 500,
    },
  },
};
```

## Fields

| Field                                                                                             | Type                                                                                              | Required                                                                                          | Description                                                                                       |
| ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------- |
| `headers`                                                                                         | Record<string, *string*[]>                                                                        | :heavy_check_mark:                                                                                | N/A                                                                                               |
| `result`                                                                                          | [operations.ListCollectionResponseBody](../../models/operations/list-collection-response-body.md) | :heavy_check_mark:                                                                                | N/A                                                                                               |