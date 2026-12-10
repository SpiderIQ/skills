# Tags, alt, the data card, and resized copies

These live on the **asset** (the catalog row), so they follow the picture into
every gallery it is in.

| On the asset | Where | Used for |
|---|---|---|
| `tags[]` | `tags` | filtering (`listAssets`, `searchAssets`, `getGallery ?tags=`) |
| alt text | `metadata.alt` | the `alt` of the image on a website |
| data card | `metadata.card` (any JSON object) | what this picture shows: screen name, steps, product, price… returned per item by `getGallery` |

## Writing them

This skill's HTTP methods do not write assets (the write route is outside its
base URL). Use one of these doors — same API underneath:

- **MCP** — `catalog_update_asset`:
  `{asset_id, tags?, folder?, alt?, status?, card?, card_mode?: "merge"|"replace"}`
- **CLI** —
  `spideriq media tag <assetId> --add hero --remove draft --alt "Booking form"`
  `spideriq media set-data <assetId> --card-file card.yaml` (merge)
  `spideriq media set-data <assetId> --card '{"screen":"Confirm"}' --replace`
- **Dashboard** — Media → Library, open the picture.

## Merge vs replace (the card)

- **merge** (default): your keys are set, other keys are kept, a key set to
  `null` is removed.
- **replace**: the card becomes exactly what you send.

When the result equals the stored card, nothing is written (`changed: false`).
Other `metadata` keys (like `alt`) are never touched by a card write.

## Resized copies (srcset)

`getAssetSrcset` → `GET /catalog/assets/{asset_id}/derivative/srcset?widths=400,800,1200`
returns one resized copy per width and a ready `srcset` string. The first
request makes and caches each copy in R2; repeats are cache hits.

- **r2 images only.** A SeaweedFS file, a video or a doc is a 422
  `unsupported_source`.
- At most 8 widths, each 1–4096. `fit`: cover · contain · fill · crop16x9 ·
  crop1x1 · crop4x3. `fmt=auto` picks AVIF when the browser accepts it, else WebP.
- `getGallery` already returns `srcset` for r2 image items that have cached copies.
