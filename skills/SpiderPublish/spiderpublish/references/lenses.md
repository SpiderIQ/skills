# Lenses — one door for every lens

> **For an agent that reads or changes a lens**: the website (lens `site`) or any other lens
> `lens list` shows. The same calls work for every lens, by HTTP, MCP and CLI. The website's
> own site-builder tools (`site-folder.md`) still work and answer the same.

## When to use

| You want to… | Use |
|---|---|
| see which lenses this key may open | `lens list` |
| read, change, look back at or undo any lens with one set of calls | **this page** |
| check, preview or publish a website, or use its starters | `site-folder.md` (those stay on the site-builder tools) |
| the website as files on disk | `local-development.md` § `spideriq site` |

## The calls

Base: `https://spideriq.ai/api/v1/dashboard/lenses` (or `/api/v1/dashboard/projects/{project_id}/lenses`).
A name may hold a slash: `booking/services` is one lens. Site members: `members/*` (`members.md`).
Directory listings and categories: `directory/listings`, `directory/categories` (`directory-pages.md` § The directory lens).
Courses: `course/outline`, `course/learners`, `course/emails` (`courses.md` § In chat).
Forms: `forms/form`, one instance per form (its `flow_id`; `instance_names` gives the names). Open answers
`form.txt` (one line per question: `key | type | label | required | help | options`) and `form.json` (read only).
A line left out keeps its question; `delete <key>` removes one. A draft or paused form takes the save at once;
on a live form the save is held (`lens.held`) and visitors keep the old form until a PERSON makes it live.
Funnels: `funnels/funnel`, one instance per funnel (its `flow_id`). Open answers `funnel.txt` (one line per step,
in visitor order: `key | kind | page | next`) and `funnel.json` (read only). `delete <key>`, `rename <old> <new>`.
EVERY save is held, draft funnel included (visitors can open a draft funnel). A broken path is refused naming
the step: `lens.unknown_step`, `lens.step_unreachable`, `lens.step_loop`, `lens.checkout_first`.

| Call | HTTP | MCP (`@spideriq/mcp`) | CLI |
|---|---|---|---|
| list | `GET /lenses` | `lens_list` | `spideriq lens list` |
| schema | `GET /lenses/{name}/schema` | `lens_schema` | `spideriq lens schema <name>` |
| open | `POST /lenses/{name}/open` | `lens_open` | `spideriq lens open <name> [--path p \| --paths a,b] [--version n] [--param k=v] [--cursor c]` |
| save | `POST /lenses/{name}/save` | `lens_save` | `spideriq lens save <name> --base-version v [--file path=local] [--delete path] [--edit path --old-text t --new-text t] [--changes json --base(-versions) json] [--dry-run]` |
| history | `GET /lenses/{name}/history` | `lens_history` | `spideriq lens history <name> [--from n --to n --path p]` |
| undo | `POST /lenses/{name}/undo` | `lens_undo` | `spideriq lens undo <name> [--version n] [--publish] [--key k --at when] [--dry-run]` |
| pending | `GET` · `POST /lenses/{name}/pending` | `lens_pending` (list) | `spideriq lens pending <name>` |

The `lens_*` tools are in `@spideriq/mcp` only. `@spideriq/mcp-publish` answers a `lens_*` call with where to find them.
`instance` names which one (for `site`, the website label); it may be left out when the key reaches only one.

## Steps

1. `lens list`: the lenses, their mode (`draft` or `direct`) and instances.
2. `lens schema <name>`: the fields, the limits, the generated (read-only) files, the scopes.
3. `lens open <name>`: keep the version it answers (`folder_version` for a draft lens, `version` for a direct one).
4. `lens save <name>` with that version as `base_version`. One save is all or nothing.
5. Refused as stale (409)? Only what moved is named: `stale_paths` (files) or `rows` (row, field) with `current`.
   Open those again, redo your change on them, save again. A save of other files from the same version succeeds.
6. `lens history <name>` shows who saved (agent or person), when and what; `--from` gives the diff.
7. `lens undo <name>` puts an older version back as a new version: nothing is lost.
8. An agent's **ask-first** change is not written. It is refused, 403 `lens.ask_first` with the changes in
   `ask_first`; or, on a lens that keeps them, answered **202 with `pending`** (`lens pending <name>` lists it).
   Only the person confirms or drops it (`POST …/pending {id, confirm}` from their own login; an agent key
   403 `lens.person_confirms`). Tell them what waits and why.

## Draft and direct

| | Draft lens (the website) | Direct lens (rows) |
|---|---|---|
| open | files + `folder_version`; `path` one file, `paths` several at one version | rows + `version` |
| save | `files` (1-50: `content`, `content_base64`, `from_url` or `delete`) or one `edit` (`old_text` exactly once: 409 none, 422 several) | `changes` (`{key, values}` or `{key, delete}`) + `base` (the rows as opened) |
| stale | per file | per field: send `base`, or any change since refuses the save |
| goes live | only by publish; `undo --publish` needs the publish scope | at once |
| undo | an older `version` back as a new version | the last change to row `key` (`at`: an older line) |
| `dry_run` | — | save and undo answer what they would write and write nothing |

## Big direct lenses: a page at a time

A direct lens whose schema lists `params` opens one page: `params` filter it, and `cursor` (the `next_cursor` the
page before answered, with the same params) is the next page; `next_cursor` null = the last page. A cursor with
other params is 422 `lens.bad_cursor`. Keep `row_versions`: save sends them as `base_versions` (or `base`);
`base_version` alone is 422 `lens.base_required`.

## Keys

| Key | Reaches |
|---|---|
| a person's login, a PAT | every lens its scopes allow; a missing scope is 403 naming it |
| a key with only a lens's read scope | opens it; save or undo is 403 `lens.read_only_key` |
| a website build key | only `site`, only its own website (another lens 403 `lens.key_not_for_lens`; another website 404); undo restores but never publishes |
| a publish key | also `undo --publish` on a draft lens, except `forms/form` and `funnels/funnel`: only a person's own sign-in makes a form or funnel version live; every key gets 403 `lens.person_publishes` |

A direct lens's scopes are its service's own (the members lenses: `members:read` to open, `members:write` to
save): `lens:build` is not a scope a key can be given. An agent key acts with the role behind it, never more.

## Refusals

Every refusal carries `findings`, each with a `fix`. 404 `lens.unknown`: no such lens, or not for this key.
422 `lens.instance_required`: several instances, name one (`instances` lists them). 409 `folder.read_only`: a
generated file. 409 `folder.stale_version` or `lens.stale`: see step 5.
