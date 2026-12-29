# ListCollectionFieldsResponse

## Example Usage

```typescript
import { ListCollectionFieldsResponse } from "@versedbcom/sdk/models/operations";

let value: ListCollectionFieldsResponse = {
  headers: {
    "key": [
      "<value 1>",
    ],
  },
  result: {
    data: [
      {
        id: 12,
        name: "Submission Status",
        type: "choice",
        position: 1,
        choices: [],
      },
    ],
  },
};
```

## Fields

| Field                                                                                                          | Type                                                                                                           | Required                                                                                                       | Description                                                                                                    |
| -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------- |
| `headers`                                                                                                      | Record<string, *string*[]>                                                                                     | :heavy_check_mark:                                                                                             | N/A                                                                                                            |
| `result`                                                                                                       | [operations.ListCollectionFieldsResponseBody](../../models/operations/list-collection-fields-response-body.md) | :heavy_check_mark:                                                                                             | N/A                                                                                                            |