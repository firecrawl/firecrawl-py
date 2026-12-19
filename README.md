# firecrawl-py (deprecated)

This repository is archived and no longer maintained. Do not use the code or examples here.

The Firecrawl Python SDK now lives in the main Firecrawl repo and is published on PyPI as `firecrawl`.

- Python quickstart: https://docs.firecrawl.dev/quickstarts/python
- SDK source: https://github.com/firecrawl/firecrawl/tree/main/apps/python-sdk

## Install

```bash
pip install firecrawl
```

Requires Python 3.8+ and a Firecrawl API key from https://www.firecrawl.dev/app/api-keys

## Quickstart

```python
from firecrawl import Firecrawl

app = Firecrawl(api_key="fc-YOUR-API-KEY")

# Search the web
results = app.search("firecrawl web scraping", limit=5)
for result in results.web:
    print(result.title, result.url)

# Scrape a page
result = app.scrape("https://example.com")
print(result.markdown)
```

You can also set the key as an environment variable instead of passing it in:

```bash
export FIRECRAWL_API_KEY=fc-YOUR-API-KEY
```

```python
app = Firecrawl()
```

## Coming from this repo?

| Old (this repo) | Current |
| --- | --- |
| `pip install firecrawl-py` | `pip install firecrawl` |
| `FirecrawlApp(api_key=...)` | `Firecrawl(api_key=...)` |
| `app.scrape_url(url)` | `app.scrape(url)` |

For crawl, map, interact and everything else, see https://docs.firecrawl.dev/quickstarts/python
