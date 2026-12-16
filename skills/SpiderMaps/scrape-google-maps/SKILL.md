---
name: scrape-google-maps
version: 1.1.0
client: scrape-google-maps
client_version: "1.1.0"
description: Search Google Maps for businesses and enrich results via SpiderIQ async jobs.
category: data-collection
triggers:
  - find businesses
  - search google maps
  - find restaurants
  - find companies near
  - enrich maps data
requires_auth: false
requires_brand: false
metadata:
  openclaw:
    emoji: "\U0001F5FA"
    primaryEnv: OPVS_PAT
---

# Scrape Google Maps — Local Business Search & Enrichment

**PREREQUISITE:** Read `../opvs-foundation/SKILL.md` first.

## When to Use This Skill

Use **scrape-google-maps** when the user needs local business data tied to a geographic area: finding businesses by type and location, building lead lists from a region, or researching competitors in a specific market.

**Do NOT use this skill for:**
- Extracting emails/content from a known website URL -- use `scrape-website-extract-leads` instead
- Looking up company registration or financial data -- use `lookup-company-data` instead
- Finding a specific person's professional profile -- use `find-people-extract-linkedin-profile` instead

## Job Types

| Type | What It Does |
|------|--------------|
| `spiderMaps` | Searches Google Maps by text (`"dentist in Austin TX"`) or around a point (`latitude` + `longitude` + `zoom`) and returns business listings with name, address, phone, website, rating, reviews, and category |
| `spiderMapsEnrich` | Takes a Google Maps `place_id` from a previous search and returns extended details including hours, review text, photos, and owner responses |

## Expected Processing Times

- **spiderMaps:** minutes, not seconds -- each business is visited one by one, roughly 45-50 seconds per business, so `max_results: 20` takes about 15 minutes
- **spiderMapsEnrich:** 10-30 seconds per place

## What Results Contain

**spiderMaps** results sit under `data.businesses[]` (with `data.query`, `data.results_count` and `data.metadata` beside it). Each business has: name, address, city, region, postal_code, country, phone (plus `phone_e164`, `phone_type`, `phone_valid`), website, rating, reviews_count, categories, coordinates, link, business_status, working_hours, image_url, and the Google Maps place_id.

## Search Modes

`POST /jobs/spiderMaps/submit` takes everything inside a `payload` object:

| Field | Meaning |
|------|---------|
| `search_query` (required) | Text search, e.g. `"dentist in Austin TX"`. With coordinates, send only the keyword (`"dentist"`) |
| `max_results` | 1-100, default 20 |
| `lang`, `country` | Results language (default `en`); country name or ISO code, appended to the query |
| `extract_reviews`, `extract_photos` | Pull review text / photos too (slower) |
| `latitude` + `longitude` | Search around this point. Send both or neither; not with `url`. Results far from the point are dropped |
| `zoom` | 1-21, default 14; only used with coordinates |
| `maps_source` | `maps` (default) or `outscraper` (Outscraper ignores `zoom`) |

The same query at a different point is a new job; the same query at the same point within 24 hours returns the earlier job (`from_cache: true`). `test: true` is only a label -- it still runs on the production fleet.

**spiderMapsEnrich** returns deep details for a single business: everything from the search result plus opening hours, recent reviews with text, photo URLs, and owner response history.

## Anti-Patterns

- Do NOT submit more than 3 Maps jobs at once -- they are resource-intensive and will queue behind each other
- Do NOT set `max_results` above 50 unless the user explicitly needs that many -- it dramatically increases processing time
- Do NOT put the place name in `search_query` when you send coordinates -- the point already says where
- Do NOT send `fuzziq_*`, `store_images` or `validate_phones` -- the worker ignores them (phones are always validated, the first image is always stored)
- Do NOT run enrichment on every result from a search -- ask the user which businesses to enrich first

## Response Guidelines

- Present results as a numbered list with name, rating, phone, website
- Highlight businesses with 4+ stars
- If results include websites, offer to run `scrape-website-extract-leads` for deeper contact extraction
- If results include emails, offer to run `verify-email-deliverability` to validate them
- For enrichment results, lead with hours and top reviews since those are the unique value

## Available Methods

- `submitJob` -- Submit a Google Maps search job
- `submitEnrichJob` -- Submit a Maps enrichment job for a specific place_id
- `getJobStatus` -- Check the current status of a submitted job
- `getJobResults` -- Retrieve the results of a completed job
- `cancelJob` -- Cancel a running or queued job
