# A builder website as a folder — the `site_*` tools (MCP) and HTTP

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
| `site.html` | one `<site>` tag: name, colours, fonts, logo, SEO defaults, analytics ids, `<account>` (the owner's facts, `<hours>`, `<closed>`), `<social>`, `<head-code>` |
| `header.html`, `footer.html` | one `<header use="…">` / `<footer use="…">`: a ready-made part |
| `pages/<name>.html` | one `<page>` of `<section use="…">` (a part), `<section free="…">` (the folder's own), `<booking>`, `<form>` |
| `sections/<name>.html` / `.jsx` | the folder's own section, when no part fits |
| `media/` | pictures |
| `PARTS.md`, `parts/<slug>.md` | the parts you may use, generated; read-only |
| `AGENTS.md`, `CLAUDE.md`, `docs/` | the folder's own guide; read `AGENTS.md` and `PARTS.md` first |

Never write Liquid (`{{`, `{%`) in a section: it is refused. Colours come from `var(--primary)` and friends, never a hex.

## Video

A folder holds no video files. `PARTS.md` § Video lists the parts that take one, § Background clips the clips by
slug; every clip is SpiderIQ's own, so it plays on the site. The folder's `docs/sections.md` § Video has the examples.

| You want | Write |
|---|---|
| text over a background video | `<section use="hero-video-bg" video-url="<clip>" headline="…" cta-text="…" cta-path="…"/>` |
| a clip behind the page, no text | `<section use="sys-bg-video" video-slug="<clip>" min-height-vh="60" overlay-opacity="0.3"/>` |
| a video that plays as the visitor scrolls | `video_to_scroll_sequence` with the video's link and `frames_only: true` (CLI `spideriq video to-scroll-sequence --video-url … --frames-only`); it changes no page and answers `section`, the `sys-scroll-sequence` tag: put it on a folder page |

- The save turns a clip's slug into its video. A slug that names no clip fails the check; its fix names the nearest clips.
- A clip's GIF poster is never filled: give `poster-url` a light still picture of your own.
- Never put HTML in a part's setting (`children-html` included). Other words over a video: `hero-video-bg`, or your
  own section with `<video src="https://media.cdn.spideriq.ai/…" autoplay muted loop playsinline>` behind them.
- Without `frames_only` the scroll tool writes a dashboard page, which the site records as an outside change. A key
  made for one website may call it with `frames_only: true` only (else 403 `SITE_KEY_FRAMES_ONLY`).

## The tools

With the SpiderIQ MCP, each step is one `site_*` tool: they are in `@spideriq/mcp` (not in
`@spideriq/mcp-publish`, which answers a `site_*` call with that hint). Every
answer starts with `headline`, which names the folder version; a refusal comes back as data: `refused`,
`status`, `message` (the server's words), `findings` (each with its `fix`), and `stale_paths` for a stale write.
The key: `workspace` names a saved login, else `SPIDERIQ_TOKEN` (one website's key), else the saved login.

| Step | MCP tool | HTTP (under `…/site-builder`) | CLI |
|---|---|---|---|
| your sites | `site_list_sites` | `GET /sites` | `site list` |
| a new site | `site_create(label, niche?, starter?)` | `POST /sites` | `site new` |
| list | `site_list(label)` | `GET /sites/{label}` | `site list <label>` |
| read | `site_read(label, path, version?)` | `GET …/files/{path}` | `site pull` |
| write | `site_write(label, base_version, files, note)` | `POST …/files` | `site push` |
| write one file | `site_write_file(label, path, base_version, content…)` | `PUT …/files/{path}` | `site push` |
| edit | `site_edit(label, path, old_text, new_text, base_version)` | `POST …/edit` | (edit the file, push) |
| check | `site_check(label)` | `POST …/check` | `site check` |
| preview | `site_preview(label, version?, path?)` | `POST …/preview` | `site preview` |
| history, diff | `site_history`, `site_diff(label, from, to?)` | `GET …/history`, `GET …/diff` | `site history`, `site diff` |
| publish, undo | `site_publish(label, version?)` | `POST …/publish` | `site publish`, `site undo --to` |
| starters | `site_starters(slug? vendor? niche? mine?)`, `site_submit_starter` | `GET /starters`, `POST …/starter` | `site starters`, `site submit-starter` |
| publish when slow | `site_publish_when_slow(label, value?)` | `GET/PUT …/publish-when-slow` | `site publish-when-slow` |
| live settings | `site_settings(label, changes?)` | `GET/PATCH /content/settings` | `site settings` |
| addresses | `site_domains(label, action?, domain?)` | `/content/domains…` | `site domains` |

## Steps

Base for HTTP: `https://spideriq.ai/api/v1/dashboard/content/site-builder/sites/{label}`, `Authorization: Bearer <key>`,
no `X-Project-Id` with a key made for one website.

1. **list** — `site_list` / `GET /{label}`: the files, `folder_version`, `published_version`, `last_check`.
2. **read** — `site_read` / `GET /{label}/files/{path}`. Read `AGENTS.md`, `PARTS.md`, then the file you change.
   Keep the `folder_version` it answers: it is your `base_version`.
3. **write** — `site_write` / `POST /{label}/files` `{base_version, files: [{path, content}], note}`: 1–50 files,
   ONE version. Pictures: `{path: "media/x.jpg", from_url}` or `content_base64`. Small change: **edit**
   `site_edit` / `POST /{label}/edit` `{path, old_text, new_text, base_version}` (`old_text` must appear exactly once).
4. **check** — `site_check` / `POST /{label}/check`: one report (`pass | warn | fail | error`), a picture per page,
   every finding with `file`, `line`, `fix`. Apply each `fix` word for word, write, check again. Always check
   before anyone publishes: publish refuses a version whose last check was not `pass` or `warn`.
5. **preview** — `site_preview` / `POST /{label}/preview`: a link for 15 minutes. Give it to the person.
6. **publish** — `site_publish` / `POST /{label}/publish` once the check is `pass` or `warn`; tell the person
   what went live. A key made for one website publishes it, its build key too. **Undo = publish an older
   version** (`site_history` lists them; `site_publish(version=<n>)`). Never ask for, store or use a publish
   key yourself.

Every call with its example and errors: `https://publish.spideriq.ai/docs/api-reference/site-builder`.

## Rules that are not obvious

- **Saved is not live.** A write makes a version; nothing reaches visitors before a publish of a version
  whose check was `pass` or `warn`.
- **`site.html` is a draft.** Its settings go live at publish, only the fields that differ from the last
  published `site.html`. A field the owner changed in the dashboard, and the draft also changed, keeps the
  draft's value: `folder.settings_conflict` (warn) names it. Tell the person.
- **Stale is per file.** 409 `folder.stale_version` names `stale_paths` (the tools add `next`): read those
  again, apply your change to the new text, write with the new `base_version`. Your other files were not the
  problem. Two agents writing different files from one base both succeed.
- **Outside changes become versions.** A change made in the dashboard shows up as a version authored
  `outside: settings|pages|sections`; read before you write.
- **A finding inside a ready-made part is a warn** that does not block publishing. A fail in your own section does.
- **Speed.** `speed.*` fails block publishing unless the owner turned on publish-when-slow; make the page lighter
  first (smaller pictures, fewer scripted sections).
- **A key made for one website** reaches that website's tools, settings and domains only. Its build key saves
  settings, writes domains, publishes and undoes, live at once (`site_settings`, `site_domains`, `site_publish`:
  they name the site's own project from its label); settings in `site.html` wait for a publish.
  `PUT …/publish-when-slow` and starters need the publish key: the build key gets 403 `SITE_KEY_NEEDS_PUBLISH`.
  A key's settings save passes the `<head-code>` script lint (422 with `findings`), and a save with `base` (the
  values you read) is refused with 409 `settings.changed_meanwhile` for a field someone changed meanwhile:
  nothing is saved; ask the person.
- **Its forms, funnels and booking services**, with the same key: open the lenses `forms/form` (questions),
  `funnels/funnel` (steps, order, an A/B split as `test | split | | page-a 50%; page-b 50%`) and `booking/services`
  (name, length, price) at `/dashboard/lenses`. A save over a live form, and every funnel save, waits for the
  person to make it live. Under `/dashboard/projects/{project_id}/` only: `POST content/funnels` with `kind`,
  `name`, `tags` makes one; `…/{flow_id}/archive` removes one nobody can open; `…/{flow_id}/analytics` and
  `booking/flows/{flow_id}/submissions` read its counts and answers; `booking/services` lists, adds, changes and
  archives services. Another website's form or funnel is 404.
- **Business facts** live once, in `<account>` in `site.html`; a footer whose phone or address differs is a warn.
  Closed days: `<closed from="2026-12-24" to="2026-12-26" note="Christmas"/>` inside `<account>`, one per stretch
  (dates `YYYY-MM-DD`, at most 50, note up to 120); the website stops showing one once its last day has passed.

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
