# Airbnb URL Scraper

Discover every Airbnb listing URL for a city, neighborhood or search — the cheapest way to enumerate stays before scraping full records. Returns listing id, URL and name. No browser, structured JSON.

**[Airbnb URL Scraper on Apify →](https://apify.com/blackfalcondata/airbnb-url-scraper?fpr=1h3gvi)**

---

## 🚀 How to use this actor

> ### 💚 $5 free Apify credits — every month
> No credit card required. No commitment. Cancel anytime.

### 👉 [Sign up free on Apify →](https://console.apify.com/sign-up?fpr=1h3gvi)

1. **Click sign up** — pick GitHub, Google, or email; takes ~30 seconds
2. **Open this actor** — input is pre-filled with a working example
3. **Click Start** — export results as JSON, CSV, or Excel

Your **$5 monthly platform credit** is enough to run this actor right away — and again every month — scraping typically several hundred to several thousand results per run, depending on your input.

## Key features

**Result cap** — Stop after N listings. Set to 0 for the full catalog.

**Export anywhere** — Download as JSON, CSV, or Excel. Stream via Apify API, webhooks, or integrations with Make, Zapier, Airbyte, Keboola.

**Structured data** — Every listing returns the same schema with consistent field naming. All fields always present — `null` when unavailable, never omitted.

---

## Use cases

**Data pipeline automation**
Integrate with your ETL pipeline to collect structured listings from the source on a schedule. Export to CSV, JSON, or directly to your database.

**Market research**
Monitor listings, track trends, and analyze market dynamics with structured, deduplicated data from the source.

**AI / LLM training data**
Structured JSON per listing is ready for RAG pipelines, embeddings, and agent workflows. Compact mode trims tokens for LLM context windows.

---

## Quick start

```json
{
  "searchLocations": [
    "New York, NY"
  ],
  "maxResults": 5
}
```

---

## Input parameters

| Parameter | Type | Default | Description |
|-----------|------|---------|-------------|
| `searchLocations` | array | — | One or more places: a city, a neighborhood, or "City, ST" (e.g. "New York, NY"). Each is searched independently. Leave empty if you only use Start URLs. |
| `startUrls` | array | — | Paste Airbnb room URLs (e.g. https://www.airbnb.com/rooms/12345678) or search-result URLs. Room URLs become URL rows directly; search URLs read their location from the URL and the filters below still apply. |
| `maxResults` | integer | `100` | Maximum listing URLs to return (0 = full coverage). Full coverage works even for very large cities. |
| `maxQueries` | integer | — | Optional hard ceiling on how much work full-coverage runs do. Leave empty for the default. Lower it to cap cost on very dense areas. |
| `priceMin` | integer | — | Only return URLs for listings at or above this nightly price. |
| `priceMax` | integer | — | Only return URLs for listings at or below this nightly price. |
| `roomTypes` | array | `[]` | Restrict to one or more room types. Leave empty for all. |
| `centerLat` | string | — | Optional radius filter — center latitude (decimal, e.g. 40.7128). Combine with Center Longitude + Radius to keep only listings within the radius. |
| `centerLng` | string | — | Radius filter — center longitude (decimal, e.g. -74.0060). |
| `radiusKm` | integer | — | Keep only listings within this many kilometres of the center point. |
| `excludeEmptyFields` | boolean | `false` | Drop null / empty-string fields from each URL record. |
| `telegramToken` | string | — | Telegram bot token (from @BotFather). Required for Telegram notifications. |
| `telegramChatId` | string | — | Telegram chat or channel ID where alerts are sent. |
| `discordWebhookUrl` | string | — | Discord incoming webhook URL. |
| `slackWebhookUrl` | string | — | Slack incoming webhook URL. |
| `whatsappPhoneNumberId` | string | — | WhatsApp Business phone number ID from Meta Business Manager. |
| `whatsappAccessToken` | string | — | Meta Cloud API access token with whatsapp_business_messaging scope. |
| `whatsappTo` | string | — | Recipient phone number in E.164 format (e.g. +14155551234). |
| `webhookUrl` | string | — | Universal escape hatch for n8n / Make / Zapier / custom HTTP backends. Receives a JSON POST per run. |
| `webhookHeaders` | object | — | Additional HTTP headers sent with the generic webhook POST. |
| `notificationLimit` | integer | `5` | Maximum number of records included in each notification message (1–20). |
| `notifyOnlyChanges` | boolean | `false` | When change tracking applies, only send notifications for new or updated records. |
| `appConnector` | string | — | Optional. Pick a connected app under Settings → API & Integrations to receive your results. A run-summary is written to the connected app; support is best-effort as Apify expands its connector catalog. |
| `mcpIssueTeam` | string | — | Only when the connected app is an issue tracker: the team (name or ID) the summary issue is created under, if that app requires one. |

---

## Output fields

Every listing returns the same 7-field schema. Missing values are `null` — never omitted.

- `listingId`
- `listingUrl`
- `name`
- `priceAmount`
- `sourceDomain`
- `scrapedAt`
- `contentHash`

---

## Sample output

One object per listing. Here is a real example from a production run:

```json
{
  "listingId": "airbnb.com:12345678",
  "listingUrl": "https://www.airbnb.com/rooms/12345678",
  "name": "Sunny 1BR loft near Central Park",
  "priceAmount": 168,
  "sourceDomain": "airbnb.com",
  "scrapedAt": "2026-06-22T10:00:00.000Z",
  "contentHash": "12345678"
}
```

**[Try Airbnb URL Scraper now — $5 free credit, no credit card →](https://apify.com/blackfalcondata/airbnb-url-scraper?fpr=1h3gvi)**

---

## Pricing

Pay only for what you extract. No subscription required — Apify's free $5 credit covers thousands of results.

| Event | Price (USD) |
| --- | --- |
| Actor Start | $0.005 |
| Listing URL | $0.004 |

See the [actor on Apify](https://apify.com/blackfalcondata/airbnb-url-scraper?fpr=1h3gvi) for current pricing.

---

## FAQ

**How much does it cost?**
Pay-per-event pricing — you only pay for listings extracted. Apify's free $5 credit is enough to run thousands of results before you pay anything.

**Do I need an API key or credentials?**
No. Just sign up for Apify, paste your input, and click Start. No credit card required.

---

## Related products by Black Falcon Data

[Browse all Black Falcon Data actors →](https://apify.com/blackfalcondata?fpr=1h3gvi)

---

## Getting started with Apify

New to Apify? [Create a free account with $5 credit](https://console.apify.com/sign-up?fpr=1h3gvi) — no credit card required.

1. Sign up — $5 platform credit included
2. Open [Airbnb URL Scraper](https://apify.com/blackfalcondata/airbnb-url-scraper?fpr=1h3gvi) and configure your input
3. Click **Start** — export results as JSON, CSV, or Excel

Need more later? [See Apify pricing](https://apify.com/pricing?fpr=1h3gvi).

---

## About Black Falcon Data

Black Falcon Data builds production-grade web scrapers for job boards and marketplace data. Browse our full actor catalog at [www.blackfalcondata.com](https://www.blackfalcondata.com).

---

*Last updated: 2026 06*
