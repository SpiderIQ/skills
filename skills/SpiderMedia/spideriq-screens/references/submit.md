# Send screens

You need a key with `screens:write` from a workspace that the library's owner has listed. That key
can add screens and nothing else in the library's account.

## Steps

1. **Black out personal data** in a copy of each picture. Never overwrite the capture.
2. **Check**, which sends nothing.
3. **Send.** One picture per request, up to 3 tries each.
4. **Read the report**: every line that is not `sent` has its reason.

### A phone-lab run, in one line

```bash
spideriq screens submit --from-lab ~/mobile-lab/runs/2026-12-07-wix --side owner --mode signed_in --dry-run
spideriq screens submit --from-lab ~/mobile-lab/runs/2026-12-07-wix
```

It reads `screens.jsonl` and **only** the copies in `redacted/`, writes `share/manifest.yaml`, then
sends it. The first run needs what the run does not say (`--side`, `--mode`, and for an app the
library does not know `--app-name` and `--business`); the next one reads them from the manifest. A repeat
(`status: again`), a cut file and a screen with no blacked-out copy stay behind, each named.

**A run of one of our own apps** (BrokerZ, GunGuard, Gusto, YAP.pet, …): add `--own-app`. Every
card says `own_app: true`, and the next run reads it from the manifest. A store-pages run
(`*-store-*`: App Store / Google Play listing pictures) is never sent, even when the folder bears
the name of one of our apps: its pictures are rivals' store pages.

Words under a black box are taken out of the UI tree too. Put names that must never leave this
machine in a file, one a line, and pass `--own-words <file>`.

### A folder with a manifest

```yaml
schema: screen/1
captured_by: my-capture@1.0.0
defaults:                              # under every card
  app: {package: com.example.booking, name: Example Booking, version: 4.2.0}
  platform: android
  business: [restaurant]
  side: guest
  mode: guest
  swept_on: 2026-12-20
  # own_app: true                      # only for a screen of one of OUR own apps
screens:
  - file: pictures/guest-details.webp  # inside this folder
    source_sha256: <hash of the capture before blacking out>
    tree: trees/guest-details.xml.gz   # a website sends `text:` instead
    card:
      id: 2026-12-20-example-booking/guest-details
      title: Guest details form
      path: Restaurant > Book > Guest details
      redacted: true
      redacted_boxes: 2
```

```bash
spideriq screens check  share/manifest.yaml
spideriq screens submit share/manifest.yaml
```

**Run it again whenever you like.** A screen that is there is not stored twice, so a broken
connection costs nothing: run the same line again.

### One screen, from an agent

MCP `screens_submit` with `file` (or `url`), `card` and `dry_run: true`; read `problems`; then the
same call without `dry_run`.

## What the answer means

| Answer | Meaning | Do |
|---|---|---|
| 201 `approved` | in the library | nothing |
| 201 `waiting` + `problems` | stored; the library's owner decides | fix the card and send the same picture again, or leave it |
| 200 `duplicate: true` | this exact file is there already | nothing; `card_changed` says if your new card was taken (only the key that sent it may change it) |
| 409 `duplicate_of` | another picture is already this screen | keep the one named |
| 422 `problems` | refused, nothing stored | fix each `field`; use `did_you_mean` |
| 403 | the key lacks `screens:write`, or its workspace is not listed | ask the library's owner; retrying does not help |
| 503 "not set up on this server" | the library is not switched on | stop and say so; nothing was stored, retrying does not help |
| 413 | the picture is over 5 MB | send WebP, long side 1,600 px |

## For the library's owner

```bash
spideriq screens waiting
spideriq screens review <id> --approve                     # add --type <id> when it came without one
spideriq screens review <id> --refuse "shows a guest's name"
spideriq screens refill <id>                               # read the picture again; costs model calls
```

Refusing **deletes the picture**, and the same file sent again stays refused. Look at it first.

## Gotchas

- Pictures of app-store pages are not app screens. A `…-store-…` run is refused.
- A UI tree holds text the black boxes hide. A hand-made manifest must clean it itself.
- Never raise the version or change the slug to get past a `duplicate_of`.

## Verify

The last line of the report adds up to the number of screens you started with.
