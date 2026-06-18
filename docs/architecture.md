# SaleCheck Architecture

## Overview

SaleCheck is a local-first application for collecting weekly ad prices, storing them historically, and evaluating whether a current advertised price is actually a good deal.

Version 0.1 focuses on a single-store workflow using Fry's weekly ad data.
The goal is to prove the core pipeline before expanding the system:

1. collect ad data
2. normalize the fields needed for storage
3. persist price observations over time
4. query the stored data
5. classify current prices using simple historical rules

## System shape

The first implementation should stay as a small monolith.
That keeps development simple while still allowing clear boundaries between responsibilities.

Planned layers:

- API layer
- service layer
- data layer
- scraper layer

## API layer

The API layer handles HTTP concerns:

- route definitions
- request validation
- response models
- status codes

The API should stay thin. It should not contain scraping logic, deal classification rules, or direct query-building beyond simple orchestration.

## Service layer

The service layer contains application logic that is not specific to HTTP or HTML parsing.
Examples include:

- product search behavior
- price history retrieval
- deal classification rules
- ingestion orchestration

Keeping this logic separate makes it easier to test and change without touching routes or scraper code.

## Data layer

The data layer is responsible for persistence.
For v0.1, SQLite is the right choice because it keeps setup minimal and supports local development on a laptop.

The initial schema should stay small and centered on the MVP.
A minimal starting point is:

- product
- price_record

Additional entities such as store, alert, or scrape_job can be added later if they become necessary.

## Scraper layer

The scraper layer is responsible for collecting and parsing store-specific ad data.
Each store should have its own scraper module because page structure, naming, and availability rules will differ.

For the first implementation:

- prefer requests + BeautifulSoup
- use Playwright only if static parsing is not enough
- keep parsing logic isolated from storage logic
- treat all scraped content as untrusted input

## Data flow

The expected flow for v0.1 is:

1. fetch the weekly ad source
2. parse product name, price, sale label, and source metadata
3. normalize fields needed for storage and search
4. save a historical price observation
5. expose stored data through search and history endpoints
6. compute a simple deal classification from historical observations

## Early design constraints

The first version should optimize for clarity, not complexity.
That means:

- no microservices
- no message queue
- no authentication unless it becomes necessary
- no PostgreSQL until SQLite becomes limiting
- no advanced product matching until historical collection is stable

## Deal classification

Deal classification in v0.1 should be rules-based.
The point is to make the reasoning understandable and testable.

A simple starting approach:

- good deal: current price is at or near the lowest observed price
- average deal: current price is within a normal historical range
- bad deal: current price is meaningfully above previous lows or average values

This logic can change later, but it should stay explicit and versionable.

## Security considerations

Even as a local-first project, the implementation should follow secure defaults.

Important points for the first version:

- validate all API inputs
- avoid raw SQL string construction
- keep secrets out of source control
- log carefully and avoid leaking sensitive values
- treat scraped content as untrusted
- escape rendered content to avoid XSS issues later in the UI

## Future growth

The architecture should allow later expansion without forcing a rewrite.
Potential next steps after v0.1 include:

- multiple stores
- improved product normalization
- charts and trend views
- alerts and notifications
- migration from SQLite to PostgreSQL
- a richer frontend or mobile client

The first version does not need to solve those problems yet. It only needs to avoid blocking them.
