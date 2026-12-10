---
name: spideriq-media-catalog
description: >
  Find, describe and arrange a brand's SpiderMedia pictures. Browse and search
  the asset catalog (images, videos, docs across SeaweedFS, Cloudflare R2 and
  PeerTube), then make GALLERIES: named, ordered sets of catalog images with a
  cover, a caption per picture and an open/members lock per picture. Create,
  fill, reorder, caption, lock, cover and delete galleries; read one keyed (every
  item) or keyless from a website (members pictures locked). Teaches tags and the
  per-image data card, resized copies (srcset, r2 images only), the bulk upload
  of a folder with a YAML manifest, and the 300-second website cache. Use it for
  "make a gallery", "put these screenshots in order", "what media do I have",
  "find my images", "tag these pictures", "upload this folder with its data".
  Per-tenant, PAT-scoped. Not for generating new images (generate-media) or for
  page layout (spiderpublish).
version: "0.3.0"
category: data-collection
---

# spideriq-media-catalog

A brand's SpiderMedia pictures: the **catalog** (every asset already stored) and
the **galleries** made from it.

```
  catalog (media_assets)                       galleries (named, ordered sets)
  ┌───────────────────────────┐   add ids     ┌──────────────────────────────────┐
  │ image · video · doc       │ ────────────▶ │ slug  screens/new-reservation    │
  │ tags[]  metadata.alt      │               │ cover ★   visibility private|public│
  │ metadata.card {...}       │               │ 1. A  caption  open               │
  │ r2 → srcset (resized)     │               │ 2. B  caption  members 🔒          │
  └───────────────────────────┘               └──────────────────────────────────┘
        ▲ upload / upload-batch                     │ keyed read: every item
        │ (CLI, dashboard)                          │ keyless read (website): members = locked,
                                                    │ no url, no card · cached 300 s
```

One asset can sit in many galleries. Removing it from a gallery, or deleting the
gallery, never deletes the asset.

## Approach

1. **Find the pictures** — `listAssets` (page + filter) or `searchAssets`
   (name fragment, any tag). Note each asset's catalog `id`.
2. **Make the gallery** — `createGallery` with a title, an optional readable
   `slug` (`summer-2026`, `screens/new-reservation`) and, optionally, its first
   `items` in order. Default visibility is `private`.
3. **Fill and arrange** — `addGalleryItems` (an asset already there is skipped),
   `reorderGallery` (send EVERY item once), `setGalleryItem` (caption, access),
   `updateGallery` with `cover_asset_id` (the cover must be an item).
4. **Read it back** — `getGallery` returns the items in order, each with url,
   size, alt, tags and the asset's data card.
5. **Show it on a website** — set `visibility: public`; the site reads it keyless
   (see `references/galleries.md`). The website gallery block is **coming in a
   later SpiderPublish update**; until then a site reads the keyless JSON.

Add `format=yaml` (or `md`) to any read for 40–76% fewer tokens.

## Rules (Non-Negotiable)

- **TENANT-SCOPED:** every call is scoped to the caller's workspace by the PAT.
  Never pass a tenant or client id.
- **IDS ARE CATALOG UUIDs:** gallery items take the catalog asset `id`, not a job
  id, not a storage key, not a `peertube_uuid`.
- **REORDER IS THE WHOLE LIST:** `reorderGallery` takes every item's id, each
  once. A partial or padded list is a **422** that names the count it wanted.
- **A GALLERY WITH A SLASHED SLUG:** use its `id` (UUID) in the `{gallery}`
  path when your HTTP client would encode the `/`. Slugs are unique per
  workspace; a taken slug is a **409**.
- **DELETE IS SOFT AND FREES THE SLUG:** the assets stay. MCP `gallery_delete`
  previews unless `confirm: true`; preview first, then confirm.
- **MEMBERS ≠ PRIVATE:** `access: members` locks one picture on websites (no
  address, no card is sent). `visibility: private` hides the whole gallery from
  websites. Both are still fully readable with your PAT.
- **WEBSITES LAG 300 s:** a keyless read is cached at the edge for 5 minutes.
  A change you just made is right in `getGallery` at once and on the site
  within 300 s. Do not "fix" it twice.

## Decision tree — pick a method

| The user wants to… | Call | Read |
|---|---|---|
| See what media exists / page the library | `listAssets` | `references/browse-and-filter.md` |
| Find an asset by name fragment or any tag | `searchAssets` | `references/search.md` |
| Read one asset's full row (tags, card, alt) | `getAsset` | `references/browse-and-filter.md` |
| A resized copy / a `srcset` for an image | `getAssetSrcset` | `references/cards-tags-and-resize.md` |
| List or find galleries | `listGalleries` | `references/galleries.md` |
| Make a gallery (with first items) | `createGallery` | `references/galleries.md` |
| Read a gallery's items in order | `getGallery` | `references/galleries.md` |
| Rename, re-slug, publish, set the cover | `updateGallery` | `references/galleries.md` |
| Add / remove pictures | `addGalleryItems` / `removeGalleryItems` | `references/galleries.md` |
| Put the pictures in a new order | `reorderGallery` | `references/galleries.md` |
| Caption or lock one picture | `setGalleryItem` | `references/galleries.md` |
| Delete a gallery | `deleteGallery` | `references/galleries.md` |
| Tag a picture, set its alt or data card | MCP `catalog_update_asset` · CLI `media tag` / `media set-data` | `references/cards-tags-and-resize.md` |
| Upload a folder with its tags, cards, galleries | CLI `spideriq media upload-batch` | `references/bulk-upload.md` |

## Filter semantics (the one thing that bites)

`listAssets tags` = **AND** (every tag). `searchAssets tags` = **ANY**.
`getGallery tags` = **AND** (keep items whose asset carries every tag).
`searchAssets q` matches the key/folder substring only.

## The other doors (same API, same rules)

| Door | Galleries | Tags / card | Bulk upload |
|---|---|---|---|
| MCP (`@spideriq/mcp`, `@spideriq/mcp-media`) | `gallery_list/get/create/update/add_items/remove_items/reorder/set_item/delete` | `catalog_update_asset` | — |
| CLI (`@spideriq/cli`) | `spideriq media gallery create\|get\|list\|update\|add\|remove\|reorder\|set-item\|delete` | `media tag`, `media set-data --card-file` | `media upload-batch <manifest.yaml>` |
| Dashboard | Media → Galleries tab | Media → Library | Media → Library upload |

## References (loaded on demand)

- `references/galleries.md` — **Always read** before a gallery write: every verb, the keyed and keyless reads, members vs private, the 300 s cache.
- `references/cards-tags-and-resize.md` — tags, alt, the `metadata.card` data card (merge vs replace), srcset on r2 images.
- `references/bulk-upload.md` — the YAML manifest, how a second run uploads nothing, dry run.
- `references/browse-and-filter.md` — filters, pagination, the asset row, the three storage tiers.
- `references/search.md` — search vs list, AND-vs-ANY tags, what `q` matches.

## Learnings (starting points — verify against current behaviour)

- `learnings/2026-06-06-read-only-catalog/` — what "empty" means for a catalog read (the catalog itself is no longer read-only: galleries and cards write).

## See also

- **generate-media** — make a NEW image/video/voice; this skill arranges what is stored.
- **spiderpublish** — pages, blocks and deploys; the gallery block arrives there.
- **idap_media** — one screenshot URL out of normalized lead data (a different store).
