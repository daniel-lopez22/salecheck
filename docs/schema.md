# SaleCheck Initial Schema

## Overview

The initial schema is designed to support SaleCheck v0.1:

- collect Fry's weekly ad data
- store historical price observations
- search products by name
- view price history
- classify current prices using simple historical rules

The first version needs to balance two things:

1. keeping the model small enough to implement quickly
2. preserving enough structure to support future multi-store comparison

## Design approach

The schema separates internal product identity from raw scraped observations.
That distinction matters because source data is often inconsistent, and the same product may appear under different names across stores or over time.

To support that, the schema includes:

- `stores`
- `products`
- `scrape_runs`
- `price_records`

## Table: `stores`

The `stores` table defines the source of the ad data.
Even though v0.1 is limited to Fry's, the store is modeled explicitly instead of being stored as repeated free text in each price record.

### Fields

- `id`
- `name`
- `slug`
- `website_url`
- `created_at`

### Notes

- `slug` should be unique
- v0.1 will likely contain a single row for Fry's

## Table: `products`

The `products` table represents SaleCheck's internal product identity.
It is not just a copy of the raw scraped name.

This allows different scraped names to map to one internal product later when multi-store comparison becomes important.

### Fields

- `id`
- `canonical_name`
- `normalized_name`
- `brand` nullable
- `size_text` nullable
- `created_at`
- `updated_at`

### Notes

- `canonical_name` is the display name SaleCheck chooses to represent the product
- `normalized_name` supports search and future matching logic
- `normalized_name` should be indexed, but does not need to be unique in v0.1

## Table: `scrape_runs`

The `scrape_runs` table tracks each scraper execution.
This provides traceability for debugging, auditing, and reviewing ingestion behavior over time.

### Fields

- `id`
- `store_id`
- `started_at`
- `finished_at` nullable
- `status`
- `source_url` nullable
- `notes` nullable

### Notes

- initial status values can be kept simple: `started`, `completed`, `failed`
- this table makes it possible to trace each stored price record back to the run that collected it

## Table: `price_records`

The `price_records` table stores historical price observations.
Each row represents one observed price for a product at a store on a given date.

It also preserves raw scraped values so the source text is not lost during normalization.

### Fields

- `id`
- `product_id` nullable
- `store_id`
- `scrape_run_id`
- `raw_product_name`
- `raw_size_text` nullable
- `price`
- `currency`
- `sale_label` nullable
- `observed_on`
- `source_url` nullable
- `created_at`

### Notes

- `product_id` is nullable in v0.1 so ingestion can succeed even when product matching is uncertain
- `raw_product_name` preserves the original source label for debugging and later rematching
- `observed_on` represents when the price was seen, not just when the record was inserted
- `price` should use a fixed decimal type rather than a floating-point type

## Relationships

The initial relationships are:

- one store has many price records
- one product has many price records
- one scrape run has many price records
- one store has many scrape runs

This supports historical tracking without forcing early complexity in the ingestion pipeline.

## Constraints and indexing

### Constraints

- `stores.slug` should be unique
- foreign keys should be enforced between related tables
- `product_id` in `price_records` may be null initially

### Recommended indexes

#### `products`
- `canonical_name`
- `normalized_name`

#### `price_records`
- `product_id`
- `store_id`
- `scrape_run_id`
- `observed_on`

These indexes support the main v0.1 workflows: product search, price history lookup, and scrape-run traceability.

## Why raw and normalized data both exist

The schema intentionally keeps both:

- normalized internal product data in `products`
- raw scraped product text in `price_records`

This avoids losing source information and makes normalization mistakes reversible.
It also supports future improvements to matching logic without requiring the original observations to be scraped again.

## What is not included yet

The initial schema does not include tables for:

- users
- alerts
- categories
- competitor matches
- recommendations

Those features can be added later after the ingestion and historical tracking pipeline is stable.

## Summary

The initial schema is designed to be small, explainable, and flexible.
It supports the current single-store MVP while leaving room for multi-store comparison and stronger normalization later.
