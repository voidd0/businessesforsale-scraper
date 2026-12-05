# BusinessesForSale Scraper: export to CSV or JSON with Python, Node.js or curl

BusinessesForSale scraper for businesses and franchises for sale in 27 countries and worldwide: asking price, revenue and profit as numbers, currency, place, tags, New or Updated and the link. Pick countries, sectors, over 400 categories, features and places, or paste search URLs.

This repository has ready scripts for the [BusinessesForSale Scraper: Businesses and Franchises for Sale](https://apify.com/v0iddo/businessesforsale-scraper) Actor on Apify. The Actor does the
fetching, paging and cleaning; the scripts here run it with your input and save the results as a CSV or JSON file.

## Quick start

1. Create an Apify account and copy your API token from
   [Console > Settings > Integrations](https://console.apify.com/settings/integrations).
2. Install the client and run the script with the example input:

```bash
pip install "apify-client>=2"
export APIFY_TOKEN=your_token
python run.py input.json -o results.csv --max-items 50
```

Edit `input.json` for your own run. You can also run the Actor in the browser on its
[Apify page](https://apify.com/v0iddo/businessesforsale-scraper), schedule it there, and connect its output to Google Sheets, Slack, Zapier or Make.

## Input

The example input (`input.json`):

```json
{
  "countries": [
    "uk"
  ],
  "categories": [
    "Coffee Shops"
  ],
  "maxItems": 20
}
```

| Field | Type | What it does |
| --- | --- | --- |
| `countries` | array | BusinessesForSale country sites to search. |
| `sectors` | array | Optional BusinessesForSale sectors. |
| `categories` | array | Optional narrower categories as BusinessesForSale names them, such as Coffee Shops, Pubs, Dental Practices, Car Washes or Amazon Stores, or their slug from a... |
| `features` | array | Optional. Only listings the site files under the feature, such as Freehold, Relocatable or Owner Financed, in each sector and category. |
| `locations` | array | Optional regions, states or cities as BusinessesForSale names them, such as London, Scotland, Florida, Ontario or Dubai. |
| `minAskingPrice` | integer | Optional, in the listing's own currency. |
| `maxAskingPrice` | integer | Optional, in the listing's own currency. |
| `minRevenue` | integer | Optional: turnover or revenue as the listing gives it. |
| `maxRevenue` | integer | Optional. 0 or empty: no limit. |
| `minProfit` | integer | Optional: net profit (UK and most sites) or cash flow (US and All countries). |
| `maxProfit` | integer | Optional. 0 or empty: no limit. |
| `requireAmounts` | array | Optional. Leave out listings whose amount says On request, Undisclosed or Not applicable. |
| `includeFranchises` | boolean | The search lists franchisors' offers for a place between the businesses (franchise fee, investment). |
| `includeVaultTeasers` | boolean | Anonymised larger deals the site lists among the results, with a revenue band and no asking price. |
| `searchUrls` | array | BusinessesForSale search pages copied from your browser, for example https://uk.businessesforsale.com/uk/search/restaurants-for-sale-in-london . |
| `maxItems` | integer | The run stops after this many result rows. |
| `onlyNew` | boolean | Skip rows that an earlier run with the same input, or with the same State key, already returned, so a scheduled run gives each new row once, with isNew true... |
| `stateKey` | string | Optional, with Only new results: a name for the list of rows already returned. |

## Output

One row per result. A real row from a run of the example input (more in
[`examples/sample-output.json`](examples/sample-output.json)):

```json
{
  "listingId": "a4030198",
  "listingType": "business",
  "title": "Cafe For Sale in Exeter",
  "url": "https://uk.businessesforsale.com/uk/cafe-for-sale-in-exeter.aspx",
  "location": "Exeter, Devon, UK",
  "country": "United Kingdom",
  "askingPrice": "£28,000",
  "askingPriceMin": 28000,
  "askingPriceMax": 28000,
  "revenue": "£50K - £100K",
  "revenueMin": 50000,
  "revenueMax": 100000,
  "profit": "Under £50K",
  "profitType": "Net Profit",
  "profitMin": null,
  "profitMax": 50000,
  "currency": "GBP",
  "franchiseFee": null,
  "totalInvestment": null,
  "totalInvestmentMin": null,
  "totalInvestmentMax": null,
  "minimumInvestment": null,
  "financials": {
    "Asking Price": "£28,000",
    "Turnover": "£50K - £100K",
    "Net Profit": "Under £50K"
  },
  "listingStatus": "New",
  "highValue": false,
  "tags": [
    "Leasehold",
    "Quick Sale"
  ],
  "listedBy": "seller",
  "description": "CAFÉ FOR SALE – EXETER. Pedestrianised location just off the High Street. A trading café, ready for a quick handover. All fixtures, fittings and equipment are included, so a new owner can pick up the...",
  "imageUrl": "https://uk.businessesforsale.com/uploadsstatic/a4030198mediumthumbnail.jpg?wrPU7P1kGyuEqqWi9cbE5g==",
  "searchUrl": "https://uk.businessesforsale.com/uk/search/coffee-shops-for-sale",
  "searchCountry": "uk",
  "searchCategory": "Coffee Shops",
  "searchLocation": null,
  "scrapedAt": "2026-12-05T02:41:12Z",
  "isNew": null,
  "firstSeenAt": null
}
```

Fields: `listingId`, `listingType`, `title`, `url`, `location`, `country`, `askingPrice`, `askingPriceMin`, `askingPriceMax`, `revenue`, `revenueMin`, `revenueMax`, `profit`, `profitType`, `profitMin`, `profitMax`, `currency`, `franchiseFee`, `totalInvestment`, `totalInvestmentMin`, `totalInvestmentMax`, `minimumInvestment`, `financials`, `listingStatus`, `highValue`, `tags`, `listedBy`, `description`, `imageUrl`, `searchUrl`, `searchCountry`, `searchCategory`, `searchLocation`, `scrapedAt`, `isNew`, `firstSeenAt`.

## Node.js

```javascript
import { ApifyClient } from 'apify-client';

const client = new ApifyClient({ token: process.env.APIFY_TOKEN });
const run = await client.actor('v0iddo/businessesforsale-scraper').call({"countries": ["uk"], "categories": ["Coffee Shops"], "maxItems": 20});
const { items } = await client.dataset(run.defaultDatasetId).listItems();
```

Full example: [`examples/node/run.mjs`](examples/node/run.mjs).

## Any language: one HTTP request

```bash
curl -X POST "https://api.apify.com/v2/acts/v0iddo~businessesforsale-scraper/run-sync-get-dataset-items" \
  -H "Authorization: Bearer $APIFY_TOKEN" -H 'Content-Type: application/json' \
  -d '{"countries": ["uk"], "categories": ["Coffee Shops"], "maxItems": 20}'
```

The response is the JSON array of results.

## Cost

The Actor is paid per result: **$0.72 per 1,000 results**, nothing per run. `maxItems` caps the rows, and so the cost, of one run. A new Apify account gets $5 of platform credit every month.

## License

MIT for the code in this repository. Made by [vøiddo](https://voiddo.com/?src=gh).
