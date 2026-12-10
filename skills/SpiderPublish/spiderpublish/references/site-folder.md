# A builder website as a folder — the tools over HTTP

> **For an agent that builds a website through the site-builder tools** (a partner's agent such as OPVS's, or
> any agent with a `site:build` key). The same folder on disk is `spideriq site` (`local-development.md`).
> Pages, posts and blocks made with the content API are a different thing: the rest of this skill.

## When to use

| You want to… | Use |
|---|---|
| build or change a website whose label is `<label>.sites.spideriq.ai` and that has `site.html` | **this page** |
| the same, as files on disk with a coding tool | `local-development.md` § `spideriq site` |
| create or edit a page, post or doc of an ordinary site | `content.md` |
| change a site's Liquid templates (SpiderIQ staff) | `local-development.md` § `spideriq dev` |

## The folder

| File | Holds |
|---|---|
| `site.html` | one `<site>` tag: name, colours, fonts, logo, SEO defaults, analytics ids, `<account>` (the owner's facts), `<social>`, `<head-code>` |
| `header.html`, `footer.html` | one `<header use="…">` / `<footer use="…">`: a ready-made part |
| `pages/<name>.html` | one `<page>` of `<section use="…">` (a part), `<section free="…">` (the folder's own), `<booking>`, `<form>` |
| `sections/<name>.html` / `.jsx` | the folder's own section, when no part fits |
| `media/` | pictures |
| `PARTS.md`, `parts/<slug>.md` | the parts you may use, generated; read-only |
| `AGENTS.md`, `CLAUDE.md`, `docs/` | the folder's own guide; read `AGENTS.md` and `PARTS.md` first |

Never write Liquid (`{{`, `{%`) in a section: it is refused. Colours come from `var(--primary)` and friends, never a hex.

## Steps

Base: `https://spideriq.ai/api/v1/dashboard/content/site-builder/sites/{label}`, `Authorization: Bearer <key>`,
no `X-Project-Id` with a key made for one website.

1. **list** — `GET /{label}`: the files, `folder_version`, `published_version`, `last_check`.
2. **read** — `GET /{label}/files/{path}`. Read `AGENTS.md`, `PARTS.md`, then the file you change.
3. **write** — `POST /{label}/files` `{base_version, files: [{path, content}], note}`: 1–50 files, ONE version.
   Pictures: `{path: "media/x.jpg", from_url}` or `content_base64`. Small change: **edit** `POST /{label}/edit`
   `{path, old_text, new_text, base_version}` (`old_text` must appear exactly once).
4. **check** — `POST /{label}/check`: one report (`pass | warn | fail | error`), a picture per page, every
   finding with `file`, `line`, `fix`. Apply each `fix` word for word, write, check again.
5. **preview** — `POST /{label}/preview`: a link for 15 minutes. Give it to the person.
6. **Stop.** Only the person publishes (`POST /{label}/publish`, key `site:publish`). Undo = publish an older
   version. Never ask for, store or use a publish key yourself.

Every call with its example and errors: `https://publish.spideriq.ai/docs/api-reference/site-builder`.

## Rules that are not obvious

- **Saved is not live.** A write makes a version; nothing reaches visitors before a person publishes a version
  whose check was `pass` or `warn`.
- **`site.html` is a draft.** Its settings go live at publish, only the fields that differ from the last
  published `site.html`. A field the owner changed in the dashboard, and the draft also changed, keeps the
  draft's value: `folder.settings_conflict` (warn) names it. Tell the person.
- **Stale is per file.** 409 `folder.stale_version` names `stale_paths`: read those again, apply your change to
  the new text, write with the new `base_version`. Your other files were not the problem.
- **Outside changes become versions.** A change made in the dashboard shows up as a version authored
  `outside: settings|pages|sections`; read before you write.
- **A finding inside a ready-made part is a warn** that does not block publishing. A fail in your own section does.
- **Speed.** `speed.*` fails block publishing unless the owner turned on publish-when-slow; make the page lighter
  first (smaller pictures, fewer scripted sections).
- **A key made for one website** reaches that website's tools, settings and domains only. Its build key saves
  settings and writes domains, live at once; settings in `site.html` wait for Publish. `PUT …/publish-when-slow`
  needs the publish key: the build key gets 403 `SITE_KEY_NEEDS_PUBLISH`.
- **Business facts** live once, in `<account>` in `site.html`; a footer whose phone or address differs is a warn.

## Gotchas

- `PARTS.md` lists only parts a folder can fill; a part that is missing there is not offered on purpose.
- A raw `<form>` or `<input>` in a section is refused: use `<form template="contact-form"/>`.
- `fetch`, `localStorage`, `eval` and outside `<script src>` in a section are refused; libraries come from
  `uses="<key>"` (the list is in `PARTS.md`).
- A check of 20+ pages can outlast a 100 s proxy: the answer is lost, the report is saved; `list` shows
  `last_check`.

## Verify

`GET /{label}` after the person published: `published_version` equals the version you checked, and
`https://<label>.sites.spideriq.ai` shows the change about a minute later.

## See also

- `local-development.md` — the same folder on disk with `spideriq site`.
- Help: `https://publish.spideriq.ai/docs/websites-by-agent/overview`.
