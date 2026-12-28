# The card, `screen/1`

One picture, one card. You write the left list; the library writes the right one and refuses
a card that carries any of it.

| You write | The library writes |
|---|---|
| `id` `app` `platform` `business` `side` `mode` `swept_on` `title` `path` `redacted` `redacted_boxes` `captured_by`, and when you know them `type` `also_types` `asks` `actions` `description` `from` `tap` `flow` `part` `gates` `hints` `source_sha256` `own_app` | `group` `picture` `quality` `status` `open` `rank` `sent_by` `text` `elements` `states` `blocks` `problems` |

**Leave out what you do not know.** The library reads the picture and fills in a missing `type`,
`asks`, `actions` and `description`. It never changes a value you gave. A guess
from you is worse than a gap.

## Fields

| Field | Shape | Example |
|---|---|---|
| `schema` | always `screen/1` | |
| `id` | `<YYYY-MM-DD-app>/<slug>`, lower case, dashes | `2026-12-07-wix/table-reservations-guest-form` |
| `app` | `name`, `version`, and `package` (an app) **or** `domain` (a website, without `www.`) | `{package: com.wix.admin, name: Wix Owner, version: 2.134821.0}` |
| `platform` | `android` `ios` `web` `web-mobile` | `android` |
| `business` | one or more kinds | `[restaurant, salon]` |
| `side` · `mode` | `owner` `guest` `staff` · `guest` `signed_in` | who uses it · signed in or not |
| `swept_on` | a date, no clock | `2026-12-08` |
| `type` · `also_types` | type ids; the most specific one is `type` | `new-reservation` · `[create]` |
| `title` | one line, up to 120 characters | `Guest details form` |
| `path` | how to get there | `Reservations > Add new > Guest details` |
| `from` · `tap` | the slug of the screen before · what was tapped | `table-reservations-create` · `Apply` |
| `flow` | `{id, step}` | `{id: wix-new-reservation, step: 2}` |
| `part` | 1, 2, … when one long page is several pictures | `2` |
| `asks` | `[{label, kind, required, note}]`; `[]` means "no input here" | below |
| `gates` | `signin` `permission` `money` | what stands in the way |
| `actions` | the buttons, by their words | `[Apply, Close]` |
| `description` | 2 to 4 plain sentences | |
| `redacted` | `true` once personal data is blacked out | |
| `redacted_boxes` | how many boxes were drawn; 0 when there was nothing to hide | `3` |
| `captured_by` | `<skill>@<version>` | `competitor-app@0.4.0` |
| `source_sha256` | the hash of the picture *before* blacking out | finds the same capture again |
| `own_app` | `true` for a screen of one of our own apps; leave out for a rival's | `true` |

`own_app`: the library also knows some of our apps by package and marks them whatever the card
says, a `false` included. A screen of ours is stored with the tag `own:1`, is never one of the open
5 of its type, and is counted in `own`, never in a rival count.

## The 19 kinds of `asks`

`text` `email` `phone` `number` `date` `time` `duration` `choice` `multi-choice` `toggle` `money`
`address` `photo` `file` `password` `code` `search` `rating` `info`

`info` = shown, not asked ("$20 no-show fee per person"). A country picker beside a phone box is
part of the one `phone` entry, with a note.

```yaml
asks:
  - {label: First name,   kind: text,  required: true}
  - {label: Phone number, kind: phone, required: false, note: country code picker}
```

## The six checks

| Check | Fails when | What happens |
|---|---|---|
| `schema` | a field is missing, of the wrong shape, or not yours to write | **refused**, nothing is stored |
| `type` | not one of the ids (you get the closest ones) | **refused**; missing after the library read the picture: waits |
| `asks` | the UI tree shows input boxes and `asks` is empty, or an input has no `kind` | waits |
| `privacy` | `redacted` is not true, or a text holds an email, phone number, street or a listed name | waits |
| `picture` | blank, or smaller than 720 px wide and 1,600 px on its long side (`web-mobile`: 360 px wide) | waits; a file that does not open is refused |
| `duplicate` | another picture is already this screen | not stored; the answer names it |

`spideriq screens check` and MCP `screens_submit` with `dry_run: true` run the same rules on your
machine, except `duplicate`, which needs the library.

## Verify

The check prints PASS for every row, and you have opened every picture yourself: no check can
see a name or a face inside a picture.
