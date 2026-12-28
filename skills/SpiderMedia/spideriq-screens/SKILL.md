---
name: spideriq-screens
description: >
  Find real screens of rival apps before you design one, and send the screens you
  capture. The screens library holds app and website screens, one picture and one
  data card each, sorted into 139 screen types (login, new-reservation, paywall,
  a-approve). Search by type, app, kind of business, what a screen asks for
  (phone, date, card), a UI element, the block that builds it, or words; every
  result has its picture, its fields with their kinds, its buttons and a short
  description. Use it for "how do other apps do this screen", "find reference
  screens", "what does Resy ask for in a booking", "design a signup", "which
  fields does a reservation form need", "share these screenshots", "send this
  phone-lab run to the screens library". Teaches how to use a reference without
  copying it, the card, the six checks and the one-line send. Not for a brand's
  own pictures (spideriq-media-catalog), making images (generate-media) or
  building the page (spiderpublish).
version: "0.1.0"
category: data-collection
---

# spideriq-screens

One shared library of rival app screens. Look before you design; send what you capture.

```
  DESIGN                                            SHARE
  ┌──────────────────────────────┐                  ┌───────────────────────────────┐
  │ 1 name the type              │                  │ black out personal data       │
  │ 2 search 3 or more apps      │                  │ check   (nothing is sent)     │
  │ 3 read what they all ask for │                  │ submit  (one picture a send)  │
  │ 4 open the block that        │                  │ read the report               │
  │   builds it                  │                  └───────────────┬───────────────┘
  │ 5 design, cite each id       │ ◀──── the library ◀── 6 checks ──┘
  └──────────────────────────────┘        approved, or waiting with its problems
```

## Approach: designing a screen

1. **Name the type.** `listScreenTypes`, or `references/types.md`. A form that books a
   table is `new-reservation`, not "booking screen".
2. **Search at least 3 apps.** `searchScreens` with `type`. One app shows that app's
   taste; three show what the screen needs. Fewer than 3 found? Say so, and widen with
   `asks`, `q` or a neighbouring type.
3. **Read what they ask for.** Put the `asks` of each app side by side. A field that every
   app requires is a need; a field that one app asks is a choice.
4. **Open the block that builds it.** `blocks` on the screen, or `match` on its type.
   Start from it when the fit is `live`; say what is missing when it is `partly`.
5. **Design your own.** Write the reference `id` beside each decision it supports.

<HARD-GATE name="three-apps-before-a-layout">
Do not draw a layout until you have listed the screens you read, by `id`, from at least
3 different apps, or have said that the library holds fewer. "I know how a login looks"
is the default this gate stops.
</HARD-GATE>

## Rules (Non-Negotiable)

- **NEVER COPY A RIVAL.** Take which fields, which order, which states. Never take the
  look, the words, the logo or the pictures, and never put a library picture on a page:
  these screens belong to other companies.
- **CITE THE ID.** Every claim about a rival carries the screen's `id`
  (`2026-12-07-wix/table-reservations-guest-form`). A claim without one cannot be checked.
- **SEEN ≠ RECOMMENDED.** Say what the screens show, then, apart, what you advise. A screen
  shows what an app does, never that it works well.
- **TYPES ARE IDS.** Filter `type` with an id from the list. An unknown id is refused with
  the closest ones; a word like "booking" belongs in `q`.
- **NO PERSON'S DATA IS EVER SENT.** Names, emails, phone numbers, addresses, faces: black
  them out in the picture, the card, and the UI tree. The checks catch patterns, not
  every name; you are the one who looks.
- **OURS IS NEVER A RIVAL.** A screen of one of our own apps (BrokerZ, GunGuard, Gusto,
  YAP.pet, …) is sent with `own_app: true` (`--own-app` on a lab run). It is stored and
  searchable, never shown on the public wall and never counted as a rival's. Leave it
  out of "what rivals do" unless you say it is ours: filter with `own: rivals`.
- **A STORE PAGE IS NOT A SCREEN.** App Store / Google Play listing pictures are not sent,
  whoever's they are: a run folder named after one of our apps can hold rivals' store pages.
- **WAITING IS NOT AN ERROR.** A sent screen that fails a check is stored and waits for the
  library's owner. Do not send it again under another id.

## Decision tree

| The user wants to… | Call | Read |
|---|---|---|
| See how other apps do a screen | `searchScreens` | `references/search.md` + `references/design-research.md` |
| Know which fields a screen needs | `searchScreens` with `type`, compare `asks` | `references/design-research.md` |
| Read one screen in full | `getScreen` | `references/card.md` |
| Know which types exist, how many of each | `listScreenTypes` | `references/types.md` |
| Follow one flow step by step | `searchScreens` with `flow` | `references/search.md` |
| Send one screen | MCP `screens_submit` with `dry_run: true`, then without | `references/submit.md` |
| Send a phone-lab run, or a folder | CLI `spideriq screens submit` | `references/submit.md` |
| Send a screen of one of our own apps | the same, with `own_app: true` / `--own-app` | `references/submit.md` |
| Only rivals, or only ours | `searchScreens` with `own` | `references/search.md` |
| Check a folder without sending | CLI `spideriq screens check` | `references/card.md` |
| Decide about waiting screens (library owner) | MCP `screens_waiting` / `screens_review` | `references/submit.md` |

## The doors

| Door | Read | Send | Owner |
|---|---|---|---|
| This skill | `searchScreens` · `getScreen` · `listScreenTypes` | — | — |
| MCP (`@spideriq/mcp`, `@spideriq/mcp-media`) | `screens_search` · `screens_get` · `screens_types` | `screens_submit` | `screens_waiting` · `screens_review` |
| CLI (`@spideriq/cli`) | `spideriq screens search\|get\|types` | `screens submit\|check` | `screens waiting\|review\|refill` |

Any SpiderIQ key reads every approved screen. Sending needs a key with `screens:write` from
a workspace that the library's owner has listed; without it the answer is a 403 that says so.

## References (loaded on demand)

- `references/design-research.md`: **always read before a design.** From screens to a decision, with a worked table.
- `references/search.md`: every filter, AND vs ANY, the locked count, what `q` matches.
- `references/types.md`: the 139 types in 16 groups, and the ones people mix up.
- `references/card.md`: every field of the card, the 19 input kinds, the six checks.
- `references/submit.md`: **always read before a send.** The manifest, `--from-lab`, a second run, the errors.

## See also

- **spideriq-media-catalog**: a brand's own pictures and galleries.
- **spiderpublish**: build the page once the design is decided.
- **generate-media**: make a new picture for your own design.
