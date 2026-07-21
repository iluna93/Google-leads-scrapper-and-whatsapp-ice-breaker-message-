# Lunar Projects — Lead Generation & Outreach Automation

Two n8n workflows that together automate the full pipeline from finding businesses on Google Maps to sending them a personalized WhatsApp cold message — built for Lunar Projects' agency operations.

## Pipeline overview

```
Google Maps Lead Scraper (EN)          WhatsApp Icebreaker Generator
┌───────────────────────────┐          ┌───────────────────────────┐
│ GPT-4.1 generates queries  │          │ Reads leads from Sheets    │
│ Google Places API search   │          │ Scrapes each site again    │
│ ICP filter + dedupe        │  ──────▶ │ GPT-4.1 writes SPA message  │
│ Scrape sites for emails    │  Sheets  │ Detects country + formats  │
│ Save qualified leads       │          │ phone for WhatsApp         │
└───────────────────────────┘          │ Generates wa.me link       │
                                        └───────────────────────────┘
```

The first workflow finds and qualifies leads in English-speaking markets and stores them in a shared Google Sheet. The second workflow picks up that same sheet, enriches each lead with a personalized Spanish outreach message, and produces a one-click WhatsApp link — ready for manual send or a future auto-send step.

## Workflows

### 1. Google Maps Lead Scraper (EN)

Finds and qualifies B2B leads across multiple English-speaking markets.

**Flow:**
1. GPT-4.1 generates rotating search queries (business type + city) across the US, Australia, UK, Canada, Singapore, and Germany.
2. Queries the Google Places API (`places:searchText`).
3. Filters results against an ICP (rating ≥ 4.2, 80+ reviews).
4. Deduplicates by website URL.
5. Scrapes each business's site and extracts a contact email via regex, filtering out generic/system addresses.
6. Writes qualified leads to Google Sheets; logs leads without an email separately.
7. Runs automatically on an hourly schedule.

**Tech:** n8n · OpenAI GPT-4.1 · Google Places API · Google Sheets API · JavaScript (Code nodes)

### 2. WhatsApp Icebreaker Generator (South American customers)

Turns a raw lead list into personalized, ready-to-send WhatsApp outreach messages in Spanish.

**Flow:**
1. Reads leads from Google Sheets, filters out ones that already have a message.
2. Scrapes each business's website and strips it down to clean text.
3. Sends the content to GPT-4.1 with a prompt engineered to write casual, non-templated Spanish cold messages — referencing one hyper-specific detail (a niche service, client type) instead of generic industry mentions.
4. The same AI call detects the business's country from web signals and converts the local phone number into WhatsApp's international format (with country-specific rules, e.g. Argentina mobile numbers, Mexico's 10-digit format).
5. Generates a clickable `wa.me` link with the message pre-filled.
6. Writes the message and link back to Google Sheets.

**Tech:** n8n · OpenAI GPT-4.1 (structured JSON output) · Google Sheets API · JavaScript (Code nodes) · WhatsApp deep links

## Repo contents

```
├── google-maps-lead-scraper-en.json
├── whatsapp-icebreaker-generator.json
└── README.md
```

## Setup

Both workflows are exported as sanitized `.json` files — all API keys, spreadsheet IDs, and credential references have been stripped and replaced with placeholders. To run them:

1. Import each `.json` file into your n8n instance separately (**Workflows → Import from File**).
2. **Google Sheets nodes:** reconnect your own Google Sheets OAuth2 credential, and replace `YOUR_GOOGLE_SHEET_ID` in the `documentId` field with your own spreadsheet ID. Use the **same spreadsheet** in both workflows so the icebreaker generator picks up the leads the scraper found.
3. **Google Maps Lead Scraper only:** add your own Google Places API key in the `Scrapeo Google Maps EN` node's `X-Goog-Api-Key` header.
4. **OpenAI nodes:** reconnect your own OpenAI API credential.
5. Adjust the target industries/cities (Lead Scraper) or sheet column names (Icebreaker Generator) to match your own use case.

## Disclaimer

These workflows are shared for portfolio/demonstration purposes. Make sure any outreach automation you build complies with WhatsApp's terms of service and applicable anti-spam/data-privacy regulations in the markets you target.
