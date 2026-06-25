[Greenhouse Scraper](https://apify.com/muscular_quadruplet/greenhouse-scraper?fpr=data)

# Greenhouse Job Board Scraper

Extract job listings from company career pages powered by Greenhouse. Over 8,000 companies use Greenhouse including Cloudflare, Spotify, Stripe, Airbnb, and more.

## Features

- **Multi-company** - Scrape multiple companies in one run
- **Free API** - No authentication required
- **Department filter** - Engineering, Sales, Marketing, etc.
- **Location filter** - Remote, specific cities
- **Full descriptions** - Complete job posting content

## Popular Companies Using Greenhouse

- Cloudflare (`cloudflare`)
- Spotify (`spotify`)
- Stripe (`stripe`)
- Airbnb (`airbnb`)
- HubSpot (`hubspot`)
- Squarespace (`squarespace`)
- Databricks (`databricks`)
- GitLab (`gitlab`)
- HashiCorp (`hashicorp`)
- Figma (`figma`)

Find board tokens from career URLs: `jobs.greenhouse.io/COMPANY` or `COMPANY.greenhouse.io`

## Output Example

```
{
  "rank": 1,
  "jobId": 7411392,
  "title": "Senior Software Engineer",
  "company": "Cloudflare",
  "location": "San Francisco, CA",
  "offices": ["San Francisco"],
  "departments": ["Engineering"],
  "url": "https://boards.greenhouse.io/cloudflare/jobs/7411392",
  "updatedAt": "2026-01-15T10:00:00.000Z",
  "content": "<p>Job description HTML...</p>"
}
```

## Input Parameters

| Parameter | Type | Description |
| --- | --- | --- |
| boardTokens | string | Comma-separated company tokens |
| includeContent | boolean | Include full job description |
| department | string | Filter by department name |
| location | string | Filter by location |
| maxJobsPerBoard | number | Max jobs per company |

## Use Cases

- **Job aggregators** - Combine jobs from multiple companies
- **Talent sourcing** - Find companies hiring for specific roles
- **Market research** - Track hiring trends
- **Competitive analysis** - Monitor competitor hiring

## Cost

Minimal - uses FREE Greenhouse API, no browser needed.

---

Built by [flowbot.company](https://flowbot.company)

## Usage with AI (MCP)

Connect to [mcp.apify.com](https://mcp.apify.com) and use natural language:

- "Scrape data using Greenhouse Scraper"
- "Get results from Greenhouse Scraper"
- "Run Greenhouse Scraper with default settings"