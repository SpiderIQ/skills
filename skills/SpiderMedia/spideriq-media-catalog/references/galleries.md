# Galleries — make, fill, arrange, read

A gallery is a named, ordered set of catalog images. It holds no files: each item
points at a catalog asset (`asset_id`) and adds this gallery's `position`,
`caption` and `access`. Base path: `/api/v1/media/galleries` (Bearer PAT).

## The gallery

| Field | Meaning |
|---|---|
| `id` | UUID. Always works in the `{gallery}` path. |
| `slug` | Readable id, unique per workspace: `summer-2026`, `screens/new-reservation`. Made from the title when left out. 409 when taken. |
| `title`, `description` | Text. |
| `visibility` | `private` (default): only your PAT and the dashboard read it. `public`: your websites read it keyless. |
| `project_id` | Limit the website read to one website project; null = every website of the workspace. |
| `cover_asset_id` | The cover picture. Must be an item. null = no cover chosen. |
| `metadata` | Free JSON. `updateGallery` REPLACES it whole. |
| `item_count` | How many items. |

## Steps

1. **Create** — `POST /galleries`
   `{"title":"New reservation","slug":"screens/new-reservation","items":[{"asset_id":"<A>"},{"asset_id":"<B>","caption":"Confirm it","access":"members"}]}`
   → 201 `{success, gallery:{…, items:[…]}}`.
2. **Add** — `POST /galleries/{gallery}/items` `{"items":[{"asset_id":"<C>"}]}`.
   An asset already in the gallery is skipped. `position` inserts at that place;
   left out, it appends.
3. **Remove** — `POST /galleries/{gallery}/items/remove` `{"asset_ids":["<C>"]}`.
   The asset stays in the catalog.
4. **Reorder** — `PUT /galleries/{gallery}/order` `{"asset_ids":["<C>","<A>","<B>"]}`.
   EVERY item, each once. Anything else is a 422: *"the new order must list
   exactly the gallery's 3 items…"*. Read `getGallery` first to get every id.
5. **Caption / lock one** — `PATCH /galleries/{gallery}/items/{asset_id}`
   `{"caption":"Confirm it","access":"members"}`.
6. **Cover, publish, rename** — `PATCH /galleries/{gallery}`
   `{"cover_asset_id":"<B>","visibility":"public"}`.
7. **Delete** — `DELETE /galleries/{gallery}` → 204. Soft: the assets stay and
   the slug is free again. Over MCP, `gallery_delete` without `confirm: true`
   only previews what would go.

## Reading a gallery

**Keyed** — `GET /galleries/{gallery}` with your PAT returns everything: every
item in order with `asset_id, position, caption, access, kind, mime_type, w, h,
alt, url, srcset, tags, card`, plus `cover`. `?tags=a&tags=b` keeps only items
whose asset carries ALL of those tags. `?format=yaml` cuts tokens.

**Keyless (websites)** — `GET /api/v1/content/media/galleries/{id_or_slug}`,
no key, but the request must name one of the workspace's verified site domains
(`Host`, or `X-Content-Domain: <domain>`). Only `public` galleries answer, and
only for a website the `project_id` allows. Each item has `position`, `access`
and `locked`:

| access | locked | What the website gets |
|---|---|---|
| `open` | `false` | caption, alt, size, `url`, `srcset`, the data card |
| `members` | `true` | position, caption and kind only — no address, no card |

No asset ids and no storage keys are ever sent keyless.

## The 300-second cache

The keyless read is served with `Cache-Control: max-age=300`. After a change:

```
you write ──▶ getGallery (keyed) shows it NOW
          └─▶ website (keyless) shows it within 300 s
```

Do not repeat a write because the site still shows the old order.

## Members vs private — two different locks

- `visibility: private` hides the **whole gallery** from websites.
- `access: members` hides **one picture's address and card** on websites while
  keeping its place and caption (the site can show a locked tile).
- Neither limits your PAT: the keyed read always returns everything.

## Showing a gallery on a page

The gallery must be `public`. Then, with the **spiderpublish** skill:

| Where | How |
|---|---|
| A page | a gallery component (`gallery-grid`, `-masonry`, `-carousel`, `-spotlight`) with `props.gallery` = id or slug |
| A collection record | a field of type `gallery` |
| A directory listing | `directory_upsert_listing` with `gallery_id` |
| A person in the CRM | a custom field of type `gallery` |

A site member can also have a gallery of their own, filled on their profile page. It
carries `metadata.member`, is never in the keyless read, and cannot be put anywhere else.
Leave it to the member.

## Errors

| Code | Meaning |
|---|---|
| 404 | No such gallery (or item) in your workspace; or keyless: not public / domain not verified |
| 409 | Slug already used in this workspace |
| 422 | Reorder list is not every item once; cover is not an item; bad `access` / `visibility` |
