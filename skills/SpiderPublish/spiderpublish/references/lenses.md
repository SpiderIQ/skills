# Lenses — one door for every lens

> **For an agent that reads or changes a lens**: the website (lens `site`) or any other lens
> `lens list` shows. The same six calls work for every lens, by HTTP, MCP and CLI. The website's
> own site-builder tools (`site-folder.md`) still work and answer the same.

## When to use

| You want to… | Use |
|---|---|
| see which lenses this key may open | `lens list` |
| read, change, look back at or undo any lens with one set of calls | **this page** |
| check, preview or publish a website, or use its starters | `site-folder.md` (those stay on the site-builder tools) |
| the website as files on disk | `local-development.md` § `spideriq site` |

## The six calls

Base: `https://spideriq.ai/api/v1/dashboard/lenses` (or `/api/v1/dashboard/projects/{project_id}/lenses`).
A name may hold a slash: `booking/services` is one lens. Site members: `members/*` (`members.md`).
Courses: `course/outline`, `course/learners`, `course/emails` (`courses.md` § In chat).

| Call | HTTP | MCP (`@spideriq/mcp`) | CLI |
|---|---|---|---|
| list | `GET /lenses` | `lens_list` | `spideriq lens list` |
| schema | `GET /lenses/{name}/schema` | `lens_schema` | `spideriq lens schema <name>` |
| open | `POST /lenses/{name}/open` | `lens_open` | `spideriq lens open <name> [--path p \| --paths a,b] [--version n]` |
| save | `POST /lenses/{name}/save` | `lens_save` | `spideriq lens save <name> --base-version v [--file path=local] [--delete path] [--edit path --old-text t --new-text t] [--changes json --base json]` |
| history | `GET /lenses/{name}/history` | `lens_history` | `spideriq lens history <name> [--from n --to n --path p]` |
| undo | `POST /lenses/{name}/undo` | `lens_undo` | `spideriq lens undo <name> [--version n] [--publish] [--key k]` |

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
8. A save answered **202 with `pending`** was not written: the change waits for the person (`lens pending <name>`
   lists it; only the person confirms it, from their own login). Tell them what waits and why (`ask_first`).

## Draft and direct

| | Draft lens (the website) | Direct lens (rows) |
|---|---|---|
| open | files + `folder_version`; `path` one file, `paths` several at one version | rows + `version` |
| save | `files` (1-50: `content`, `content_base64`, `from_url` or `delete`) or one `edit` (`old_text` exactly once: 409 none, 422 several) | `changes` (`{key, values}` or `{key, delete}`) + `base` (the rows as opened) |
| stale | per file | per field: send `base`, or any change since refuses the save |
| goes live | only by publish; `undo --publish` needs the publish scope | at once |
| undo | an older `version` back as a new version | the last change to row `key` (`at`: an older line) |

## Keys

| Key | Reaches |
|---|---|
| a person's login, a PAT | every lens its scopes allow; a missing scope is 403 naming it |
| a website build key | only `site`, only its own website (another lens 403 `lens.key_not_for_lens`; another website 404); undo restores but never publishes |
| a publish key | also `undo --publish` on a draft lens |

## Refusals

Every refusal carries `findings`, each with a `fix`. 404 `lens.unknown`: no such lens, or not for this key.
422 `lens.instance_required`: several instances, name one (`instances` lists them). 409 `folder.read_only`: a
generated file. 409 `folder.stale_version` or `lens.stale`: see step 5.
