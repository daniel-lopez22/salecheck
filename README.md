# SaleCheck

SaleCheck tracks weekly ad prices over time to help answer a simple question: is this sale actually good?

The first version is a local-first application focused on Fry's weekly ad data. It collects advertised prices, stores historical observations, and exposes that data for search, history, and basic deal classification.

## MVP

SaleCheck v0.1 is intentionally narrow:

- scrape Fry's weekly ad
- store product prices with observation dates
- maintain historical price records
- search products by name
- view price history for a product
- classify a current price as a good, average, or bad deal using simple historical rules

## Non-goals for v0.1

The first version does not try to solve everything.

Out of scope for now:

- multiple stores
- user accounts
- notifications
- mobile apps
- coupons and loyalty programs
- advanced product matching
- AI-based recommendations

## Project direction

The project is being built as a clean monolith first:

- Python backend
- FastAPI for the API layer
- SQLite for initial local storage
- requests and BeautifulSoup for scraping when possible
- Playwright only if static parsing is not enough

This keeps the first implementation small and practical while leaving room to expand later.

## Current priorities

1. define the MVP clearly
2. design the initial schema
3. verify Fry's is a workable first scraping target
4. implement a small, testable ingestion pipeline

## Repository notes

The active source of truth is this GitHub-tracked repository.
Any older local SaleCheck folders are reference material only unless explicitly stated otherwise.
