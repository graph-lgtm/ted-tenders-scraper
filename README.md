# EU Tenders Scraper (TED public procurement)

This Actor searches Tenders Electronic Daily (TED), the EU's public procurement journal, through its official v3 search API. It is a TED tenders API in a ready-to-run form: filter by keywords, CPV codes, buyer country, notice type and publication date, or paste a TED expert query, and get one flat record per notice.

It suits bid teams, tender aggregators, consultancies and researchers who need EU public procurement data without parsing TED's XML. Each record carries buyer and contact email, country, CPV codes, title and description in your language, estimated value, submission deadline, award value and winner on award notices, links to the TED page, PDF, documents and submission portal, and a `scrapedAt` timestamp. No login or API key is needed.

**Where it runs:** [https://apify.com/graphphd/ted-tenders-scraper](https://apify.com/graphphd/ted-tenders-scraper) on the Apify platform. **Price:** $1 per 1,000 notices, plus $0.001 per run; the same on every Apify plan, and the free plan's monthly credit is enough for a first run. You pay for rows saved to the dataset, nothing else.

**Availability (December 2026):** the Store page opens in mid-January 2027, because Apify lets a new account publish five Actors per month and the first five went ahead of this one. Until then the Actor runs by invitation: [open an issue](https://github.com/graph-lgtm/ted-tenders-scraper/issues/new) with the email of your Apify account and I will share the Actor with you. The examples below work unchanged once you have access.

This repository holds ready-to-run examples for calling the Actor from Python, Node.js, curl and a schedule, plus example inputs and a redacted sample of the output. The Actor's own documentation (every field, FAQ, limits) is on the Store page.

## Quick start

1. Create a free Apify account and copy the API token from **Settings → API & Integrations**.
2. Put the token in the `APIFY_TOKEN` environment variable.
3. Run one of the examples. Each one reads [`input.example.json`](input.example.json), starts the Actor, waits for it to finish and prints the first rows.

**Python**

```bash
pip install apify-client
python examples/run.py
```

**Node.js**

```bash
cd examples && npm install
node run.mjs
```

**curl** (one call that runs the Actor and returns the dataset as CSV):

```bash
bash examples/run.sh
```

No code: open the [Store page](https://apify.com/graphphd/ted-tenders-scraper), paste the same input into the form and press **Start**. The results appear under **Storage → Dataset**, downloadable as JSON, CSV or Excel.

## Example input

```json
{
  "keywords": [
    "software"
  ],
  "countries": [
    "DEU",
    "FRA",
    "IRL"
  ],
  "noticeTypes": [
    "cn-standard"
  ],
  "publishedFrom": "2026-12-01",
  "language": "en",
  "maxResults": 100
}
```

### Input fields

| Field | Type | Default | What it does |
|---|---|---|---|
| `keywords` | list | prefilled: `["software"]` | Any of these words or phrases anywhere in the notice, e.g. cloud, "software development", cybersecurity. |
| `cpvCodes` | list |  | Common Procurement Vocabulary codes, e.g. 72000000 (IT services), 48000000 (software), 79000000 (business services). |
| `countries` | list | prefilled: `["DEU", "FRA"]` | DEU, FRA, POL, NLD, ESP, ITA, SWE, UKR... |
| `noticeTypes` | list | prefilled: `["cn-standard"]` | Contract notices, award notices, prior information notices and other TED forms; leave empty for all. |
| `publishedFrom` | string |  | Default: last 7 days. |
| `publishedTo` | string |  | Only notices published on or before this date (YYYY-MM-DD). |
| `defaultDaysBack` | integer | `7` | When no dates are given, look back this many days from today. |
| `onlyOpen` | boolean | `false` | Keep only tenders whose submission deadline has not passed. |
| `expertQuery` | string |  | TED expert search syntax, e.g. (FT ~ ("cloud")) AND buyer-country IN (DEU) AND publication-date >= 20260101 SORT BY publication-date DESC |
| `sortBy` | choice | `"publication-date DESC"` | Order of results. |
| `language` | string | `"en"` | Two-letter code for titles and descriptions (falls back to the notice's own language). |
| `scope` | choice | `"ALL"` | Which notices to search: all, only active ones or only the latest versions. |
| `maxResults` | integer | `500` | Stop after saving this many rows in total. You pay per row saved. |

`proxyConfiguration` (Apify Proxy settings) is also accepted; the Store page says when it helps.

## Output

One row per notice. Fields in the sample: `awardedValue`, `awardedValueCurrency`, `buyerCountry`, `buyerEmail`, `buyerLegalType`, `buyerMainActivity`, `buyerName`, `contractNature`, `cpvCodes`, `deadline`, `deadlineDateTime`, `description`, `dispatchDate`, `documentUrls`, `durationUnit`, `durationValue`, `estimatedValue`, `estimatedValueCurrency`, `formType`, `legalBasis`, `noticeIdentifier`, `noticeType`, `officialTitle`, `ojsIssue`, `pdfUrl`, `placeOfPerformanceCity`, `placeOfPerformanceCountry`, `placeOfPerformanceNuts`, `procedureType`, `publicationNumber`, `publishedAt`, `submissionUrls`, `textLanguage`, `title`, `url`, `winnerCountry`, `winnerName`, `xmlUrl`.

[`output.sample.json`](output.sample.json) holds a few real rows from a recent run, with personal fields blanked and long texts shortened.

## Run it on a schedule

In Apify Console open the Actor, choose **Schedules**, pick the interval and save the input. Add a webhook or an integration (Slack, email, Google Sheets, Make, Zapier, n8n) under **Integrations** to get the new rows where you work. The [Apify integrations docs](https://docs.apify.com/platform/integrations) list the options.

## Notes

- Source: the official TED (Tenders Electronic Daily) v3 search API. Use the data in line with the source's terms and the law that applies to you.
- Questions and problems: open an issue in this repository or use the **Issues** tab on the Store page.
- More Actors by the same author: [github.com/graph-lgtm](https://github.com/graph-lgtm) and [apify.com/graphphd](https://apify.com/graphphd).

## License

The examples in this repository are MIT licensed. The Actor itself runs on Apify and is not part of this repository.
