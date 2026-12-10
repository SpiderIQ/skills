# Bulk upload with data — `spideriq media upload-batch`

One YAML file names the files, their tags, alt, data card and gallery places.
The CLI uploads what is missing and fixes what differs. **Running it twice
uploads nothing and adds nothing the second time.** This is a CLI command, not
an HTTP method of this skill.

## The manifest

```yaml
defaults:
  folder: screens/reservations   # DAM folder for every row (a row may override)
  tier: r2                       # r2 (images default) | seaweedfs
galleries:                       # created when missing
  - slug: screens/new-reservation
    title: New reservation
    visibility: private
assets:
  - file: shots/01-pick-date.png          # relative to the manifest's folder
    alt: Pick a date
    tags: [reservation, step-1]
    card: { screen: Pick a date, step: 1 }
    galleries:
      - { slug: screens/new-reservation, position: 0, caption: Pick a date }
  - file: shots/02-confirm.png
    alt: Confirm it
    tags: [reservation, step-2]
    galleries:
      - { slug: screens/new-reservation, caption: Confirm it, access: members }
```

A bare list of rows also works. A gallery may be just its slug string.

## What each row does

```
sha256(file) ──▶ already in the catalog? ──yes──▶ reuse it
                         │ no
                         ▼
                 upload (r2 keeps the original bytes, so the hash matches next time)
                         ▼
        alt / tags differ? → write      card differs? → write (replace)
                         ▼
        gallery missing? → create       not in it? → add     caption/access differ? → update
```

## Run it

```bash
spideriq media upload-batch manifest.yaml --dry-run   # says what it would do, writes nothing
spideriq media upload-batch manifest.yaml             # one line per row + a summary
spideriq media upload-batch manifest.yaml --format yaml
```

Summary line, first and second run:

```
3 rows: 3 uploaded, 3 added, 0 reused, 2 cards written, 3 alt/tags written, 0 items updated, 1 galleries created
3 rows: 0 uploaded, 0 added, 3 reused, 0 cards written, 0 alt/tags written, 0 items updated, 0 galleries created
```

Exit code 1 when any row failed; the other rows still ran.

## Notes

- r2 rows go up byte-for-byte (`preserve_original`), so they are still r2
  images: `getAssetSrcset` works on them.
- The row's card is written with **replace**: the manifest is the truth.
- Websites see the new gallery state within 300 s (edge cache).
