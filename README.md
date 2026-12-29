<p align="center">
  <a href="https://scrapfly.io/scrapers/shopify"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Shopify Scraper for Python. Product catalogs and collections." width="100%">
  </picture></a>
</p>

# Shopify Scraper for Python

Use `scrape_catalog` for the whole store or `scrape_collection` for a particular collection. If you only need links, start with `scrape_product_urls`.

[Extracted fields](#extracted-fields) · [Guide](https://scrapfly.io/blog/posts/how-to-scrape-shopify-stores) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/shopify-scraper.md)

## Choose a function

With Python 3.12 or later, run `python preview.py` to list the inputs without an API key. See [shopify.py](shopify.py) for types and default values.

| Function | Required inputs | Optional inputs |
|---|---|---|
| `check_shopify_stores` | `store_urls` | None |
| `scrape_catalog` | `store_url` | `max_pages`, `limit`, `collection` |
| `scrape_collection` | `store_url`, `collection` | `max_pages`, `limit` |
| `scrape_product_pages` | `urls` | None |
| `scrape_product_urls` | `store_url` | `max_sitemaps` |

## Run a request

Install [Poetry](https://python-poetry.org/) and set `SCRAPFLY_KEY` in your shell using your [dashboard key](https://scrapfly.io/dashboard). Replace the uppercase values with your own inputs. The last argument is a JSON object.

```sh
poetry install --no-root
poetry run python run.py scrape_catalog '{"store_url": "STORE_URL", "max_pages": 1}'
```

The command prints JSON to standard output. Add `> result.json` to save it. A single call can fetch multiple pages and use [API credits](https://scrapfly.io/pricing). Only request data you have permission to access.

If the command reports a missing argument, check the required inputs above. To test the launcher without sending requests, run `python -m unittest -v test_preview`.

## Extracted fields

Each JSON Schema lists common fields. A page may omit some of them.

### `scrape_catalog`

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "product_id": {"type": "string"},
      "handle": {"type": "string"},
      "url": {"type": "string"},
      "title": {"type": ["string", "null"]},
      "vendor": {"type": ["string", "null"]},
      "product_type": {"type": ["string", "null"]},
      "description": {"type": ["string", "null"]},
      "tags": {"type": "array", "items": {"type": "string"}},
      "options": {"type": "object"},
      "images": {"type": "array", "items": {"type": "string"}},
      "variants": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "variant_id": {"type": "string"},
            "title": {"type": ["string", "null"]},
            "sku": {"type": ["string", "null"]},
            "options": {"type": "array", "items": {"type": "string"}},
            "price": {"type": ["number", "null"]},
            "compare_at_price": {"type": ["number", "null"]},
            "available": {"type": ["boolean", "null"]}
          }
        }
      },
      "price_min": {"type": ["number", "null"]},
      "price_max": {"type": ["number", "null"]},
      "published_at": {"type": ["string", "null"]},
      "updated_at": {"type": ["string", "null"]}
    }
  }
}
```

<details>
<summary><code>check_shopify_stores</code> · store_url, catalog_url, status_code, content_type</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "store_url": {"type": "string"},
      "catalog_url": {"type": "string"},
      "status_code": {"type": "integer"},
      "content_type": {"type": ["string", "null"]},
      "outcome": {"type": "string"},
      "product_count": {"type": ["integer", "null"]},
      "is_shopify_catalog": {"type": "boolean"}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_collection</code> · product_id, handle, url, title</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "product_id": {"type": "string"},
      "handle": {"type": "string"},
      "url": {"type": "string"},
      "title": {"type": ["string", "null"]},
      "vendor": {"type": ["string", "null"]},
      "product_type": {"type": ["string", "null"]},
      "description": {"type": ["string", "null"]},
      "tags": {"type": "array", "items": {"type": "string"}},
      "options": {"type": "object"},
      "images": {"type": "array", "items": {"type": "string"}},
      "variants": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "variant_id": {"type": "string"},
            "title": {"type": ["string", "null"]},
            "sku": {"type": ["string", "null"]},
            "options": {"type": "array", "items": {"type": "string"}},
            "price": {"type": ["number", "null"]},
            "compare_at_price": {"type": ["number", "null"]},
            "available": {"type": ["boolean", "null"]}
          }
        }
      },
      "price_min": {"type": ["number", "null"]},
      "price_max": {"type": ["number", "null"]},
      "published_at": {"type": ["string", "null"]},
      "updated_at": {"type": ["string", "null"]}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_product_pages</code> · url, schema_type, product_id, name</summary>

```json
{
  "type": "array",
  "items": {
    "type": "object",
    "properties": {
      "url": {"type": ["string", "null"]},
      "schema_type": {"type": ["string", "null"]},
      "product_id": {"type": ["string", "null"]},
      "name": {"type": ["string", "null"]},
      "brand": {"type": ["string", "null"]},
      "sku": {"type": ["string", "null"]},
      "description": {"type": ["string", "null"]},
      "images": {"type": "array", "items": {"type": "string"}},
      "price": {"type": ["number", "null"]},
      "currency": {"type": ["string", "null"]},
      "availability": {"type": ["string", "null"]},
      "offers": {
        "type": "array",
        "items": {
          "type": "object",
          "properties": {
            "sku": {"type": ["string", "null"]},
            "title": {"type": ["string", "null"]},
            "price": {"type": ["number", "null"]},
            "currency": {"type": ["string", "null"]},
            "availability": {"type": ["string", "null"]},
            "url": {"type": ["string", "null"]}
          }
        }
      },
      "variant_urls": {"type": "array", "items": {"type": "string"}}
    }
  }
}
```

</details>

<details>
<summary><code>scrape_product_urls</code> · product URLs</summary>

Product URLs from the store sitemap.

```json
{"type": "array", "items": {"type": "string"}}
```

</details>

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/shopify-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
