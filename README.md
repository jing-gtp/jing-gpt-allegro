# jing-gpt — Allegro Offer Exporter

Version: 1.0.0

## Application Description

jing-gpt is a private Windows-based utility developed for managing and exporting product offer information from the owner's Allegro seller account.

## Main Features

- Read Allegro offer IDs and product titles.
- Export product descriptions and image URLs.
- Retrieve available product parameters.
- Save product information locally in Excel and CSV formats.
- Support product listing analysis and content optimization.

## API Access

The application uses the official Allegro REST API and OAuth 2.0 authorization.

Required permission:

`allegro:api:sale:offers:read`

The application is intended for the account owner's internal use and does not modify listings, prices, orders, or inventory.

## Data Handling

Exported product information is stored locally on the user's computer. API credentials are not published in this repository.

## Purpose

Internal product catalog management and listing optimization for Allegro marketplace sellers.
