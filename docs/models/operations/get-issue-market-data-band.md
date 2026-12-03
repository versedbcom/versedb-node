# GetIssueMarketDataBand

The condition band on a `raw_band` row, near mint (`nm`) to poor (`pr`); null on the other rows.

## Example Usage

```typescript
import { GetIssueMarketDataBand } from "@versedbcom/sdk/models/operations";

let value: GetIssueMarketDataBand = "nm";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"nm" | "vf" | "fn" | "vg" | "gd" | "pr" | Unrecognized<string>
```