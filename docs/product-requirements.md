# SaleCheck Product Requirements (v0.1)

## Problem

Weekly ads make products look like good deals, but that label does not say whether the price is actually low compared to previous weeks.

SaleCheck keeps a historical record of advertised prices so current sales can be checked against past observations.

## Goal

The first version should answer this question for Fry's weekly ads:

**Is the current advertised price actually a good deal based on the prices seen before?**

## Scope

### In scope

- collect product data from Fry's weekly ad
- store product prices and observation dates
- keep historical price records over repeated runs
- search products by name
- display price history for a product
- classify a current price as:
  - good deal
  - average deal
  - bad deal

### Out of scope

- multiple stores
- user accounts
- notifications
- mobile applications
- coupons and loyalty programs
- advanced product matching
- recommendation systems

## User stories

### Search
As a user, I want to search for a product by name so I can find matching price records.

### History
As a user, I want to view a product's historical prices so I can judge whether the current sale is worth buying.

### Deal classification
As a user, I want the current price to be labeled using simple historical rules so I can make a decision quickly.

## Constraints

- development should remain free and local-first
- the first version should run on a laptop
- open-source tools should be preferred
- paid APIs should be avoided
- Playwright should only be introduced if simpler scraping methods fail

## Non-goals

Version 0.1 does not attempt to solve product matching across multiple stores, personalized recommendations, or real-time alerting.

## Success criteria

SaleCheck v0.1 is successful when:

1. Fry's weekly ad data can be collected repeatedly
2. historical price observations are stored successfully
3. products can be searched by name
4. price history can be displayed for a product
5. current prices can be classified using a simple rules-based approach

## Notes

This version is meant to prove the core pipeline first: ingestion, storage, retrieval, and basic deal analysis.
More advanced comparison logic can come later after the data model and scraper are stable.
