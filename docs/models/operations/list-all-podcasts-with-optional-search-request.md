# ListAllPodcastsWithOptionalSearchRequest

## Example Usage

```typescript
import { ListAllPodcastsWithOptionalSearchRequest } from "@versedbcom/sdk/models/operations";

let value: ListAllPodcastsWithOptionalSearchRequest = {
  q: "comic",
  type: "youtube",
  language: "en",
  category: [
    "Reviews",
  ],
  sort: "latest_episodes",
  limit: 20,
  page: 1,
};
```

## Fields

| Field                                                                                                     | Type                                                                                                      | Required                                                                                                  | Description                                                                                               | Example                                                                                                   |
| --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------- |
| `q`                                                                                                       | *string*                                                                                                  | :heavy_minus_sign:                                                                                        | Search by podcast name.                                                                                   | comic                                                                                                     |
| `type`                                                                                                    | *string*                                                                                                  | :heavy_minus_sign:                                                                                        | Filter by type (podcast or youtube). Separate several with commas (podcast,youtube) to match any of them. | youtube                                                                                                   |
| `language`                                                                                                | *string*                                                                                                  | :heavy_minus_sign:                                                                                        | Filter by language code (e.g., en, ja, fr). Separate several with commas (en,ja) to match any of them.    | en                                                                                                        |
| `category`                                                                                                | *string*[]                                                                                                | :heavy_minus_sign:                                                                                        | Filter by category name; a podcast matching any of them is returned.                                      | [<br/>"Reviews"<br/>]                                                                                     |
| `sort`                                                                                                    | *string*                                                                                                  | :heavy_minus_sign:                                                                                        | Order: name (default), latest_episodes, newest, popular (most followers) or updated (recently synced).    | latest_episodes                                                                                           |
| `limit`                                                                                                   | *number*                                                                                                  | :heavy_minus_sign:                                                                                        | Number of results per page (max 50).                                                                      | 20                                                                                                        |
| `page`                                                                                                    | *number*                                                                                                  | :heavy_minus_sign:                                                                                        | Page number; meta.last_page says where the list ends.                                                     | 1                                                                                                         |