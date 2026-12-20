## scrape-google-maps

The starting point for most lead-gen campaigns. Find businesses on Google Maps by text or around a point, then read back their contact details.

### What this skill does

- **`submitJob`** — starts a Maps search and returns a `job_id`. Put the place in the query ("plumbers in Berlin"), or send `latitude` + `longitude` with only the keyword ("plumber") and an optional `zoom`. Language, country, reviews and photos are options on the same call.
- **`getJobStatus`** — says whether the search is queued, running, completed or failed.
- **`getJobResults`** — returns the businesses under `data.businesses[]`: name, address, phone, website, categories, coordinates and place_id, plus photos when you asked for them.
- **`cancelJob`** — stops a search that is queued or running.

Using the SpiderIQ MCP server instead? The same search is the `search_google_maps` tool, from `@spideriq/mcp` 1.112.0 or `@spideriq/mcp-leads` 1.20.0.

### How long it takes

Searches run in the background. A browser visits each business in turn, at about 45 to 50 seconds each, so ask for only as many as you need.

### Typical workflows

- **First discovery** — search a city and a business type, then hand the websites to `scrape-website-extract-leads`.
- **Cover an area point by point** — run the same keyword around several coordinates.
- **Coverage check** — run a small search first, look at what comes back, then decide whether to widen it.

### Limits

`max_results` is 1 to 100 per search, 20 by default. Your workspace's hourly and daily job limits apply.
