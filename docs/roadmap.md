# SaleCheck Roadmap

## Phase 1: Foundation

Set up the initial structure for local development and define the core boundaries of the application.

Targets:
- confirm MVP scope
- document architecture
- design the initial schema
- choose the first scraping target

## Phase 2: Single-store ingestion

Build the first working scraper for Fry's weekly ad and store historical observations.

Targets:
- inspect the ad source structure
- extract product name, price, and sale label
- normalize fields needed for storage
- persist repeated observations safely

## Phase 3: Search and history

Make the stored data usable through backend endpoints.

Targets:
- search products by name
- retrieve historical price records
- expose deal classification in responses

## Phase 4: Basic interface

Add a simple interface for searching products and viewing price history.

Targets:
- search form
- results view
- product history page

## Phase 5: Better deal analysis

Improve the quality of pricing decisions once enough historical data exists.

Targets:
- refine classification rules
- compare current price against historical lows and averages
- make reasoning visible in the UI or API response

## Phase 6: Multi-store support

Expand the model and ingestion pipeline to support more than one store.

Targets:
- add store-aware schema improvements if needed
- support multiple scraper modules
- begin cross-store comparison carefully

## Phase 7: Alerts and automation

Add optional automation features after the core pipeline is stable.

Targets:
- scheduled scraping
- price-drop detection
- target price alerts

## Phase 8: Testing and hardening

Strengthen the project before treating it as a more complete portfolio piece.

Targets:
- unit tests for business logic
- integration tests for API behavior
- scraper fixture tests
- better error handling and logging

## Phase 9: Packaging and deployment

Prepare the application for easier reuse beyond a single laptop setup.

Targets:
- Docker support
- environment-based configuration cleanup
- deployment documentation
- optional PostgreSQL migration path

## Notes

The roadmap is ordered to prove the core system early. Historical collection and retrieval matter more than extra features.
If a phase turns out to depend on missing work from an earlier phase, the earlier phase should be tightened before adding new surface area.
