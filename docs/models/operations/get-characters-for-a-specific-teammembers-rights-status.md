# GetCharactersForASpecificTeammembersRightsStatus

Who holds the character's rights when its publisher doesn't: the creator, a licensor, or no one (the public domain). Null when the publisher owns it.

## Example Usage

```typescript
import { GetCharactersForASpecificTeammembersRightsStatus } from "@versedbcom/sdk/models/operations";

let value: GetCharactersForASpecificTeammembersRightsStatus = "creator_owned";

// Open enum: unrecognized values are captured as Unrecognized<string>
```

## Values

```typescript
"company_licensed" | "creator_owned" | "public_domain" | Unrecognized<string>
```