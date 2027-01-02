# Directory pages — programmatic SEO from the tenant's own business data

> **REQUIRES — read before you plan.**
> **Package:** `directory_*` ships in **every** universe (kitchen sink · `mcp-publish` default). Floors: `@spideriq/mcp-publish` ≥ 1.43.0 · `@spideriq/mcp` ≥ 1.91.1 · `@spideriq/cli` ≥ 1.73.1 · `@spideriq/core` ≥ 1.76.0.
> **Tools:** `directory_create_category` · `directory_import_from_idap` · `directory_bulk_upsert_listings` · `directory_upsert_listing` · `directory_list_categories` · `directory_list_listings` · `directory_get_category` · `directory_update_category` · `directory_delete_category` · `directory_delete_listing` · `directory_refresh_stats` · `directory_idap_category_values` — **12 tools, and that is the whole family.**
> **Imports past 5,000 rows** (`state`, `cities`, `categories_any`, `after` / `run_id` / `finish`, `directory_idap_category_values`) need the package release that follows this file; an older client sends only the five original filters.
> **Listings are LIVE ON PUBLISH — no deploy.** Rows land, pages render at request time (~60s edge cache). **Deploy only if you changed a Liquid template or the tenant's `directory_base`.**
> **Not sure which universe you are in?** SKILL.md → *Step 0*.


A directory is many pages generated from one dataset: *"Plumbers in Miami"*, *"Plumbers in
Austin"*, one page per business. You author **two** things — a **category** and its **listings** —
and the platform generates every URL, every SEO title, and every `sitemap.xml` entry from them.

Reach for this when the user says: *programmatic SEO*, *a page per city*, *a business directory*,
*local listings*, *"plumbers in {city}"*, *turn our scraped businesses into pages*.

Everything below is **project-scoped**. Bind a project first (`spideriq use <id>`, a
`-w/--workspace`, or an `X-Project-Id` header).

---

## Which shape do you want?

There are **three**, and they are not alternatives to each other so much as three different
answers to *"where does the row live at request time?"*

```
  Does the reader need a CITY in the URL?   ("plumbers in miami")
    │
    ├─ YES ─▶ 1. CATEGORY-FIRST — this file.
    │            /{directory_base}/{category}/{city}/{listing}
    │            Built-in routes, SEO templates, sitemap. No page rows at all.
    │
    └─ NO ──▶ Do you want to author + edit the rows in the CMS?
                │
                ├─ YES ─▶ 2. FLAT. One dynamic_list page over every listing.
                │            collection_type "directory_listings"
                │            → references/dynamic-collections.md
                │
                └─ NO ──▶ 3. LIVE FROM IDAP. No import, no copy, no staleness.
                             collection_type "idap.businesses"
                             → references/dynamic-collections.md
```

**1 and 2 read the same `content_directory_listings` rows** and coexist happily — flat does not
replace nested.

**3 is a different store.** A `dynamic_list` page bound to `idap.businesses` reads
`norm_cli_<tenant>.businesses` **at request time**, tenant-scoped, with all **45** declared fields
available to the template. Nothing is imported, so nothing goes stale and `prune` is meaningless —
but nothing is editable in the CMS either, and:

🔴 **`idap.businesses` has no working per-item URL in default mode.** The list renders; every
default-mode item link 404s. Use authored mode and write your own `href`s, or pick shape 1 or 2 if
you need detail pages. The full rules are in `references/dynamic-collections.md` — read them before
promising a customer shape 3.

| | 1. category-first | 2. flat | 3. live from IDAP |
|---|---|---|---|
| store read at request time | `content_directory_listings` | `content_directory_listings` | `norm_cli_*.businesses` |
| import step | yes | yes | **none** |
| goes stale | yes — see *Staleness* | yes | **no** |
| editable in the CMS | yes | yes | no |
| city in the URL | yes | no | no |
| detail pages | yes | yes | **not in default mode** |
| sitemap entries | automatic | page only | page only |

Not this file: **one** personalised page per prospect at `/lp/{page}/{id}` — that is
`references/dynamic-landing.md`, a different surface with different rules.

---

## The model — it renders a COPY, not IDAP

This is the fact that explains every behaviour below.

```
   norm_cli_<tenant>.businesses          content_directory_listings
   (IDAP — the canonical corpus)   ──▶   (a COPY, owned by the CMS)   ──▶  public pages
                                 import                              render
```

The import **copies rows in**. Public pages then read `content_directory_listings`, and **never
touch IDAP at request time**. Consequences you must design around:

- **A change in IDAP does not appear on the site.** Nothing syncs. There is no scheduler. You
  re-run the import, and the loop is yours to drive.
- **The copy can be edited independently** (`directory_upsert_listing`) — useful, and it means a
  re-import can overwrite an editorial fix.
- **Re-import never removes anything** unless you ask it to. See *Staleness*, below.

### A gallery on a listing

🔴 **An upsert replaces the whole listing.** Every field you leave out is cleared (city, phone, address,
description, `data`, …), except `gallery_id` and `source_job_id`, and a missing `status` publishes it. So read
the listing first and send ALL of it back, with `gallery_id` added:

```
gallery_list                                   # pick a PUBLIC gallery; copy its id
directory_list_listings(category_slug="plumbers", q="Joe's", fields="full")   # add status="draft" for a draft
# take that listing as it is, add gallery_id, and send every field back:
directory_upsert_listing(category_slug="plumbers", slug="joe", name="Joe's", city="Austin", phone="…",
                         address="…", description="…", data={…}, status="published", gallery_id="<id>")
```

The listing's page then shows its pictures. CLI: `spideriq directory listings upsert plumbers --file joe.json --gallery <id>`,
where `joe.json` holds the whole listing as you read it.

- `gallery_id: null` takes it off. Left out, the listing keeps the one it has.
- **422** for a gallery that is unknown, deleted, private, a member's own, or of another workspace. A gallery deleted
  or made private later shows as nothing, never as an error.
- The bulk upsert and the IDAP import never set or clear it: set it listing by listing, a re-import keeps it.
- A gallery of another site of the same workspace is accepted, but that page shows nothing from it.
- A site that saved its own `templates/directory-listing.liquid` keeps that page. Add the pictures to it with
  `{% assign g = listing.gallery_id | media_gallery %}{% gallery_layout items: g, layout: 'grid' %}` and deploy.

---

## Build one

```
directory_create_category(name="Plumbers", slug="plumbers",
  seo_title_template="Best {category} in {city} | Acme",
  seo_description_template="Compare {category} in {city}. Ratings, reviews, hours.")

directory_import_from_idap(category_slug="plumbers",
  categories_any=["Plumber"], state="FL", rating_min=4.0, limit=5000)
```

That is the whole directory. **No publish step** — listings default to `status='published'`.
**No deploy step** — the pages render live.

### The URL shape — four levels, and the prefix is a per-tenant setting

| URL | Renders |
|---|---|
| `/{directory_base}/{category_slug}` | category hub — the list of **cities** that have listings |
| `/{directory_base}/{category_slug}/{city_slug}` | listings in that city, rating DESC then review_count DESC |
| `/{directory_base}/{category_slug}/{city_slug}/{listing_slug}` | one listing — contact, hours, breadcrumbs |
| `/sitemap.xml` | every category with a listing, every city page with **2+** listings, every published listing — automatically (see *The sitemap*) |

**`{directory_base}` defaults to `"directory"` and is renamable per tenant:**

```
template_update_config(directory_base="ls")   →  /ls/plumbers/manchester/acme
```

422 if it is malformed (`^[a-z0-9][a-z0-9-]*$`), a reserved namespace (`blog`, `docs`,
`changelog`, `press`, `newsroom`, `f`, `lp`, `api`), or collides with an existing page slug or a
collection `route_base`. **Renaming is SEO-safe**: the old `/directory/...` URLs keep serving as
permanent **301** redirects to the new prefix, and `sitemap.xml` switches to advertising only the
new one. A published CMS page at slug `<directory_base>` renders in place of the built-in hub.

#### The sitemap — what it lists, and how it splits

Nothing to set: the sitemap follows the listings. What it carries:

- **Only pages worth indexing.** A category with no published listing and a city page with
  **one** listing (a thin page) are left out; the listing itself stays listed. Drafts and
  archived listings never appear.
- **Only the site's main domain.** Entries follow the domain's project. A project with its
  own verified domain lists on that domain; its `*.sites.spideriq.ai` host (and any other
  host) answers an empty sitemap. With no domain of its own, the `*.sites` host lists.
- **Nothing on a noindex site.** `index_site=false`, a site-wide `noindex`, or robots.txt
  `Disallow: /` → an empty sitemap.
- **True dates.** A listing's `<lastmod>` moves only when its content changes; re-importing
  the same data leaves it alone.
- **Past 45,000 addresses it becomes an index** at the same `/sitemap.xml`:
  `/sitemap-pages.xml`, `-posts`, `-docs`, `-press`, `-courses`, `-collections`,
  `-directory` (categories + city pages) and `/sitemap-listings-1.xml`, `-2`, … Each
  listing keeps its file for life (a fixed number), so new listings fill the newest file.
  Nothing needs resubmitting in Search Console.

Removing a page from the sitemap does not de-index it; a thin city page stays reachable by
its links.

#### On a domain your own app serves (a Next.js site)

When the site's pages come from its own app (a startup's Next.js Worker) rather than our
renderer, SpiderIQ still writes its `sitemap.xml`, `robots.txt` and `llms.txt` — in the app's
addresses, on the app's domain. Three steps:

1. **Add the domain as "served by your own app"**: dashboard **Domains ▸ Add domain ▸ Your own
   app**, or `POST /api/v1/dashboard/content/domains/own-app {"domain": "thegusto.app"}`. Add the
   TXT record it gives you (`_spideriq-verify.thegusto.app` = the token), then **Verify** (or
   `POST /domains/thegusto.app/own-app/verify`). Nothing changes in Cloudflare: your app keeps
   serving the domain. It counts toward the plan's domain limit. A domain already connected the
   ordinary way must be removed first.
2. **Tell us your addresses**: **Directory ▸ Settings ▸ Your app's addresses**, or
   `PUT /api/v1/dashboard/content/directory/url-patterns`:

   ```json
   {"patterns": {"listing": "/l/{slug}-{public_id}", "category": "/c/{category}",
                 "state": "/us/{state}", "city": "/us/{state}/{city}"}}
   ```

   | Placeholder | Writes | Kinds |
   |---|---|---|
   | `{slug}` | the listing slug | listing |
   | `{public_id}` | the listing's permanent id — **required** in `listing` | listing |
   | `{category}` | the category slug — required in `category` | all but state |
   | `{state}` | the state, lower case (`il`) — required in `state` | listing, state, city |
   | `{city}` | the city alone, as a web slug (`chicago`, `saint-jerome`) | listing, city |
   | `{city_slug}` | our city slug (`chicago-il`) | listing, city |

   Each pattern starts with `/`; `city` holds `{city}` or `{city_slug}`. A kind you leave out
   is not listed. With no patterns set nothing changes anywhere.
3. **Hand the three files to us** from your app, with your domain in `X-Content-Domain`
   (a plain rewrite cannot add the header; a route handler can):

   ```ts
   // app/sitemap.xml/route.ts — same for /sitemap-[file].xml, /robots.txt, /llms.txt
   export async function GET(req: Request) {
     const path = new URL(req.url).pathname;               // /sitemap.xml, /sitemap-listings-1.xml, …
     const r = await fetch(`https://spideriq.ai/api/v1/content${path}`,
       { headers: { "X-Content-Domain": "thegusto.app" } });
     return new Response(r.body, { status: r.status,
       headers: { "Content-Type": r.headers.get("Content-Type") ?? "application/xml" } });
   }
   ```

The sitemap then lists `https://thegusto.app/l/pure-fuego-b4pcc7k`, one per published listing,
with your categories, states and cities (a city page with one listing is left out), and the
45,000 split rules above. Your app must answer every address it is given: **we write the
addresses, your routes serve them.** `llms.txt` gains a *Directory* section — categories with
counts, states, the top 50 cities, in the same addresses, never every listing. Settings
`extensions.llms_txt.directory_section = false` turns it off; a site SpiderIQ serves can turn it
on with `true`. The domain is the site's main host for these files, and `X-Content-Domain`
with it reads only **public** data: a member's session still has to belong to the site.
It is also the site's **one indexable host**: its sitemap lists your home page and the
directory even when the SpiderIQ site is noindex, its `llms.txt` holds only those (no pages,
posts or docs, no `llms-full.txt`), and the SpiderIQ host's sitemap stays empty.

#### 🔴 The rename is NOT atomic. Deploy in the same breath as the flip.

`directory_base` is read from **two stores that propagate at different speeds**, and the gap
between them is a live SEO hazard, not a cosmetic lag:

```
  template_update_config(directory_base="ls")
        │
        ├──▶ content_template_configs.directory_base   (a DB column)
        │      the API + /sitemap.xml read this        ── INSTANT
        │
        └──▶ _config.json in Workers KV
               the RENDERER reads this                 ── DEPLOY-TIME ONLY
```

Measured on a throwaway tenant, 2026-09-04: with the column flipped and no deploy yet,
`/sitemap.xml` advertised **13 `/ls/` URLs, every one of which 404'd**, while `/directory/` still
served 200. A deploy closes the window; nothing closes it on its own and nothing warns you.

**So: flip and deploy as one operation.** If a deploy is failing, do not flip — you would be
handing Google a sitemap full of 404s for as long as the outage lasts.

⚠️ **Verifying the flip has its own trap.** Public directory routes carry
`cache-control: public, s-maxage=60`. A `/ls/` path you probed *before* the flip is a cached 404,
and re-probing it straight after the deploy returns that cached 404 — which reads exactly like
asymmetric routing. **Wait out the 60s TTL before believing a 404 on a path you already touched.**

### 🔴 `{city}` is not yours to set

`city_slug` is **derived server-side** from each listing's `city` + `state`
(`'Miami Beach'` + `'Florida'` → `miami-beach-florida`). There is no city field on a category and
no way to pass a city slug.

**So: never create one category per city.** One category spans all its cities — that is what the
hub page is. `directory_create_category(name="Plumbers in Miami")` is the classic wrong turn; it
produces a directory with one city per vertical and no hub worth having.

**Two ways the derivation bites, both measured on live tenant data (2026-09-04):**

- **An inconsistent `state` splits one city into two pages.** `city_slug(city, state)` is faithful,
  so `New York` stored once as `NY` and once as `New York` yields **both** `new-york-ny` and
  `new-york-new-york` — two live pages, each with its own listings, competing for one city. Five
  cities in the production corpus are split this way. **Canonicalise `state` upstream, before the
  import**, not after; merging two slugs afterwards changes live URLs.
- **A listing with an empty `city` appears on NO city page at all.** It produces no `city_stats`
  row, so the hub never lists it and no city page contains it. It is still in
  `directory_list_listings` and still reachable by its own URL — so a check that walks city pages
  will not find it. **Absence of a page is not absence of a listing.** Audit with
  `directory_list_listings` and compare against the hub, never the other way round.

### SEO templates render server-side — and ship to Google

`seo_title_template` / `seo_description_template` accept `{category}`, `{city}` and `{listing}`.
They are rendered on every public directory read **and** they generate the `<title>` /
`<description>` of every `sitemap.xml` entry the category contributes.

🔴 **A placeholder typo therefore ships to search engines, not just to a page.** Read one rendered
listing back before you import 5,000.

---

## Getting listings in

### From the tenant's own IDAP corpus — one call

```
directory_import_from_idap(category_slug="plumbers",
  categories_any=["Plumber", "Plumbing service"],  # any of these businesses.categories values
  state="FL",                    # "FL" or "Florida": the directory's own state rule
  city_exact="Miami",            # an exact town; cities=[...] for several
  country_code="US",             # ISO-2, from the code, the country name or the address
  rating_min=4.0,                # inclusive
  limit=5000,                    # one page; hard cap 5000
  dry_run=True)                  # read the plan first; see below
```

| filter | matches | note |
|---|---|---|
| `categories_any` | a business with **any** of the values in `categories[]` | exact values: list them with `directory_idap_category_values(contains="plumb")` (counts, biggest first, ≤ 500). `category_filter` is the one-value form. |
| `state` | `region`, after the same normaliser a listing's `state` gets | `"Illinois"`, `"IL"` and `"il"` reach the same rows |
| `city_exact` / `cities` | `city` exactly | pair with `state`: there is a Springfield in many states |
| `city` | `city` as a **substring** (ILIKE) | `"Chicago"` also matches *Chicago Heights*; the dry run warns when it spans several places |
| `country_code` | the derived country (`lead_country_code_v1`) | the corpus often leaves the raw `country_code` empty and fills `country`: the old raw match found **none** of those |
| `rating_min` | `rating >=` | inclusive |

Every filter reads an index and each page runs under a 10-second time limit.

Reads `norm_cli_*.businesses` **directly** — no scheduler, no sync pipeline, no export step, no
external call. It carries **every declared column** through: the typed columns land on
`content_directory_listings`, everything else lands in the listing's `data` JSONB. It returns
`{created, adopted, updated, collided, collapsed, created_listings, adopted_listings,
collided_listings, upserted, inserted, pruned, failed, failures, source_rows, affected_cities,
source_schema, fields_mapped, filter, sync_log_id, run_id, page, next_after, truncated,
prune_skipped_reason?, hint?}`.

**Run it with `dry_run=true` first.** The dry run makes the same plan against the same rows and
returns the same counts and lists (uncapped), plus `existing_listings`, `existing_unbound`,
`items` (each business it would load, with its city, region and categories) and `warnings`, and
writes nothing — no listing, no sync log, no prune. Read `collided` and the `items`' places before
the real run.

**Logo and social links.** The import also reads each business's website row
(`norm_cli_*.domains`, joined on `businesses.domain`) and writes three `data` keys:

| key | what |
|---|---|
| `data.logo` | `{url, confidence, width, height}`: the crawl's logo, only when it passed the check below |
| `data.social` | `{facebook, instagram, twitter, tiktok, youtube, linkedin}`: the business's own profiles, each `https://<platform>/<account>` |
| `data.logo_check` | the measurement (`{url, ok, reason, width, height, sha256}`), so the next import reuses it instead of fetching the image again |

A logo is kept when the URL answers an image (5 s, 2 MB, SSRF-guarded), its short side is at least
96 px, its long side at most 6× its short side and at most 1,024 px (4,096 px when the crawl rated
it `high`), it is not a known builder mark, and the same image is not on 3+ other businesses in the
run. Social links drop sharing and intent pages, builder, booking and vendor accounts (wix, bolt,
squarespace, jotform …), `profile.php` with no id, `/2008`-style paths and hosts outside the
platform. A business with no website domain, or a domain another business shares (a chain's
`stores.petco.com`, a `facebook.com` "website"), gets neither: never a guess. The answer's `brand`
counts all of it (`logo_candidates`, `logos_kept`, `logos_dropped` by reason, `social_listings`,
`no_domain`, `shared_domain` …); a dry run fetches no image and counts candidates only. Listings
imported before: `python -m scripts.directory_fill_brand_assets --client <cli> [--measure | --apply]`
in the api-gateway container fills the same three keys and nothing else.

### More than 5,000 businesses — pages and a run

One call reads one page, at most `limit` (≤ 5,000) businesses, in id order. When more match, the
result says `truncated: true` and carries `next_after`. The first page also opens a **run** and
returns its `run_id`:

```
page 1   {filters…, limit}                 → run_id R, next_after A1, truncated: true
page 2   {after: A1, run_id: R, limit}     → next_after A2, truncated: true
  …      (the filter is fixed at page 1; a page sends only after + run_id)
last     {after: An, run_id: R, limit}     → next_after null, truncated: false
finish   {run_id: R, finish: true, prune?} → pruned, prune_skipped_reason?
```

Every business is read exactly once, however the pages are spaced; a page sent twice with the same
`after` is a retry, not a skip. `finish` reads no page: it closes the run, archives (with `prune`)
and refreshes the city stats.

**A 300,000-business category** — walk it state by state, one run per state, so each run stays
small and its prune stays inside its state:

```
for state in ["AL", "AK", …, "WY"]:
    r = directory_import_from_idap(category_slug="restaurants", state=state,
          categories_any=[…], limit=5000, dry_run=True)        # read items + warnings
    r = directory_import_from_idap(category_slug="restaurants", state=state,
          categories_any=[…], limit=5000)                       # page 1, opens the run
    while r.next_after:
        r = directory_import_from_idap(category_slug="restaurants",
              after=r.next_after, run_id=r.run_id, limit=5000)
    directory_import_from_idap(category_slug="restaurants",
          run_id=r.run_id, finish=True, prune=True)             # archive what left, in that state
```

The CLI prints the next `--after` / `--run-id` after each page; the dashboard walks the pages
itself.

A second import of the same category while one is running is refused (HTTP **409**); it is never
raced.

**"Every declared column" is a generated set, not a hand-written list — and you can read it.**

```
GET /content/data-sources          →  idap.businesses · is_servable: true · 45 fields
```

Those 45 field ids come from one generated manifest that every consumer derives from — the
registry, the merge tags, the importer and the renderer — with a CI gate that fails the build when
they drift apart. Practical consequence for you: **a column added to the corpus reaches this
importer without anyone editing a list**, so do not assume the field set is whatever this file
happens to name. Read `/content/data-sources` and check `fields_mapped` in the import's own
response.

⚠️ **Field ids are not column names.** Four ids are frozen for compatibility — `category`, `city_slug`,
`phone`, `review_count` — and are addressed by *those* names regardless of what the underlying
column is called. Bind to the declared id.

If the tenant has never run SpiderMaps there is no `norm_cli_*` schema; the response's `hint`
explains the workaround rather than failing silently.

### From anything else — bulk upsert

```
directory_bulk_upsert_listings(category_slug="plumbers", listings=[
  {name, slug?, city, state?, description?, phone?, email?, website?, rating?,
   review_count?, address?, latitude?, longitude?, data?, status?, source_job_id?}, ...])
```

Use this for a hand-built list, a third-party feed, an Airtable view — any **non-IDAP** source.
Set `source_job_id` when you have one so provenance is auditable.

**5000 listings per call.** Paginate above that; larger single calls risk a transaction timeout.

### 🔴 Which listing is which — the IDAP import keys on the BUSINESS, bulk upsert on the SLUG

**`directory_import_from_idap`** binds each listing to its IDAP business (`business_id`, unique
per category). Same-name stores are separate listings — before this, every same-name store in a
category collapsed into one and the rest were lost with no error (GunGuard: 92 of 4,604). For each
business the import does exactly one of:

| | when | the slug |
|---|---|---|
| **updated** | a listing is already bound to this business | kept — set once, never rewritten; a rename changes the name, not the URL |
| **adopted** | a listing with **no** business (bulk-upserted, hand-made) is clearly the same store: its `data.google_place_id` or `data.external_id` equals the business's place id; else the same name + city + state (lowercased, trimmed, state canonicalised) — **one to one only** | kept, so live URLs keep their words |
| **created** | neither | new: `name-city-st` — `&` → `and`, apostrophes dropped, accents transliterated, the city not repeated when the name ends with it, ≤ 80 chars; a clash in the category adds `-2`, `-3` in business-id order |
| **collided** | the business, or the row, has **more than one** candidate | **nothing is written**; `collided_listings` names the business and its candidate slugs. Resolve by hand. |

A name + city + state match is refused when both sides carry place ids and they differ: that is
two stores with one name.

**An updated or adopted listing keeps what it has.** The import never clears a listing:

- **`description`** is replaced only when the business brings a non-empty one; otherwise the
  listing keeps its own.
- **`data`** is merged, never replaced. The listing's own keys stay (`seo`, `photo`, `hours`,
  whatever you stored); the import's keys are added and win on conflict; but an empty import value
  (`null`, `""`, `[]`, `{}`) never replaces a filled one. `data.raw` is the import's, replaced whole.

**`directory_bulk_upsert_listings`** and **`directory_upsert_listing`** keep their old rule: the
unique index **`(category_id, slug)`**, re-running UPDATEs the same slug. They never set a business.

There is **no `external_id` column** and **no `on_conflict` parameter**. If you want provenance
from a non-IDAP source, put its record id in **`data`** (`data.external_id` is what adoption reads),
or use **`source_job_id`**.

⚠️ A listing slug is unique **per category**, not per tenant. Two categories may legitimately hold
the same slug.

### Every listing has a `public_id` — the part of its address that never changes

Every listing, however it was written, gets a **`public_id`**: the type letter `b` + 6 random
characters from `23456789bcdfghjkmnpqrstvwxyz`, e.g. `bk7q2xd`. Postgres draws it (column default),
it is never sequential, never changes and is never reused. Every listing read returns it.

```
GET /content/directory/listings/by-id/{public_id}     →  {listing, category, seo}
GET /content/directory/listings?google_place_id=ChIJ…  →  the one store with that place id
```

The by-id body carries the parts a site builds its own address from — `public_id`, `slug`,
`category_slug`, `city_slug`. SpiderIQ builds no site path. The pattern (owner, 2026-12-07): words
first, code last — `/l/{slug}-{public_id}`, e.g. `/l/bass-pro-shops-springfield-mo-bk7q2xd`; the
site reads the code from the last 7 characters and answers a 301 when the words differ. A code not
of that shape is a 404 before any query. `directory_list_listings(google_place_id=…)` is the agent
form of the place-id lookup (a claim link).

---

## Build a site without downloading everything

🔴 **Never list every listing in a page.** Whole-site facts come ready-made in two answers;
a page lists only the one page a visitor is on.

| The page needs | Call | Agent / CLI |
|---|---|---|
| Totals, the category list, the state list, the city list (home, category, state, city pages, llms.txt) | `GET /content/directory/summary` | `directory_summary(domain)` · `spideriq directory summary <domain>` |
| Every map pin (a map, a sitemap of listing URLs) | `GET /content/directory/points[?category=a,b&state=TX]` | `directory_points(domain, category?, state?)` · `spideriq directory points <domain>` |
| The listings on this page | `/content/directory/listings?…&page=N` (or the city page), one page | `directory_list_listings` |
| One store | `/content/directory/listings/by-id/{public_id}` | |

`summary` answers `{version, totals: {listings, categories, cities, states}, categories: [{slug,
name, listing_count, city_count}], states: [{code, name, listing_count, city_count}], cities:
[{city, city_slug, state, listing_count, avg_rating, categories}]}`, counted from the published
listings each time the directory changes (never from the stored counters). `points` answers
`{version, fields, total, points}`, each row `[public_id, slug, name, category_slug, lat, lng,
rating]`, every published listing, no paging. Both are gzipped and carry an `ETag`: send it back
as `If-None-Match` and an unchanged directory answers **304** with no body.

**The walk guard** (`DIRECTORY_WALK_GUARD_MODE`, today `log`): every directory call is counted
per site per hour. On the list doors a `page` past **5** or a `page_size` past **100** is over the
limit, and so is a site past **20,000 list calls or 2 GB a day** (a warning to the platform) or
**60,000 calls or 6 GB** (the cap). In `log` nothing is refused; once `enforce` is switched on the
first answers 400 `directory_page_too_deep` and the cap answers 429 `directory_budget_exceeded`
with `Retry-After` to 00:00 UTC. `summary`, `points` and single-listing reads never count against
the budget. Build on `summary` + `points` + one page per page and none of this is ever reached.

A site — the renderer, or a startup's own Worker — asks for the page it is drawing, never the
whole directory. Every option below is on the public door
`GET /content/directory/listings` (the site's domain picks the tenant); `q`, `search`, `near`,
`radius_km`, `sort`, `min_rating`, `min_reviews`, `after` and `fields` are also on the city
page `GET /content/directory/categories/{category}/cities/{city}`. The agent form is
`directory_list_listings` (same names) and the CLI form `spideriq directory listings list`
(`--near`, `--city-slug`, …). **With no option set every door answers exactly as before.**

| The page | Ask for |
|---|---|
| A name box | `?q=bass` — name contains it, case ignored, **3–100 characters** (2 is a 422) |
| A search box | `?search=glock pickup` — **every** word must be somewhere in the listing: name, city, state (code or full name), address, description, category name, ZIP, and `data`'s `services`, `subtypes`, `categories`, `category`, `secondary_categories`, `brands`, `seo.local_tags`, `seo.short_description`, `seo.summary` (top of `data` and `data.custom`). Never `data.raw`, enrichment, phone, email, website. **2–100 characters** (1 or 101 is a 422) |
| A location box | `?location=houston tx` — split on spaces and commas, **every** part must be in the city, the state code or full name, or the ZIP (`data.postal_code`). **2–100 characters**. Combines with `search` |
| "Near me" | `?near=37.21,-93.29&radius_km=25` — nearest first, each with `distance_km`. `radius_km` at most **200** (default 25; 201 is a 422), `page_size` at most **50** |
| A state page | `?state=MO` (or `Missouri`) |
| A city page by slug | `?city_slug=springfield-mo` — the same slug the city pages use |
| Several categories / all but one | `?category=plumbers,electricians` · `?exclude_category=roofers` |
| Best first | `?sort=-rating` · `-reviews` · `name` · `-name` · `rating` · `reviews` · `distance` (needs `near`). Listings with no rating or no reviews come **last** in either direction. A 4.0 / 1,024 from Google's compact answer is dropped as not real: no rating, so it sorts last |
| Only good ones | `?min_rating=4&min_reviews=10` |
| A map | `?fields=points` — only `id`, `public_id`, `slug`, `name`, `category_slug`, `latitude`, `longitude`, `city`, `state`, `rating`, `review_count` (+ `distance_km`) |
| Only what the map shows | `?bbox=-95.8,29.5,-95.0,30.1` — `minLng,minLat,maxLng,maxLat`, edges included; at most **5 degrees** wide and tall (wider: `state=` + `fields=points`); not with `near` |
| A list of cards | `?fields=summary` — drops `description`, `enrichment`, `data.seo` and `data.logo_check`; adds `photo_url`: one photo (`data.photo`, else `data.custom.photo`, `data.image_url`, `data.thumbnail_url`, the first of `data.images`, `data.custom.logo`) or `null`; `logo_url` + `logo_confidence`: the business's checked logo (`data.logo`) or `null`; `social`: its own profiles `{facebook, instagram, twitter, tiktok, youtube, linkedin}` (`data.social`) or `null` |
| Counts beside each filter | `?facets=category,state,city` — see *Filter counts* below |
| One kind of food (a Google category) | `?google_category=pizza-restaurant` — any of several, comma-separated (at most 20): Google's exact text (`Pizza restaurant`) or its slug, as the `google_category` facet gives them. Reads `data.categories`; an unknown value is 0 rows, not an error. Also on `/content/directory/points` and the `directory` data source |

**Filter counts.** `facets=` takes any of `category`, `state`, `city` and adds
`"facets": {"category": {"values": [{"value", "label", "count", "is_exact"}], "is_exact", "has_more"}}`.
Each facet counts the listings that match every OTHER option you sent — the `category` facet
ignores `category=`, `state` ignores `state=`, `city` ignores `city_slug=` and `city=` — so
"Rifles (12)" stays true while a visitor has another category ticked. The 25 values with the most
listings come back, largest first (`has_more: true` means there are more). A `city` value is the
city page slug, with `label` = the city and its `state`. Counting stops at 10,501 matching
listings: past that every count of the facet carries `is_exact: false` — narrow with `state=` or
`city_slug=` for exact counts. Not with `updated_since`.

**Counts per kind of food.** `facets=google_category` counts each listing's Google categories
(`data.categories`, the import's copy; Google's main one is first) the same way, ignoring
`google_category=`. A value is Google's text, with `label` = the same text and `slug` = the
text as an address word (lower-case, every run of other characters one `-`: `Fast food
restaurant` → `fast-food-restaurant`). Link a count with `?google_category=<slug>`: its `total`
is the count. Every category a listing has is counted, so the counts can add up to more than the
listings. At Gusto's size (8,480 listings) the whole-site count takes about a quarter of a second;
narrowed by a city it costs what the city facet does. A Liquid site shows it as a "Kind" list on
its search page with `extensions.directory.google_category_facet: true` (the label is
`words.label_google_category`, default `Kind`).

**Paging.** A page with any of these options carries `total`, `total_is_exact` and
`next_cursor`. `total` is counted up to **10,501** and then stops: `total_is_exact: false` means
*at least* that many. To walk further, send the previous page's `next_cursor` back as
`after=` with the same options — every row comes exactly once, at any depth, and `page=` must
stay out (a 422 says so). `page=` alone still works; on `/listings` it stops at an offset of 10,000. A cursor
is tied to its sort: a cursor from `sort=name` sent with `sort=-rating` is a 422 — start over.

**Keeping a copy in step.** A site that caches the directory does not re-download it:

```
GET /content/directory/listings?updated_since=2026-12-01T00:00:00Z&page_size=200
  → listings: every listing that changed since, oldest change first
    removed:  [{public_id, slug, category_slug, removed_at, reason}]   reason = deleted | category_deleted | archived
    next_cursor → send as after= until it is null
```

Save the time you started the walk and send it as `updated_since` next time. Deleting a listing
or a whole category fills `removed` (a draft that was never public is not listed). With
`updated_since` only `category`, `exclude_category`, `fields`, `page_size` and `after` may be
added; anything else is a 422. `bbox` and `facets` are on `/listings` only, not the city page.

**Search and the content key.** Once `CONTENT_DATA_KEY_MODE=enforce`, a caller without a `site` or
`external` key sees only name, city, state and address of a listing, so its `search` matches only
those, and its `location` only city and state (the ZIP lives in `data`). For the same reason its
`google_category` facet is empty and its `google_category=` matches nothing. `photo_url` is `null` and a
point's `rating` is `null` for such a caller. `q` is unchanged: name only.

Every read is capped at 5 seconds on the server; a refused option is a **422** whose
`error.what_you_sent` names the option.

---

## Staleness — the thing that will bite you

🔴 **Both import paths are an UPSERT and NEITHER REMOVES ANYTHING.** A business deleted from IDAP
leaves its **old listing published forever** — and every re-import drifts the category further from
its source. Nothing errors. The stale listing just
keeps serving.

**The fix, and it is OFF BY DEFAULT:**

```
directory_import_from_idap(category_slug="plumbers", ..., prune=True)
```

`prune` **archives** (`status='archived'` — never deletes; reversible with
`directory_upsert_listing`) every listing the import **owns** (it carries a business) whose business
the import's own result set did not produce. A bulk-upserted or hand-made listing, and one the
import could not adopt (`collided`), is never the importer's to archive.

🔴 **A filtered prune is accepted only on a run's `finish`** (HTTP **422** otherwise). A prune on
one page of a state filter would archive every listing in every other state. On `finish` it reaches
only the run's **area** — the `country_code`, `state`, `cities` and `city` it filtered on, matched
against each listing's own columns. `categories_any` and `rating_min` do not narrow the area:
inside it, the category ends up holding exactly what the run produced. `finish` with `dry_run`
returns `would_prune` and archives nothing. An unfiltered single-page call may still send `prune`.

**It refuses rather than guess**, and names which in `prune_skipped_reason`:

| reason | why refusing is correct |
|---|---|
| `source_returned_no_rows` | an empty result is far more often a filter that matched nothing than a category that genuinely emptied. Pruning there would archive **everything**. |
| `source_truncated_at_limit` | (single call, no run) the SELECT hit `limit`, so "absent from this page" is a pagination artefact. Walk the pages and prune on `finish`. |
| `run_not_finished_walking` | `finish` came before the last page: what the run did not reach is not gone. |
| `another_run_wrote_meanwhile` | another import of the category wrote while this run walked; its listings would read as "not produced". Re-run when it is done. |

🔴 **A refusal is an ANSWER, not a transient error.** `pruned: 0` with a reason is the correct
result; re-running unchanged refuses identically. Change the inputs, do not retry.

### Three ways to re-run the import — same operation, three doors

| Surface | Call |
|---|---|
| **MCP** | `directory_import_from_idap(category_slug, {state, city_exact, cities, categories_any, category_filter, country_code, city, rating_min, limit, after, run_id, finish, prune, dry_run})` · `directory_idap_category_values(contains)` |
| **CLI** | `spideriq directory listings import-from-idap <category-slug> --state IL --categories-any "Plumber" --limit 5000 --dry-run`, then the printed `--after … --run-id …` per page, then `--run-id … --finish --prune` · `spideriq directory idap-categories --contains plumb` |
| **Dashboard** | **Content Studio → Directory** (sidebar, between *Collections* and *Docs*) → open a category → the **Import from IDAP** tab: state, exact city, country, city substring, `rating_min`, page size, a category picker (*Find* lists the tenant's values with counts), **Preview (dry run)** and **Import from IDAP**, which walks every page and finishes the run (the prune box applies on the finish). The sibling tab is *Paste JSON*. |

⚠️ The dashboard tab only mounts on a category that **exists** — a category editor opened on a
missing slug early-returns to a not-found state before the import panel renders. Create the
category first.

There is **no scheduler on any of the three.** Re-running is a decision someone makes.

---

## Counts and stats — two similar names, two different numbers

```
directory_refresh_stats()
```

Rebuilds the **`city_stats` materialized view** — the per-(category, city) rollup that hubs and
city pages read to know which cities exist and how many listings each holds.

🔴 **It does NOT recompute a category's `listing_count`.** That column lives on the category row
and is maintained by the **write** paths only (single and bulk upsert, import, prune,
delete-listing). Nothing recomputes it on demand and this tool will not. For counts a site shows,
read `GET /content/directory/summary`: it counts the published listings themselves.

You rarely need `directory_refresh_stats` at all — every write path refreshes `city_stats` itself.
Reach for it when a hub or city page shows a stale city list after a change made outside the normal
write path.

---

## Customising the look

Three Liquid templates back the three public routes. Override any of them with `template_upsert`:

| Route | Template |
|---|---|
| category hub | `templates/directory-category.liquid` |
| city page | `templates/directory-city.liquid` |
| listing detail | `templates/directory-listing.liquid` |

They read `listing.*` (the typed columns) and `data.*` (whatever you stored in the listing's `data`
JSONB). A template change **needs a deploy**; a listing change does not.

What an IDAP import puts in `data`: every business column that is not a typed column, under its
field id (`category`, `images`, `tagline`, `google_place_id`, …). The jsonb columns arrive as
**objects**, not JSON text: `data.raw` (the provider's full record) and `data.working_hours`
(`data.working_hours.Monday`). Keys you stored yourself sit beside them and survive re-imports.

🔴 **`data.raw` is the source record only.** A business's `raw` can also hold what the CRM wrote
into it (top-level `crm_*` keys: a lead's email, its score, pain points). The import never copies
a `crm_*` key into a listing, and every public directory read leaves one out even if an older
listing still stores it; only the workspace's own dashboard read shows the stored row as it is.
Never put lead or contact data in a listing's `data`: a listing is a public page.

🔴 **Merge tags do NOT work here.** `{{ first_name }}`, `{{ company_name }}` and the rest are
`/lp/` **lead-scoped only** — they are built from a lead resolved by the `/lp/{page}/{identifier}`
routes, and on every other route, directory pages included, they resolve to the canonical empty
shape. On a directory page they render as empty strings, silently. Use `listing.*` / `data.*`.

⚠️ **An override is a copy, and it shadows.** A tenant holding an override of one of these files
keeps serving its own version after a platform template fix — including when the override is a
byte-identical copy of the old default. Check the tenant's templates before promising a fix reaches
their site.

---

## A finder site — search, near me, a map, brands; restyled by settings

The default theme turns a directory into a finder (*"gun ranges near me"*, *"groomers in
Austin"*). **A site restyles it with settings, never with a template:** every niche word, number
and link lives in the site settings under `extensions.directory`
(`content_update_settings({extensions: {directory: {...}}})`). The pages below are **live on
publish** once the platform renderer carries them; a settings change needs no deploy.

| Address under `/{directory_base}` | Template | What it shows |
|---|---|---|
| `/` (when no CMS page owns it and the site has categories) | `directory-home.liquid` | search box, categories, popular searches, "how it works" |
| `/search?search=…&location=…` | `directory-search.liquid` | results, filters with counts, sort, page links |
| `/near?near=37.21,-93.29` | `directory-near.liquid` | the closest listings; a "use my location" button |
| `/map` | `directory-map.liquid` | a map; "search this area" redraws it for the box on screen |
| `/state/{code}` · `/state/{code}/{city}` | `directory-state.liquid` | one state, or one city in it, every category |
| `/brands` · `/brands/{slug}` | `directory-brands.liquid` · `directory-brand.liquid` | the brands you listed; the listings that mention one |
| `/l/{slug}-{public_id}` | none | a short link: a **301** to the listing's page |
| `/list-your-business` | `directory-list-your-business.liquid` | the site's signup form |

🔴 **Those seven words are taken.** `search`, `near`, `map`, `brands`, `state`, `l` and
`list-your-business` are page addresses, so `directory_create_category` refuses them as a slug.

**The three original pages** (category, city, listing) change **only** once `extensions.directory`
is set: then they gain sort and filters, page links, a map, opening hours and nearby listings.
With no settings they render byte for byte as before.

**What `extensions.directory` takes** (the server refuses an unknown key, an over-long value, an
off-site link):

| Key | What it is | Default |
|---|---|---|
| `words` | Any of 57 texts: `listing`/`listings` (*"gun range"*/*"gun ranges"*), `hero_title`, `search_placeholder`, `near_button`, `brand`/`brands`, `list_title`, `disclaimer`, … Placeholders `{listings}` `{listing}` `{state}` `{city}` `{count}` `{category}` `{brand}` `{site}`. A word the renderer does not read is a 422 that lists every valid one. | neutral ("business", "Find a local business") |
| `category_labels` | `{"ranges": "Gun ranges"}` — a label per category slug | the category's name |
| `brands` | `["Glock", {"name": "Sig Sauer", "slug": "sig", "search": "sig sauer"}]` (≤ 500) | none: no brand pages |
| `hero_chips` · `popular_searches` | quick links on the home page (`href` = a path on this site) | none |
| `how_it_works` | ≤ 6 `{title, text}` steps | none |
| `page_size` · `near_limit` · `near_radius_km` · `nearby_on_listing` | 1–50 · 1–50 · 1–200 · 0–12 | 24 · 30 · 50 · 6 |
| `distance_unit` | `km` or `mi` | `km` |
| `map` | `{tile_url (https), attribution, center: [lat, lng], zoom 1–18}` | OpenStreetMap tiles |
| `signup_form_id` | the SpiderFlow form "list your business" embeds (the forms door) | none: the page says requests are not open yet |
| `enabled` | `false` turns every setting off again | — |

**Visitor options.** Every finder page reads search, filters, sort, map box and paging from the
address bar (`?search=`, `?location=`, `?near=`, `?radius_km=`, `?bbox=`, `?category=`,
`?state=`, `?city_slug=`, `?min_rating=`, `?sort=`, `?page=`, `?after=`, …). Each passes the
same rule as the door before it is sent; a value the door would refuse is **dropped**, never sent,
so a typo in a visitor's URL still renders a page. Route values (the category and city in the
path) always win. Around a point (`near=`) a page asks at most **50** listings.

### The same thing as marketplace parts

For a site built from pages and parts rather than the theme, eight global parts do the same job.
Insert one with `page_insert_section({page_id, component_slug, props})` like any `sys-*` part.

| Part | It is | Reads |
|---|---|---|
| `sys-directory-search` | search box (what + where); `action` = the page that shows results | — |
| `sys-directory-results` | the results list, count, page links, a photo or a lettered tile | the `directory` source, + visitor options |
| `sys-directory-filters` | category / state / city / rating / sort, with counts | the facet counts the results part asked for |
| `sys-directory-card` | the three best-rated listings, as cards | the `directory` source |
| `sys-directory-profile` | one venue: photo, rating, address, hours, call / directions / website | the `directory` source (`full`) |
| `sys-directory-map` | a Leaflet map, pins, "search this area" | the `directory` source (`points`) |
| `sys-directory-near-me` | "use my location" → `?near=` on `action` | the browser's location, asked on click |
| `sys-directory-list-your-business` | steps + the signup form | `signup_form_id` (or the `form_id` prop) |

A bound part's own filter, sort and limit **win** over the visitor's: pin `category` in the block's
binding and a visitor cannot change it. The `directory` source is also a plain data source
(`list_data_sources`, `list_data_source_items({source_id: "directory", …})`); without a key it
serves the display fields, trimmed, never refused.

---

## The directory lens — change listings by hand, with history and undo

Two lenses through the one lens door (`lenses.md`): **`directory/listings`** (a table, key
`public_id`) and **`directory/categories`** (key the category slug). The instance is the website
(project); a key reaches only its own website's listings.

```
spideriq lens open directory/listings --param city=Houston --param status=published
spideriq lens save directory/listings \
  --base '{"bk7q2xd":{"phone":"+1 713 555 0199"}}' \
  --changes '[{"key":"bk7q2xd","values":{"phone":"+1 713 555 0100"}}]'   # base = what you read
spideriq lens history directory/listings          # who changed what, old → new
spideriq lens undo directory/listings --key bk7q2xd
```

- **Pages of 200**, ordered by `public_id`; follow `next_cursor` (`--cursor`, same `--param`s). Filters: `category`, `city`,
  `state`, `status`, `search`, `business_status`. `raw` (the provider's record) comes only with
  `with_raw: true`.
- **One save is one transaction** (up to 1,000 rows): one bad row and nothing is written.
- **`hours`, `seo` and `custom` are JSON text**; `latitude`, `longitude` and `rating` are numbers
  as text. Send them back the way you read them.
- **An edit survives the next import.** A field changed through the lens is marked; the IDAP import
  keeps it and writes one history line, `import skipped <field>: edited`. Undo clears the mark and
  the next import writes the field again.
- **A new slug keeps the old address.** The old `/{base}/{category}/{city}/{slug}` answers a 301 to
  the new one. The `/l/{words}-{public_id}` address never changed.
- **A whole filtered set** (e.g. archive every closed store in Houston): save with the key
  `filter:<params, URL-encoded>`, base `{that key: {}}`, values `{"status": …}` or `delete`.
  The answer is the count, and it waits until the person says yes (`pending`). Nothing is
  written before that. Up to 10,000 rows.
- **An agent's delete waits for the person**; a person's delete is written, and undo brings the
  whole listing back (same `public_id`).

## Claims — a business proves a listing is theirs, and owns it

A business claims its own listing on the website. Nothing to build: the claim door is public and
the site names itself by its host (or `X-Content-Domain`). `api-reference/public` § *Claim a
listing* has every call.

```
POST /content/directory/claims {public_id, campaign?, source?}   → 201 claim_id, routes
POST /content/directory/claims/{id}/send-code {local_part}       → 202 (same answer, address or not)
POST /content/directory/claims/{id}/confirm {code, name}         → claimed, already_owner
POST /content/directory/claims/{id}/ask-team {name, role, callback_phone, email} → 202
```

- **Two ways to prove it.** A 6-digit code to an address **at the listing's own website domain**
  (`routes.email` is `null` when the listing has no domain of its own), or ask the team, who decide.
  The code works 10 minutes and 5 tries; at most 3 codes per listing per hour and 3 per address.
- **The outreach link is `/claim/<public_id>?c=<campaign>`.** It holds no secret: a forwarded link
  is harmless, because the proof is the code or the team.
- **The claimant becomes a member of the site**, then an owner. A new member counts against the
  member limit: past it `confirm` is `409 member_limit_reached` and the same claim can ask the team.
- **Several equal owners.** One business can have many; owners cannot remove each other. A member
  reads `GET /content/directory/my-businesses` and lets one go with
  `POST /content/directory/my-businesses/{owner_id}/release`. Each public listing read carries
  `claimed: true|false`.

The team's side — the **full `@spideriq/mcp` only, not `@spideriq/mcp-publish`**:

```
directory_claims_list      spideriq directory claims list [--state waiting|decided|all] [--campaign c]
directory_claim_approve    spideriq directory claims approve <claim-id>          # preview, then --confirm
directory_claim_refuse     spideriq directory claims refuse <claim-id> --reason "…"   # emailed to them
directory_listing_owners   spideriq directory owners list <listing-id>           # who, how proved, since
directory_owner_remove     spideriq directory owners remove <owner-id>           # preview, then --confirm
```

The three writes answer a preview and a `confirm_token` first; call again with it to act.

## An owner edits their listing, and the members-only part

Once a member owns a business, they edit it from the site; nothing to build on a Liquid site (the
claim bar shows them **Edit your listing**, `/claim/<public_id>/edit`).

```
GET   /content/directory/my-businesses/{owner_id}          → details, editable, listing{public_ids, members, review, pending}
PATCH /content/directory/my-businesses/{owner_id} {fields} → … + listing_change{state: live|waiting_for_review|unchanged|none}
GET   /content/directory/listings/by-id/{public_id}/members → {members, yours}   (a signed-in member of this site)
```

- **One save, the business and its listing.** `live`: the listing shows it now, with a history
  line `who.kind: owner` in `directory/listings` history; the fields are kept by the next import,
  and the team undoes it like any line. A field the listing has no place for (`postal_code`,
  `phone_national`) is `422 field_not_on_listing`; the website's domain cannot change.
- **The team can check first.** The site's switch (Directory ▸ Settings, or
  `PUT /dashboard/content/directory/owner-edits {review: true}`) is off by default. On, the change
  is `waiting_for_review` and sits in `GET /dashboard/lenses/directory/listings/pending` until a
  person confirms (`POST …/pending {id, confirm: true}`) or drops it.
- **The logo.** `fields: {logo: {url}}` with a picture on SpiderMedia (`https://media.cdn.spideriq.ai/…`)
  sets `data.logo` with `confidence: "owner"`; the next import keeps it. Any other address is
  `422 bad_logo`. Upload the picture first; the stock edit page has no upload control yet.
- **`data.members`** (an object) is the listing's members-only part. Only a signed-in member of the
  site reads it; every other read gets `has_members_part: true` instead. Do not put anything in it
  you would not show every member.
- **A startup's Next.js app:** `ownerHandler` + `ListingOwnerEdit` + `ListingMembersPart` from
  `@spideriq/publish-sdk` 0.15.0 (README § *An owner edits their listing*).

## Top-10 lists — "the best breakfast in Chicago"

A directory can carry ranked lists of ten of its own listings, each with a reason per place and a score
computed from Google data. The page lives at `/<directory_base>/lists/<slug>`, and each listing's page
links the lists it is in. An agent drafts, a person publishes. How to choose a topic, the rule, the
texts and when to refuse a thin list: `references/top10-lists.md`.

## Verify

```
directory_list_listings({category_slug: "plumbers", page_size: 5})
content_visual_check({page_url: "https://<tenant>/directory/plumbers/miami-florida", viewport: "desktop"})
```

🔴 **Count, do not eyeball.** An absent field and an empty field render identically on these pages
— the templates run their values through `| default:` chains. Read a listing back through
`directory_list_listings` and check the keys are there before trusting a screenshot.

---

## Do not claim

- **Do not claim anything syncs.** There is no scheduler and no background job. A directory is as
  current as the last import someone ran.
- **Do not claim a re-import cleans up.** It does not, unless `prune=true` — and `prune` can
  legitimately refuse.
- **Do not send `prune` with a filter on a page.** It is refused (422); send it on the run's
  `finish`, after the last page.
- **Do not use `city` (substring) to mean one town.** Use `city_exact` with `state`.
- **Do not offer `external_id` or `on_conflict`.** Neither exists at any layer.
- **Do not promise a slug will follow a rename.** An imported listing's slug is set once; build
  addresses that must survive from `public_id`. A slug changed through the directory lens keeps
  its old address as a 301.
- **Do not run a real import before its `dry_run`** when the category already holds bulk-upserted
  rows: a `collided` business is not written.
- **Do not offer `directory_archive_listing`.** It is not a tool. Archive with
  `directory_upsert_listing(category_slug, slug, status="archived")`.
- **Do not say `directory_refresh_stats` fixes `listing_count`.** It refreshes `city_stats`.
- **Do not write `/directory/` as a fixed contract.** It is `{directory_base}` and the tenant may
  have renamed it.
- **Do not promise merge tags on directory pages.**
- **Do not claim listings need a deploy.** Only templates and `directory_base` do.
- **Do not flip `directory_base` without deploying in the same operation.** The sitemap moves
  instantly and the renderer does not; the gap advertises 404s to search engines.
- **Do not claim a listing is reachable because the hub shows its city.** A listing with an empty
  `city` is on no city page at all, and a city-page walk cannot see it.
- **Do not read `total` as exact past 10,500.** Check `total_is_exact`.
- **Do not read a facet count as exact past 10,500 matches.** Check its `is_exact`.
- **Do not promise a photo.** `photo_url` is `null` when no photo is stored; the import fills one only when the IDAP
  source had one.
- **Do not promise a logo or social links.** `logo_url` and `social` are `null` when the business has no website of its
  own, its logo failed the check, or it has no profile of its own. The logo is not `photo_url`'s fallback: read both.
  A shop photo the crawl took for a logo can still pass the size check. Follower counts are not stored.
- **Do not promise a claim screen on every theme.** The claim door is an API; the ready-made visitor
  screens are a separate release. Check the site has a `/claim/` page before sending outreach links.
- **Do not offer the claim tools from `@spideriq/mcp-publish`.** They are in the full `@spideriq/mcp`.
- **Do not say a claim code goes to any email.** It goes only to an address at the listing's own domain.
- **Do not page past 10,000 with `page=`.** Follow `next_cursor` with `after=`.
- **Do not download the whole directory to draw one page.** Ask for that page (`search`, `location`,
  `near`, `state`, `city_slug`, `fields=points`), and keep a cache in step with `updated_since`.
- **Do not use `q` for a site's search box.** It matches the name only; `search` matches every field.
- **Do not hand-maintain a list of IDAP fields.** Read `/content/data-sources`; the set is
  generated and gated.
- **Do not name a category `search`, `near`, `map`, `brands`, `state`, `l` or
  `list-your-business`.** The finder pages own those addresses; the create is refused.
- **Do not restyle a finder by copying a template.** Put the words in `extensions.directory`; a
  template copy shadows every later platform fix.
- **Do not promise "open now".** Opening hours are shown as stored; nothing computes whether a
  listing is open at this moment.
- **Do not promise `sys-directory-profile` shows a chosen listing.** It shows the first listing its
  binding returns; pin the filter that picks it.
- **Do not look for CRM or lead data in `data.raw`.** It is the provider's record; `crm_*` keys
  are never copied or served.

## See also

- `references/dynamic-collections.md` — the FLAT layout over these same listings, and every other
  `collection_type`
- `references/integrations.md` — importing from an outside system (Airtable and friends)
- `references/dynamic-landing.md` — one personalised page per prospect, the other IDAP surface
- `references/templates-deploy.md` — `template_upsert`, themes, and the deploy protocol
- `references/tool-surface.md` — the `directory_*` family in the tool map
