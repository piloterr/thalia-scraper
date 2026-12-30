<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=thalia-scraper"><img src="images/banner.png" alt="Thalia Scraper API by Piloterr – scrape Thalia data as JSON" width="100%"></a>
</p>

# Thalia Scraper API

[![Discord](https://img.shields.io/badge/Discord-Join%20the%20community-5865F2?logo=discord&logoColor=white)](https://discord.gg/CFj3ph8aHU) [![Get API key](https://img.shields.io/badge/Piloterr-Get%20a%20free%20API%20key-111827)](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=thalia-scraper) [![API docs](https://img.shields.io/badge/Docs-OpenAPI-0EA5E9)](https://app.piloterr.com/openapi) [![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

The **Piloterr Thalia Scraper API** lets you extract public data from Thalia as **clean, structured JSON** — no proxies, headless browsers or HTML parsing to maintain. Endpoints available in production:

- **Thalia Product API** — Get one Thalia.de product by URL or article id: title, author, price, ISBN, format, availability and rating.
- **Thalia Search API** — Search Thalia.de by keyword or URL and get product cards with title, author, format, price in euros, rating and links.

Use it for price monitoring, assortment tracking, competitor analysis, product research or catalog enrichment.

| Endpoint | Path | Credits | What you get |
|---|---|---|---|
| [Thalia Product API](#thalia-product-api) | `/v2/thalia/product` | 200 | Get one Thalia.de product by URL or article id |
| [Thalia Search API](#thalia-search-api) | `/v2/thalia/search` | 200 | Search Thalia.de by keyword or URL and get product cards with title, author, format, price in euros, rating and links. |

## Table of contents

- [How it works](#how-it-works)
- [Thalia Product API](#thalia-product-api)
- [Thalia Search API](#thalia-search-api)
- [Code examples in other languages](#code-examples-in-other-languages)
- [Practical use cases](#practical-use-cases)
- [Why Piloterr?](#why-piloterr)
- [FAQ](#faq)
- [Official SDKs](#official-sdks)
- [Related scrapers](#related-scrapers)
- [Support](#support)

## How it works

1. **Create a free Piloterr account** and copy your API key from the [dashboard](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=thalia-scraper).
2. **Send a `GET` (or `POST`) request** to `https://api.piloterr.com/v2/...` with the header `x-api-key: YOUR_API_KEY`.
3. **Receive structured JSON** — Piloterr handles rendering, proxies, retries and parsing.

```bash
export PILOTERR_API_KEY="your-api-key"
pip install requests        # Python
# TypeScript: Node.js 18+ (native fetch), run with `npx tsx file.ts`
```

> Every endpoint accepts both `GET` (query string) and `POST` (JSON body with the same fields).

## Thalia Product API

Get one Thalia.de product by URL or article id: title, author, price, ISBN, format, availability and rating.

`GET | POST https://api.piloterr.com/v2/thalia/product` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Product URL on thalia.de, or Thalia article id (A followed by digits). A free-text keyword returns 400. |
| `return_page_source` | boolean | — | When true, return the page HTML as {"result": "..."} instead of parsed fields. Default false. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/thalia/product",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "A1074644377",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ThaliaProduct = {
  id?: string;
  url?: string;
  isbn?: string;
  image?: string;
  price?: number;
  title?: string;
  author?: string;
  format?: string;
  rating?: number;
  series?: string;
  currency?: string;
  language?: unknown;
  subtitle?: string;
  publisher?: unknown;
  page_count?: number;
  description?: string;
  availability?: string;
  review_count?: number;
  price_display?: string;
  publication_date?: string;
};

const params = new URLSearchParams({
  "query": "A1074644377",
});

const response = await fetch(`https://api.piloterr.com/v2/thalia/product?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ThaliaProduct;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/thalia/product
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "A1074644377"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "id": "A1074644377",
  "url": "https://www.thalia.de/shop/home/artikeldetails/A1074644377",
  "isbn": "978-3-551-55923-4",
  "image": "https://images.thalia.media/07/-/3aeeae4a5ce44ac39ca88cc122da4164/harry-potter-und-die-kammer-des-schreckens-harry-potter-2-gebundene-aus…",
  "price": 18,
  "title": "Harry Potter und die Kammer des Schreckens (Harry Potter 2)",
  "author": "example",
  "format": "Hardcover",
  "rating": 4.9,
  "series": "Harry Potter",
  "currency": "EUR",
  "language": null,
  "subtitle": "Neuausgabe des Kinderbuch-Klassikers ab 10 Jahren über den bekanntesten Zauberer der Welt",
  "publisher": null,
  "page_count": null,
  "description": "Detailreiche und prachtvoll veredelte Neugestaltung aller sieben Bände Endlich wieder Schule! Einen solchen Seufzer kann nur der ausstoße…",
  "availability": "Sofort lieferbar",
  "review_count": 97,
  "price_display": "18,00 €",
  "publication_date": "2025-09-01"
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `id` | string | Thalia article id. |
| `url` | string | Canonical product URL. |
| `isbn` | string | ISBN. |
| `image` | string | Cover image URL. |
| `price` | integer | Current price. |
| `title` | string | Product title. |
| `author` | string | Author names, comma separated. |
| `format` | string | Selected format or binding. |
| `rating` | number | Average rating. |
| `series` | string | Series name. |
| `currency` | string | EUR when a price is present. |
| `language` | null | Language. |
| `subtitle` | string | Line under the title. |
| `publisher` | null | Publisher name. |
| `page_count` | number | Number of pages. |
| `description` | string | Product description. |
| `availability` | string | Stock label, in German. |
| `review_count` | integer | Number of reviews. |
| `price_display` | string | Price with cents and euro sign. |
| `publication_date` | string | Publication date, YYYY-MM-DD. |

## Thalia Search API

Search Thalia.de by keyword or URL and get product cards with title, author, format, price in euros, rating and links.

`GET | POST https://api.piloterr.com/v2/thalia/search` · **200 credits per request** · [Full reference](https://app.piloterr.com/openapi)

### Request parameters

| Parameter | Type | Required | Description |
|---|---|---|---|
| `query` | string | ✅ | Keyword, or a thalia.de search URL (/suche) or category URL. A product URL returns 400. |
| `page` | number | — | Page number, from 1. Default 1. |
| `return_page_source` | boolean | — | When true, returns the page HTML in result instead of parsed JSON. Default false. |

### Python example

```python
import json
import os
import requests

response = requests.get(
    "https://api.piloterr.com/v2/thalia/search",
    headers={"x-api-key": os.environ["PILOTERR_API_KEY"]},
    params={
        "query": "Python Programmierung",
    },
    timeout=120,
)
response.raise_for_status()
data = response.json()

print(json.dumps(data, indent=2, ensure_ascii=False)[:2000])
```

### TypeScript example

```typescript
type ThaliaSearch = {
  results?: {
    id?: string;
    url?: string;
    image?: string;
    price?: number;
    title?: string;
    author?: string;
    format?: string;
    rating?: number;
    currency?: string;
    review_count?: number;
    price_display?: string;
  }[];
  pagination?: {
    next?: string;
    page?: number;
    per_page?: number;
    total_pages?: number;
    total_results?: number;
  };
};

const params = new URLSearchParams({
  "query": "Python Programmierung",
});

const response = await fetch(`https://api.piloterr.com/v2/thalia/search?${params}`, {
  headers: { "x-api-key": process.env.PILOTERR_API_KEY! },
});
if (!response.ok) throw new Error(`Piloterr error ${response.status}: ${await response.text()}`);

const data = (await response.json()) as ThaliaSearch;

console.log(JSON.stringify(data, null, 2).slice(0, 2000));
```

<details>
<summary><b>POST variant</b></summary>

```http
POST https://api.piloterr.com/v2/thalia/search
x-api-key: YOUR_API_KEY
Content-Type: application/json

{"query": "Python Programmierung"}
```
</details>

### Output example

Example response from the API reference, abridged — real values depend on the page you scrape.

```json
{
  "results": [
    {
      "id": "A1065228657",
      "url": "https://www.thalia.de/shop/home/artikeldetails/A1065228657",
      "image": "https://images.thalia.media/03/-/2efc324817ad457d9feb2070e48daff0/python-fuer-einsteiger-paperback-florian-dalwigk.jpeg",
      "price": 19.99,
      "title": "Python für Einsteiger",
      "author": "example",
      "format": "Buch (Paperback)",
      "rating": 5,
      "currency": "EUR",
      "review_count": 6,
      "price_display": "19,99 €"
    },
    {
      "id": "A1077598011",
      "url": "https://www.thalia.de/shop/home/artikeldetails/A1077598011",
      "image": "https://images.thalia.media/03/-/f1ab852d54cd4b92aff84bffb4ec7e97/retro-games-mit-python-fuer-einsteiger-taschenbuch-thomas-kaffka.jpeg",
      "price": 26,
      "title": "Retro-Games mit Python für Einsteiger",
      "author": "example",
      "format": "Buch (Taschenbuch)",
      "rating": null,
      "currency": "EUR",
      "review_count": null,
      "price_display": "26,00 €"
    }
  ],
  "pagination": {
    "next": "https://www.thalia.de/suche?sq=Python%20Programmierung&p=2",
    "page": 1,
    "per_page": 24,
    "total_pages": 17,
    "total_results": 388
  }
}
```

### Response fields

| Field | Type | Description |
|---|---|---|
| `results[]` | object[] | Product cards: id, url, title, author, format, image, price, price_display, currency, rating, review_count. |
| `results[].id` | string |  |
| `results[].url` | string |  |
| `results[].image` | string |  |
| `results[].price` | number |  |
| `results[].title` | string |  |
| `results[].author` | string |  |
| `results[].format` | string |  |
| `results[].rating` | integer |  |
| `results[].currency` | string |  |
| `results[].review_count` | integer |  |
| `results[].price_display` | string |  |
| `pagination` | object | page, per_page (cards on this page), total_results, total_pages and next page URL. |
| `pagination.next` | string |  |
| `pagination.page` | integer |  |
| `pagination.per_page` | integer |  |
| `pagination.total_pages` | integer |  |
| `pagination.total_results` | integer |  |

## Code examples in other languages

Ready-to-run examples live in the [`examples/`](examples) folder. Each one reads your key from the `PILOTERR_API_KEY` environment variable.

| Language | Product | Search |
|---|---|---|
| cURL (Bash) | [`product`](examples/curl/product.sh) | [`search`](examples/curl/search.sh) |
| PHP | [`product`](examples/php/product.php) | [`search`](examples/php/search.php) |
| C# | [`product`](examples/csharp/Product.cs) | [`search`](examples/csharp/Search.cs) |
| Go | [`product`](examples/go/product.go) | [`search`](examples/go/search.go) |
| Java | [`product`](examples/java/ProductExample.java) | [`search`](examples/java/SearchExample.java) |
| Ruby | [`product`](examples/ruby/product.rb) | [`search`](examples/ruby/search.rb) |
| Node.js | [`product`](examples/nodejs/product.mjs) | [`search`](examples/nodejs/search.mjs) |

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
- **One API key, hundreds of sources** — Thalia plus many other e-commerce, search and company data endpoints in the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=thalia-scraper).
- **Any language** — plain HTTPS + JSON, with examples for Python, TypeScript, cURL, PHP, C#, Go, Java, Ruby and Node.js.
- **Run it over a list** — [Piloterr Dataflow](https://github.com/piloterr/dataflow) calls this API for every row of a CSV or a list, once or on a schedule, and returns the results as a file, an alert or a webhook.

## FAQ

### Is it legal to scrape Thalia?

Collecting publicly available data is generally allowed in many jurisdictions, but rules depend on your country, the data you collect and how you use it. Avoid personal data unless you have a lawful basis, respect the website's terms where they apply, and get legal advice for your specific use case. This is not legal advice.

### Do I need proxies or a headless browser?

No. Piloterr handles rendering, proxy rotation and retries on its side. You only send an HTTPS request with your `x-api-key` header and receive JSON.

### How much does a request cost?

Credits per call: `/v2/thalia/product` **200**, `/v2/thalia/search` **200**. See the [Piloterr website](https://www.piloterr.com?utm_source=github&utm_medium=referral&utm_campaign=thalia-scraper) for plans.

### What data does the Thalia API return?

Each endpoint returns structured JSON: **Thalia Product** — `id`, `url`, `isbn`, `image`, `price`, `title`; **Thalia Search** — `results[]`, `results[].id`, `results[].url`, `results[].image`, `results[].price`, `results[].title`.

### How do I paginate Thalia results?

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

- [About You Scraper API](https://github.com/piloterr/aboutyou-scraper)
- [Action Scraper API](https://github.com/piloterr/action-scraper)
- [Adidas Scraper API](https://github.com/piloterr/adidas-scraper)
- [Aeromotors Scraper API](https://github.com/piloterr/aeromotors-scraper)
- [Aldi Scraper API](https://github.com/piloterr/aldi-scraper)
- [Alibaba Scraper API](https://github.com/piloterr/alibaba-scraper)
- [All Piloterr scrapers on GitHub](https://github.com/piloterr)

## Support

- 💬 Join the [Piloterr Discord](https://discord.gg/CFj3ph8aHU) to ask questions and share what you build.
- 📚 Browse the [API reference (OpenAPI)](https://app.piloterr.com/openapi) and the [Piloterr library](https://www.piloterr.com/library?utm_source=github&utm_medium=referral&utm_campaign=thalia-scraper).
- 🔑 [Get your API key](https://app.piloterr.com/register?utm_source=github&utm_medium=referral&utm_campaign=thalia-scraper).

---

<p align="center">
  <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=thalia-scraper">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="images/logo-dark.svg">
      <img src="images/logo.svg" alt="Piloterr" height="32">
    </picture>
  </a>
  <br>
  <sub>Built by <a href="https://www.piloterr.com?utm_source=github&amp;utm_medium=referral&amp;utm_campaign=thalia-scraper">Piloterr</a> — web scraping APIs for e-commerce, search, real estate and more, one API key.</sub>
</p>

<sub>Thalia is a trademark of its respective owner. This repository is not affiliated with or endorsed by Thalia. Examples are released under the MIT license.</sub>
