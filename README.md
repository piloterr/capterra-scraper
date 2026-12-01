<p align="center">
  <a href="https://www.piloterr.com"><img src="images/banner.png" alt="Capterra Scraper API by Piloterr – scrape Capterra data as JSON" width="100%"></a>
</p>

# Capterra Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Capterra Scraper API** lets you extract public data from Capterra as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Capterra Reviews API** — Reviews for one Capterra product.
- **Capterra Search API** — Products listed in one Capterra category.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Capterra Reviews API](#capterra-reviews-api) | `/v2/capterra/reviews` | 2 | Reviews for one Capterra product. query is the product URL, for example https |
| [Capterra Search API](#capterra-search-api) | `/v2/capterra/search` | 1 | Products listed in one Capterra category. query is the category slug, for example project-management-software, or the category URL. page starts at 1. Each result has product_id, name, url, reviews_url, logo, rating, review_count, rating_breakdown, description, and features. pagination.next is the next page of the same category. |

## Table of contents

- [How it works](#how-it-works)
- [Capterra Reviews API](#capterra-reviews-api)
- [Capterra Search API](#capterra-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Capterra Reviews API

Reviews for one Capterra product. query is the product URL, for example https://www.capterra.com/p/211559/Trello/, or the numeric product id. page starts at 1. Each result has title, date, reviewer_name, reviewer_role, reviewer_usage_duration, ratings, review_body, pros, and cons. ratings.overall is the score on the card. pagination.next is the next page of reviews.

`GET | POST https://api.piloterr.com/v2/capterra/reviews` · **2 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Product URL or numeric product id. |
| `page` | number | — | Page number, starting at 1 |
| `return_page_source` | boolean | — | Return the page HTML instead of the parsed reviews |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/capterra/reviews",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "https://www.capterra.com/p/211559/Trello/",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type CapterraReviews = {
  results?: {
    cons?: string;
    date?: string;
    pros?: string;
    title?: string;
    ratings?: {
      overall?: number;
    };
    review_body?: string;
    reviewer_name?: string;
    reviewer_role?: string;
    reviewer_usage_duration?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: unknown;
  };
};

const params = new URLSearchParams({
  "query": "https://www.capterra.com/p/211559/Trello/",
});

const response = await fetch(`https://api.piloterr.com/v2/capterra/reviews?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as CapterraReviews;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/capterra/reviews
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "https://www.capterra.com/p/211559/Trello/"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "cons": "Große Projekte werden unübersichtlich: Ab vielen Karten und Boards verliert man schnell den Überblick.",
      "date": "November 27, 2026",
      "pros": "Übersichtlichkeit: Das Kanban-Board zeigt auf einen Blick, wer gerade woran arbeitet und wie weit es ist.",
      "title": "Übersichtliches Kanban-Board für schnellen Projektüberblick",
      "ratings": {
        "overall": 4.5
      },
      "review_body": "Transparenz statt Nachfragen: Den Stand jeder Aufgabe sieht man direkt auf dem Board. Dadurch gibt es weniger Statusmeetings und Rückfrag…",
      "reviewer_name": "example",
      "reviewer_role": "Product Owner",
      "reviewer_usage_duration": "1-3 years"
    }
  ],
  "pagination": {
    "next": "https://www.capterra.com/p/211559/Trello/reviews?page=2",
    "page": 1,
    "per_page": 18,
    "total_pages": 100,
    "total_results": null
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].cons` | string |  |
| `results[].date` | string |  |
| `results[].pros` | string |  |
| `results[].title` | string |  |
| `results[].ratings` | object |  |
| `results[].review_body` | string |  |
| `results[].reviewer_name` | string |  |
| `results[].reviewer_role` | string |  |
| `results[].reviewer_usage_duration` | string |  |
| `pagination` | object |  |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | object |  |

## Capterra Search API

Products listed in one Capterra category. query is the category slug, for example project-management-software, or the category URL. page starts at 1. Each result has product_id, name, url, reviews_url, logo, rating, review_count, rating_breakdown, description, and features. pagination.next is the next page of the same category.

`GET | POST https://api.piloterr.com/v2/capterra/search` · **1 credit per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Category slug or category URL. Example: project-management-software |
| `page` | number | — | Page number, starting at 1 |
| `return_page_source` | boolean | — | Return the page HTML instead of the parsed listing |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/capterra/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "project-management-software",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type CapterraSearch = {
  results?: {
    url?: string;
    logo?: string;
    name?: string;
    rating?: number;
    features?: string[];
    product_id?: string;
    description?: string;
    reviews_url?: string;
    review_count?: number;
    rating_breakdown?: {
      overall?: number;
      features?: number;
      ease_of_use?: number;
      value_for_money?: number;
      customer_service?: number;
    };
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: unknown;
  };
};

const params = new URLSearchParams({
  "query": "project-management-software",
});

const response = await fetch(`https://api.piloterr.com/v2/capterra/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as CapterraSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/capterra/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "project-management-software"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "url": "https://www.capterra.com/p/10006924/Structure/",
      "logo": "https://gdm-catalog-fmapi-prod.imgix.net/ProductLogo/b0ec49dc-1c95-4f77-8e07-7a31ce5de49b.jpeg?auto=format%2Ccompress&fit=max&w=256&q=75&…",
      "name": "Axonator",
      "rating": 5,
      "features": [
        "Access Controls/Permissions",
        "Calendar Management"
      ],
      "product_id": "10006924",
      "description": "Structure: Excel in Project Management. Collaborate, track, and gain insights with the ultimate Jira project management tool.",
      "reviews_url": "https://www.capterra.com/p/10006924/Structure/reviews",
      "review_count": 1,
      "rating_breakdown": {
        "overall": 5,
        "features": 5,
        "ease_of_use": 5,
        "value_for_money": 5,
        "customer_service": 5
      }
    }
  ],
  "pagination": {
    "next": "https://www.capterra.com/project-management-software/?page=2",
    "page": 1,
    "per_page": 25,
    "total_pages": 35,
    "total_results": null
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] |  |
| `results[].url` | string |  |
| `results[].logo` | string |  |
| `results[].name` | string |  |
| `results[].rating` | integer |  |
| `results[].features` | string[] |  |
| `results[].product_id` | string |  |
| `results[].description` | string |  |
| `results[].reviews_url` | string |  |
| `results[].review_count` | integer |  |
| `results[].rating_breakdown` | object |  |
| `pagination` | object |  |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | object |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Reviews | Search |
|---|---|---|
| cURL (Bash) | [`reviews`](examples/curl/reviews.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`reviews`](examples/php/reviews.php) | [`search`](examples/php/search.php) |
| C# | [`reviews`](examples/csharp/Reviews.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`reviews`](examples/go/reviews.go) | [`search`](examples/go/search.go) |
| Java | [`reviews`](examples/java/ReviewsExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`reviews`](examples/ruby/reviews.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`reviews`](examples/nodejs/reviews.mjs) | [`search`](examples/nodejs/search.mjs) |

## Practical use cases

- **Price monitoring** — Track prices, promotions and availability over time to react to competitors.
- **Assortment & catalog tracking** — Follow new products, delisted items and category changes.
- **Competitor analysis** — Benchmark ranges, brands and positioning across retailers.
- **Product research** — Spot best-sellers and trends from search results.
- **Catalog enrichment** — Pull titles, images and attributes into your PIM or marketplace listings.

## Why Piloterr?

- **No infrastructure** — no proxies, headless browsers or CAPTCHA solving to run yourself.
- **Structured JSON** — stable, documented fields instead of brittle HTML selectors.
- **Pay per request** — transparent credit cost per endpoint, failed requests are retried for you.
- **One API key, hundreds of sources** — Capterra plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.

## FAQ

### Is it legal to scrape Capterra?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/capterra/reviews` **2**, `/v2/capterra/search` **1**. See the [Piloterr website](https://www.piloterr.com) for plans.

### What data does the Capterra API return?

Each endpoint returns structured JSON: **Capterra Reviews** — `results[]`, `results[].cons`, `results[].date`, `results[].pros`, `results[].title`, `results[].ratings`; **Capterra Search** — `results[]`, `results[].url`, `results[].logo`, `results[].name`, `results[].rating`, `results[].features`.

### How do I paginate Capterra results?

Use the `page` parameter and keep requesting while the response indicates more results.

### Can I get the raw HTML instead of JSON?

Yes. Set `return_page_source=true` and the response becomes `{"result": "..."}` with the page source.

### Which languages are supported?

Any language that can make an HTTP request. This README shows Python and TypeScript; the [`examples/`](examples) folder contains cURL, PHP, C#, Go, Java, Ruby and Node.js.

## Official SDKs

Use Piloterr from your own language with a typed client:

| SDK | Package | Install |
| --- | --- | --- |
| Node.js | [`@piloterr/sdk`](https://www.npmjs.com/package/@piloterr/sdk) | `npm install @piloterr/sdk` |
| Python | [`piloterr`](https://pypi.org/project/piloterr/) | `pip install piloterr` |
| Go | [`piloterr-go`](https://pkg.go.dev/github.com/piloterr/piloterr-go) | `go get github.com/piloterr/piloterr-go` |
| .NET | [`Piloterr`](https://www.nuget.org/packages/Piloterr) | `dotnet add package Piloterr` |
| Ruby | [`piloterr`](https://rubygems.org/gems/piloterr) | `gem install piloterr` |
| PHP | [`piloterr/sdk`](https://packagist.org/packages/piloterr/sdk) | `composer require piloterr/sdk` |
| Java | [`piloterr-java`](https://github.com/piloterr/piloterr-java) | build from source, see its README |
| CLI | [`@piloterr/cli`](https://www.npmjs.com/package/@piloterr/cli) | `npm install -g @piloterr/cli` |
| MCP server | [`@piloterr/mcp`](https://www.npmjs.com/package/@piloterr/mcp) | `npx -y @piloterr/mcp` |

## Related scrapers

- [Jobs Scraper API](https://github.com/piloterr/jobs-scraper)
- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library).
- 🔑 [Get your API key](https://app.piloterr.com).

---

<p align="center">
  <a href="https://www.piloterr.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Capterra is a trademark of its respective owner. This repository is not affiliated with or endorsed by Capterra. Examples are released under the MIT license.</sub>
