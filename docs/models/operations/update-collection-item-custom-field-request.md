# UpdateCollectionItemCustomFieldRequest

## Example Usage

```typescript
import { UpdateCollectionItemCustomFieldRequest } from "@versedbcom/sdk/models/operations";

let value: UpdateCollectionItemCustomFieldRequest = {
  id: 12,
  value: "Sent",
};
```

## Fields

| Field                                                                                                                                                        | Type                                                                                                                                                         | Required                                                                                                                                                     | Description                                                                                                                                                  | Example                                                                                                                                                      |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `id`                                                                                                                                                         | *number*                                                                                                                                                     | :heavy_check_mark:                                                                                                                                           | The field's ID, from `GET /user/collection-fields`.                                                                                                          | 12                                                                                                                                                           |
| `value`                                                                                                                                                      | *operations.UpdateCollectionItemValueRequest*                                                                                                                | :heavy_check_mark:                                                                                                                                           | The value, or null to clear it. A choice takes its ID, or its name whatever the capitals, as text; an archived choice is taken only where the copy holds it. | Sent                                                                                                                                                         |