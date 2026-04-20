# Indeed Scraper

## Overview

This workflow scrapes job listings from Indeed based on your search criteria, then enriches each hiring company with domain lookup, organization data, and decision-maker contact information. It finds sales-level contacts at companies that are actively hiring, verifies their email addresses, and outputs qualified leads to a Google Sheet. Verified leads are also pushed to Clay for further enrichment and to Aimfox for LinkedIn outreach. It turns job postings into a sales prospecting pipeline automatically.

## How It Works

```
Form (job title, country, location) -> Bright Data Indeed Scrape -> Wait + Poll for completion -> Get scraped job data -> AI Agent finds company domain (Tavily) -> Apollo Organization Enrichment -> Filter by employee count (50-200) -> Apollo People Search (sales leaders) -> Apollo People Match (get email) -> Reoon Email Verification -> Filter valid emails -> Google Sheets (save lead) -> Clay webhook + Aimfox campaign
```

### Workflow Diagram

```mermaid
flowchart TD
    A["Form Trigger\nJob Title, Country, Location"] --> B["Bright Data\nIndeed Job Scrape"]
    B --> C["Wait 10s\nThen Poll Status"]
    C --> D["HTTP Request\nCheck Snapshot Progress"]
    D --> E{"Scrape\nStill Running?"}
    E -- Yes --> C
    E -- No --> F["HTTP Request\nGet Scraped Data"]
    F --> G["AI Agent\nFind Company Domain\n(Tavily + GPT)"]
    G --> H["Apollo\nOrganization Enrichment"]
    H --> I{"Employee Count\n50-200?"}
    I -- Yes --> J["Apollo\nPeople Search\n(Sales Leaders)"]
    I -- No --> K["Skip"]
    J --> L["Apollo\nPeople Match\n(Get Email)"]
    L --> M["Reoon\nEmail Verification"]
    M --> N{"Email\nValid?"}
    N -- Yes --> O["Google Sheets\nSave Lead"]
    O --> P["Clay Webhook\nEnrich Further"]
    O --> Q["Aimfox\nAdd to Campaign"]

    style A fill:#1B3A4B,color:#fff
    style B fill:#2C5F7C,color:#fff
    style G fill:#3D5A80,color:#fff
    style H fill:#4A6D7C,color:#fff
    style J fill:#2C5F7C,color:#fff
    style M fill:#4A5568,color:#fff
    style O fill:#274C36,color:#fff
```

### Workflow Steps

1. **Form Trigger** - Collects job title, country code, posting recency, and location from the user.
2. **Bright Data Scrape** - Triggers an Indeed job scrape via the Bright Data datasets API with the provided search criteria.
3. **Poll for Completion** - Waits 10 seconds, then checks the snapshot progress. Loops until the scrape is complete.
4. **Get Scraped Data** - Downloads the completed job listing data in JSON format.
5. **Company Domain Search** - An AI agent (GPT-5 + Tavily web search) finds the official domain for each hiring company.
6. **Apollo Organization Enrichment** - Enriches the company with employee count, industry, and other firmographic data.
7. **Employee Count Filter** - Only proceeds with companies that have 50-200 employees (target ICP size).
8. **Apollo People Search** - Searches for VP, Director, Head, Manager, or Executive-level sales contacts at the company.
9. **Apollo People Match** - Retrieves the full contact record including email for the top result.
10. **Email Verification** - Verifies the email address using Reoon's quick verification mode.
11. **Save to Google Sheets** - Writes verified leads (name, title, company, email, LinkedIn URL) to the output sheet.
12. **Clay Webhook** - Pushes the lead to Clay for additional enrichment.
13. **Aimfox Campaign** - Adds the lead's LinkedIn profile to an Aimfox outreach campaign.

## Integrations

- **Bright Data** - Indeed job listing scraper
- **OpenAI (GPT-5)** - Company domain research via AI agent
- **Tavily** - Web search tool for domain lookup
- **Apollo** - Organization enrichment and people search
- **Reoon** - Email verification
- **Google Sheets** - Lead output storage
- **Clay** - Lead enrichment webhook
- **Aimfox** - LinkedIn outreach campaign

## Setup

1. Import `Indeed_scraper.json` into your n8n instance.
2. Configure credentials for OpenAI, Tavily, and Google Sheets.
3. Update the Bright Data API bearer token and dataset ID.
4. Update the Apollo API key in the HTTP Request headers.
5. Update the Reoon email verification API key.
6. Update the Clay webhook URL and Aimfox campaign ID and bearer token.
7. Update the Google Sheet document ID to point to your output sheet.
8. Activate the workflow and submit the form to start scraping.
