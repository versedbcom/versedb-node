# GetVariantMarketDataKind

`raw`: every ungraded sale. `raw_band`: the ungraded sales in one condition band. `slab`: one grading company at one grade.

## Example Usage

```typescript
import { GetVariantMarketDataKind } from "@versedbcom/sdk/models/operations";

let value: GetVariantMarketDataKind = "raw";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"raw" | "raw_band" | "slab" | Unrecognized<string>
```