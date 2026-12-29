# ListCollectionFieldsResponseBody

Success

## Example Usage

```typescript
import { ListCollectionFieldsResponseBody } from "@versedbcom/sdk/models/operations";

let value: ListCollectionFieldsResponseBody = {
  data: [
    {
      id: 12,
      name: "Submission Status",
      type: "choice",
      position: 1,
      choices: [],
    },
  ],
};
```

## Fields

| Field                                                                                           | Type                                                                                            | Required                                                                                        | Description                                                                                     |
| ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| `data`                                                                                          | [operations.ListCollectionFieldsData](../../models/operations/list-collection-fields-data.md)[] | :heavy_check_mark:                                                                              | N/A                                                                                             |