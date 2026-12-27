# MarketData

## Overview


Available only to VerseDB Developers plans ([see plans](https://developers.versedb.com/#plans)).

The aggregate market figures of an issue or a variant, as the issue page's Market tab shows them: estimated values, prices by grade, sale figures by variant, census counts and price history. Amounts are in USD. No individual sale or marketplace listing is returned.

### Available Operations

* [getIssueMarketData](#getissuemarketdata) - Get an issue's market data.
* [getVariantMarketData](#getvariantmarketdata) - Get a variant's market data.

## getIssueMarketData

Available only to VerseDB Developers plans ([see plans](https://developers.versedb.com/#plans)).

Returns the aggregate market figures the issue page's Market tab shows: the estimated value range with its trend and the sales behind it, prices by grade for the standard edition, the sale figures of each variant, the grading companies' census and the last year of price snapshots. Only aggregates: no individual sale or marketplace listing is returned. Amounts are in USD, rounded to the cent. A figure nothing prices is null, and a part with nothing in it is an empty list. An issue without market data returns `market_enabled: false` with `estimate` null and every list empty.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="getIssueMarketData" method="get" path="/api/v1/issues/{issue_id}/market" -->
```typescript
import { VerseDB } from "@versedbcom/sdk";

const verseDB = new VerseDB({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await verseDB.marketData.getIssueMarketData({
    issueId: 5432,
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { VerseDBCore } from "@versedbcom/sdk/core.js";
import { marketDataGetIssueMarketData } from "@versedbcom/sdk/funcs/market-data-get-issue-market-data.js";

// Use `VerseDBCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const verseDB = new VerseDBCore({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await marketDataGetIssueMarketData(verseDB, {
    issueId: 5432,
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("marketDataGetIssueMarketData failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetIssueMarketDataRequest](../../models/operations/get-issue-market-data-request.md)                                                                               | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GetIssueMarketDataResponse](../../models/operations/get-issue-market-data-response.md)\>**

### Errors

| Error Type                              | Status Code                             | Content Type                            |
| --------------------------------------- | --------------------------------------- | --------------------------------------- |
| errors.UnauthorizedErrorError           | 401                                     | application/json                        |
| errors.GetIssueMarketDataForbiddenError | 403                                     | application/json                        |
| errors.GetIssueMarketDataNotFoundError  | 404                                     | application/json                        |
| errors.TooManyRequestsError             | 429                                     | application/json                        |
| errors.VerseDbDefaultError              | 4XX, 5XX                                | \*/\*                                   |

## getVariantMarketData

Available only to VerseDB Developers plans ([see plans](https://developers.versedb.com/#plans)).

Returns one variant's aggregate market figures: its sale figures and prices by grade for its own sales. Only aggregates: no individual sale or marketplace listing is returned. Amounts are in USD, rounded to the cent. `values` is null for a variant with no sales, and `prices_by_grade` is empty when nothing prices it. The estimated value, census and price history belong to the issue: read them from the issue's market data with `issue_id`. A variant whose issue has no market data returns `market_enabled: false`.

### Example Usage

<!-- UsageSnippet language="typescript" operationID="getVariantMarketData" method="get" path="/api/v1/variants/{variant_id}/market" -->
```typescript
import { VerseDB } from "@versedbcom/sdk";

const verseDB = new VerseDB({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const result = await verseDB.marketData.getVariantMarketData({
    variantId: 991,
  });

  console.log(result);
}

run();
```

### Standalone function

The standalone function version of this method:

```typescript
import { VerseDBCore } from "@versedbcom/sdk/core.js";
import { marketDataGetVariantMarketData } from "@versedbcom/sdk/funcs/market-data-get-variant-market-data.js";

// Use `VerseDBCore` for best tree-shaking performance.
// You can create one instance of it to use across an application.
const verseDB = new VerseDBCore({
  token: "<YOUR_BEARER_TOKEN_HERE>",
});

async function run() {
  const res = await marketDataGetVariantMarketData(verseDB, {
    variantId: 991,
  });
  if (res.ok) {
    const { value: result } = res;
    console.log(result);
  } else {
    console.log("marketDataGetVariantMarketData failed:", res.error);
  }
}

run();
```

### Parameters

| Parameter                                                                                                                                                                      | Type                                                                                                                                                                           | Required                                                                                                                                                                       | Description                                                                                                                                                                    |
| ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `request`                                                                                                                                                                      | [operations.GetVariantMarketDataRequest](../../models/operations/get-variant-market-data-request.md)                                                                           | :heavy_check_mark:                                                                                                                                                             | The request object to use for the request.                                                                                                                                     |
| `options`                                                                                                                                                                      | RequestOptions                                                                                                                                                                 | :heavy_minus_sign:                                                                                                                                                             | Used to set various options for making HTTP requests.                                                                                                                          |
| `options.fetchOptions`                                                                                                                                                         | [RequestInit](https://developer.mozilla.org/en-US/docs/Web/API/Request/Request#options)                                                                                        | :heavy_minus_sign:                                                                                                                                                             | Options that are passed to the underlying HTTP request. This can be used to inject extra headers for examples. All `Request` options, except `method` and `body`, are allowed. |
| `options.retries`                                                                                                                                                              | [RetryConfig](../../lib/utils/retryconfig.md)                                                                                                                                  | :heavy_minus_sign:                                                                                                                                                             | Enables retrying HTTP requests under certain failure conditions.                                                                                                               |

### Response

**Promise\<[operations.GetVariantMarketDataResponse](../../models/operations/get-variant-market-data-response.md)\>**

### Errors

| Error Type                                | Status Code                               | Content Type                              |
| ----------------------------------------- | ----------------------------------------- | ----------------------------------------- |
| errors.UnauthorizedErrorError             | 401                                       | application/json                          |
| errors.GetVariantMarketDataForbiddenError | 403                                       | application/json                          |
| errors.GetVariantMarketDataNotFoundError  | 404                                       | application/json                          |
| errors.TooManyRequestsError               | 429                                       | application/json                          |
| errors.VerseDbDefaultError                | 4XX, 5XX                                  | \*/\*                                     |