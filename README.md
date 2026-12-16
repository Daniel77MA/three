# Watchtower — OLX listing monitor

Monitors OLX.pl search results for new listings and price drops, sends Telegram
alerts, stores history in SQLite and exports to Excel.

> Status: core modules are in place (config, fetcher, parser, models, notifier).
> CLI entry point, storage and export are being finished.

## Layout

- `watchtower/config.py` — YAML config: queries, max price, interval
- `watchtower/fetcher.py` — async httpx fetching with polite rate limiting
- `watchtower/parser.py` — BeautifulSoup parsing of listing cards
- `watchtower/models.py` — listing dataclasses
- `watchtower/notifier.py` — Telegram alert formatting/sending

## Stack

Python 3.11, httpx, BeautifulSoup, SQLite, openpyxl.
