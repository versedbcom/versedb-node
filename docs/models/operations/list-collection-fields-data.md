# ListCollectionFieldsData

## Example Usage

```typescript
import { ListCollectionFieldsData } from "@versedbcom/sdk/models/operations";

let value: ListCollectionFieldsData = {
  id: 12,
  name: "Submission Status",
  type: "choice",
  position: 1,
  choices: [
    {
      id: "c_8f3k2m1q",
      name: "Sent",
      archived: false,
    },
  ],
};
```

## Fields

| Field                                                                                                                    | Type                                                                                                                     | Required                                                                                                                 | Description                                                                                                              | Example                                                                                                                  |
| ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| `id`                                                                                                                     | *number*                                                                                                                 | :heavy_check_mark:                                                                                                       | N/A                                                                                                                      | 12                                                                                                                       |
| `name`                                                                                                                   | *string*                                                                                                                 | :heavy_check_mark:                                                                                                       | N/A                                                                                                                      | Submission Status                                                                                                        |
| `type`                                                                                                                   | *string*                                                                                                                 | :heavy_check_mark:                                                                                                       | `text`, `long_text`, `number`, `date`, `boolean` or `choice`. More may be added: skip a field whose type you don't know. | choice                                                                                                                   |
| `position`                                                                                                               | *number*                                                                                                                 | :heavy_check_mark:                                                                                                       | The field's place in the user's order, from 1.                                                                           | 1                                                                                                                        |
| `choices`                                                                                                                | [operations.Choice](../../models/operations/choice.md)[]                                                                 | :heavy_check_mark:                                                                                                       | The choices of a `choice` field; null for every other type.                                                              |                                                                                                                          |