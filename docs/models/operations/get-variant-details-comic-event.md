# GetVariantDetailsComicEvent

## Example Usage

```typescript
import { GetVariantDetailsComicEvent } from "@versedbcom/sdk/models/operations";

let value: GetVariantDetailsComicEvent = {
  id: 7,
  name: "San Diego Comic-Con",
  slug: "sdcc",
  type: "exclusive",
  label: "San Diego Comic-Con exclusive",
  printRun: 500,
  notes: "Limited to 500 copies",
};
```

## Fields

| Field                                                                             | Type                                                                              | Required                                                                          | Description                                                                       | Example                                                                           |
| --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `id`                                                                              | *number*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               | 7                                                                                 |
| `name`                                                                            | *string*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               | San Diego Comic-Con                                                               |
| `slug`                                                                            | *string*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               | sdcc                                                                              |
| `type`                                                                            | *string*                                                                          | :heavy_check_mark:                                                                | exclusive, featured, debut, signing_edition, limited_edition, promotion or other. | exclusive                                                                         |
| `label`                                                                           | *string*                                                                          | :heavy_check_mark:                                                                | The convention and the type in English.                                           | San Diego Comic-Con exclusive                                                     |
| `printRun`                                                                        | *number*                                                                          | :heavy_check_mark:                                                                | This cover's print run.                                                           | 500                                                                               |
| `notes`                                                                           | *string*                                                                          | :heavy_check_mark:                                                                | N/A                                                                               | Limited to 500 copies                                                             |