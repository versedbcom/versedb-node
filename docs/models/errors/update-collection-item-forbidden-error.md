# UpdateCollectionItemForbiddenError

The token holds neither write:collection nor write:lists, or `custom_fields` sets a value and the user has no PRO (`pro_required`).

## Example Usage

```typescript
import { UpdateCollectionItemForbiddenError } from "@versedbcom/sdk/models/errors";

// No examples available for this model
```

## Fields

| Field                                                                               | Type                                                                                | Required                                                                            | Description                                                                         | Example                                                                             |
| ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------- |
| `message`                                                                           | *string*                                                                            | :heavy_check_mark:                                                                  | N/A                                                                                 | Insufficient token scope.                                                           |
| `error`                                                                             | *string*                                                                            | :heavy_minus_sign:                                                                  | `pro_required` when the write needs PRO; left out when the token lacks the ability. | pro_required                                                                        |