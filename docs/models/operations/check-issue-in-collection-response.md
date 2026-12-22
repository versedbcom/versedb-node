# CheckIssueInCollectionResponse

## Example Usage

```typescript
import { CheckIssueInCollectionResponse } from "@versedbcom/sdk/models/operations";

let value: CheckIssueInCollectionResponse = {
  headers: {
    "key": [],
    "key1": [
      "<value 1>",
      "<value 2>",
      "<value 3>",
    ],
  },
  result: {
    inCollection: true,
    inDigitalCollection: true,
    isUnreleased: true,
    copiesCount: 1,
    digitalCopiesCount: 0,
    copies: [
      {
        id: 1001,
        variantId: 789,
        coverKind: "catalog",
        variantLabel: "Cover B",
        condition: "NM",
        graded: true,
        gradeScore: "9.8",
        gradingCompany: "CGC",
        isSigned: true,
        signedBy: "Stan Lee",
        isCgcSs: true,
        format: "single",
        storageLocation: "Long box 3",
        purchasedAt: "2024-01-15T00:00:00+00:00",
        notes: "First print",
        createdAt: "2024-01-15T10:30:00+00:00",
        updatedAt: "2024-01-15T10:30:00+00:00",
      },
    ],
    data: null,
  },
};
```

## Fields

| Field                                                                                                               | Type                                                                                                                | Required                                                                                                            | Description                                                                                                         |
| ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                           | Record<string, *string*[]>                                                                                          | :heavy_check_mark:                                                                                                  | N/A                                                                                                                 |
| `result`                                                                                                            | [operations.CheckIssueInCollectionResponseBody](../../models/operations/check-issue-in-collection-response-body.md) | :heavy_check_mark:                                                                                                  | N/A                                                                                                                 |