# n8n WordPress ACF Automation Workflows

Two practical n8n workflows built and tested locally on Docker to reduce manual data entry for a mobile discovery website (Techsaathi.in).

## Workflows Included

### 1. New Mobile Specs to WordPress ACF
- **File:** `mobile-specs-to-wp-acf.json`
- **Flow:** Form Submission -> Webhook -> Code Node (sort & map fields) -> HTTP Request -> WordPress Custom Post Type (ACF fields)
- **Use case:** Automatically formats and publishes new mobile specifications without manual copy-paste into WordPress.

### 2. Price Update Sync (Scraper -> Google Sheets -> WordPress)
- **File:** `price-update-sheets-to-wp.json`
- **Flow:** Web Scraping -> Google Sheets -> WordPress ACF fields update
- **Use case:** Keeps mobile pricing updated on WordPress directly from a structured Google Sheet.

## How to Use
1. Download the `.json` file from this repository.
2. Open n8n and import the workflow using the Workflow menu -> **Import JSON**.
3. Replace placeholder URLs, Sheet IDs, and add your own WordPress / Google Sheets credentials.

> Note: Credentials, private URLs, and Sheet IDs have been removed before publishing. Built by [github.com/theautom8guy-prog](https://github.com/theautom8guy-prog).
