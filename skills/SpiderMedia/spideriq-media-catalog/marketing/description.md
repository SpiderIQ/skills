## spideriq-media-catalog

Find, describe and arrange a brand's SpiderMedia pictures. 13 tool calls — catalog reads, a srcset, and the gallery verbs.

### What this skill does

- **Browse + search** — `listAssets` (filters: kind, folder, tags ALL, status, storage tier), `searchAssets` (name fragment, tags ANY), `getAsset` (one full row with tags, alt and data card).
- **Resized copies** — `getAssetSrcset` builds a responsive srcset for an R2 image.
- **Galleries** — create, fill, reorder (the whole list), caption, lock for members, set the cover, read keyed, and delete (soft; the assets stay).

### Typical workflows

- **Screens into a gallery** — upload app screenshots with the CLI manifest, then order and caption them as one gallery per flow.
- **Find-before-create** — search for an existing hero image before generating a new one.
- **Website gallery** — make a gallery public; the brand's site reads it keyless, members-only pictures locked.

### Auth + isolation

Per-brand scoping is enforced server-side via the PAT — there is no flag to escape the active brand. Asset ids are catalog UUIDs (not job ids, not `peertube_uuid`).
