<p align="center">
  <a href="https://scrapfly.io/scrapers/shopify"><picture>
    <source media="(prefers-color-scheme: dark)" srcset="./assets/cover-orbweb-night.svg">
    <img src="./assets/cover-orbweb-day.svg" alt="Shopify Scraper for Python. Product catalogs and collections." width="100%">
  </picture></a>
</p>

# Shopify Scraper for Python

Use `scrape_catalog` for the whole store or `scrape_collection` for a particular collection. If you only need links, start with `scrape_product_urls`.

[Guide](https://scrapfly.io/blog/posts/how-to-scrape-shopify-stores) · [Python SDK](https://github.com/scrapfly/python-scrapfly) · [Live tests](https://github.com/scrapfly/scrapfly-scrapers/blob/ci-status/status/shopify-scraper.md)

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

## Source

The scraper lives in [the Python collection](https://github.com/scrapfly/scrapfly-scrapers/tree/main/shopify-scraper). This repository adds a single-function launcher and offline tests. [UPSTREAM](UPSTREAM) records the source revision.

[Report a parser issue](https://github.com/scrapfly/scrapfly-scrapers/issues/new) · [License](LICENSE)
