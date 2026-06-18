# SaleCheck Product Requirements Document (v0.1)

## Problem Statement
Retail stores advertise many products as being "on sale," but shoppers often lack historical price information to determine whether those sales are actually good deals.

SaleCheck aims to provide historical pricing data and simple deal analysis to help users make informed purchasing decisions.

## MVP Scope

### In Scope
* Scrape Fry's weekly ad
* Store product prices and observation dates
* Maintain historical price records
* Search products by name
* View price history for a product
* Label prices as:
  * Good deal
  * Average deal
  * Bad deal

### Out of Scope
* Multiple stores
* User accounts
* Notifications
* Mobile applications
* Coupons and loyalty programs
* Advanced product matching
* AI recommendations

## User Stories

### Product Search
As a user, I want to search for a product so I can find previous price records.

### Price History
As a user, I want to view historical prices so I can determine whether the current sale is a good deal.

### Deal Rating
As a user, I want the application to classify prices as good, average, or bad based on historical observations.

## Non-Goals
SaleCheck v0.1 will not:
* Compare multiple stores
* Provide personalized recommendations
* Send alerts or notifications
* Include a mobile app
* Use machine learning or AI

## Success Criteria
The MVP will be considered successful if:
1. Fry's weekly ad data can be collected repeatedly
2. Historical prices are stored successfully
3. Users can search for products
4. Users can view price history
5. The system can classify current prices using simple deal logic
