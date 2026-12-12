# SetPullListIssueCoversStanding

The series' standing cover choice (`updatePullListItem`'s `preferred_cover_type`).

## Example Usage

```typescript
import { SetPullListIssueCoversStanding } from "@versedbcom/sdk/models/operations";

let value: SetPullListIssueCoversStanding = "standard";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"standard" | "standard_and_regular" | "regular" | "per_issue" | Unrecognized<string>
```