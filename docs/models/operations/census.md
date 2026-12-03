# Census

## Example Usage

```typescript
import { Census } from "@versedbcom/sdk/models/operations";

let value: Census = {
  company: "cgc",
  totalGraded: 1500,
  updatedAt: "2026-10-01",
  grades: [
    {
      grade: 9.8,
      population: 400,
    },
  ],
};
```

## Fields

| Field                                                  | Type                                                   | Required                                               | Description                                            | Example                                                |
| ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ | ------------------------------------------------------ |
| `company`                                              | *string*                                               | :heavy_check_mark:                                     | The grading company's code.                            | cgc                                                    |
| `totalGraded`                                          | *number*                                               | :heavy_check_mark:                                     | N/A                                                    | 1500                                                   |
| `updatedAt`                                            | *string*                                               | :heavy_check_mark:                                     | The day the census was read.                           | 2026-10-01                                             |
| `grades`                                               | [operations.Grade](../../models/operations/grade.md)[] | :heavy_check_mark:                                     | The population at each grade, highest grade first.     |                                                        |