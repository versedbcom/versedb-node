# GetPullListIssueCoversStanding

The series' standing cover choice (`updatePullListItem`'s `preferred_cover_type`).

## Example Usage

```typescript
import { GetPullListIssueCoversStanding } from "@versedbcom/sdk/models/operations";

let value: GetPullListIssueCoversStanding = "standard";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"standard" | "standard_and_regular" | "regular" | "per_issue" | Unrecognized<string>
```