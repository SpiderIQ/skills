# Community — comments, likes and chat rooms on a site, and moderating them

> **REQUIRES — read before you plan.**
> **Token scopes:** reading needs any `members:*` scope; `community_settings_set` needs `members:write`; hide, unhide, pin, unpin, delete (comments and chat messages), resolving reports and comment bans need `members:moderate`. Without it: **403 `MEMBERS_SCOPE_REQUIRED`** naming the scope. Ask a brand admin; do not retry. Dashboard sessions are not affected.
> **On MCP?** The 18 `community_*` tools are `@spideriq/mcp` (kitchen sink) **only**; `@spideriq/mcp-publish` answers a `community_*` call with a hint naming the kitchen sink. **CLI:** `spideriq community …` and `spideriq members ban-commenting`. **HTTP:** the routes below with the Bearer PAT. **Skill methods:** the same routes as `listComments`, `hideComment`, `unhideComment`, `pinComment`, `unpinComment`, `deleteComment`, `listReports`, `resolveReport`, `banCommenting`, `unbanCommenting`, `listCommentBans`, `listChatRooms`, `listChatMessages`, `hideChatMessage`, `unhideChatMessage`, `deleteChatMessage`, `getCommunitySettings`, `setCommunitySettings` — on the workspace's **default website** only (no site selector); another site = MCP `project` or the CLI `--project`.
> **⚠️ Destructive = preview, then confirm.** Deleting a comment, deleting a chat message and a comment ban take `?dry_run=true` first (returns a `confirm_token`, valid once), then `?confirm_token=…`. A token call with neither is **428 `CONFIRM_REQUIRED`**. The MCP tools and the CLI preview by default.
> **No deploy for moderation.** Every change here is live at once. Putting comments on a page is a page edit (a block); on posts it is a template edit, which a site deploy ships.

Signed-in members of a site (see `members.md`) like and comment on its posts, pages and
docs, and chat in the site's rooms. Comments have **one reply level**: a reply goes under a
top-level comment, never under a reply. Signed-out visitors read comments; **chat is for
signed-in members only.** Members write on the site itself; **no tool posts, edits or likes
as a member.**

---

## Turn it on for a page or a post

| Where | How |
|---|---|
| A page | add a block with `component_slug: "spideriq/community"` (props: `heading`, `likes`, `comments`) |
| Every post (or doc) | put `{% component slug: 'spideriq/community' %}` in the post (or doc) template, then deploy the site |

The block finds its own target: the post, doc or page it renders on. It loads the
`<spideriq-community>` element (SRI-pinned, from `media.cdn.spideriq.ai`), which talks only
to the site's own `/api/community/*` relay, so the member's sign-in cookie never leaves the
site. A signed-out reader gets a sign-in link to the site's own log-in page.

## Chat rooms

Put a block with `component_slug: "spideriq/community-chat"` (prop: `heading`) on a page;
a page edit, no deploy. Rooms make themselves: one named **Everyone** for every active member,
and one per active member type (`members.md` § types), named after the type. **A member sees
and reaches only Everyone and the rooms of their own types**; a room of another type answers
404. There is no tool to create, rename or close a room: add or retire the member type.
Retiring a type hides its room, bringing it back shows the room with its old messages.

- New messages appear within about 5 s while the page is open; the room buttons show an
  unread count (up to 99+), refreshed every 30 s.
- Members edit and delete their own messages and like messages (one like each).
- A member whose types just changed sees the new rooms when their sign-in renews (≤ 15 min).

| Rule | Value | Answer |
|---|---|---|
| Between two messages | 1 s, and 20 a minute | 429 + `Retry-After` |
| Messages per day | 100 in the first 24 h after joining, then 1,000 | 429 |
| Links per message | 1 in the first 24 h, then 5 | 422 `too_many_links` |
| Body | 1 – 2,000 characters of plain text | 422 |
| A posting check cannot be made | — | **503 `community_check_unavailable`** |

## Who may comment (per site)

| Setting | Values | Default |
|---|---|---|
| `comments_enabled` | `true` · `false` (members still read) | `true` |
| `who_may_comment` | `members` (every active member) · `groups` (only `allowed_groups`) | `members` |
| `allowed_groups` | group slugs (`members.md` § groups) | `[]` |

A pending, invited or banned member never comments or chats. Liking needs an active
membership. These settings are for comments only; chat has no on/off setting: take the block
off the page.

## Limits members meet (keyed on the member, not the IP)

| Rule | Value | Answer |
|---|---|---|
| Between two posts | 30 s | 429 `posting_too_fast` + `Retry-After` |
| Comments per day | 10 in the first 24 h after joining, then 200 | 429 `daily_comment_limit` |
| Links per comment | 1 in the first 24 h, then 5 | 422 `too_many_links` |
| Body | 1 – 5,000 characters of plain text | 422 |
| A posting check cannot be made (database error) | — | **503 `community_check_unavailable`**: refused, never let through |

Bodies are plain text: HTML a member types shows as text; `http(s)` links become
`rel="nofollow ugc"` links.

## The moderation verbs

| Do this | MCP | CLI | HTTP (`/api/v1/dashboard/community`) |
|---|---|---|---|
| Every comment (any status, open-report count) | `community_comments_list` | `community comments list --status hidden` | `GET /comments?status=&target_type=&target_id=&member_user_id=&cursor=&limit=` |
| Hide / show again | `community_comment_hide` · `_unhide` | `community comments hide <id>` · `unhide` | `POST /comments/{id}/hide` · `/unhide` |
| Pin / unpin (top-level only) | `community_comment_pin` · `_unpin` | `community comments pin <id>` · `unpin` | `POST /comments/{id}/pin` · `/unpin` |
| Delete (preview first) | `community_comment_delete` | `community comments delete <id> [--confirm tok]` | `DELETE /comments/{id}?dry_run=true` → `?confirm_token=` |
| The report queue | `community_reports_list` | `community reports list --state open` | `GET /reports?state=open\|resolved\|all` |
| Resolve a report | `community_report_resolve` | `community reports resolve <id> --outcome hidden` | `POST /reports/{id}/resolve` `{outcome}` |
| Stop a member commenting until a date | `community_ban_commenting` | `members ban-commenting <user_id> --until 2026-12-31 [--confirm tok]` | `PUT /bans/{member_user_id}?dry_run=true` `{until, reason}` |
| Let them comment again | `community_unban_commenting` | `members unban-commenting <user_id>` | `DELETE /bans/{member_user_id}` |
| Comment bans | `community_bans_list` | `community bans [--all]` | `GET /bans?active_only=` |
| Who may comment | `community_settings_get` · `_set` | `community settings get` · `set --off` · `set --who groups --groups vip` | `GET` · `PUT /settings` |

**Chat:**

| Do this | MCP | CLI | HTTP (`/api/v1/dashboard/community`) |
|---|---|---|---|
| Every room: name, open or not, time of the last message | `community_rooms_list` | `community rooms list` | `GET /rooms` |
| Messages (any room, any status) | `community_messages_list` | `community messages list --room <id> --status hidden` | `GET /messages?room_id=&status=&member_user_id=&cursor=&limit=` |
| Hide / show again | `community_message_hide` · `_unhide` | `community messages hide <id>` · `unhide` | `POST /messages/{id}/hide` · `/unhide` |
| Delete (preview first) | `community_message_delete` | `community messages delete <id> [--confirm tok]` | `DELETE /messages/{id}?dry_run=true` → `?confirm_token=` |

- **Resolving** closes every open report on that comment with one outcome: `dismissed`
  (nothing changes), `hidden`, `deleted` (the comment changes too), `banned` (records it;
  the ban is its own preview-then-confirm call).
- A report keeps the comment **as it was when reported** (`body_when_reported`) beside
  `body_now`; `edited_since_report` tells you the author changed it.
- Hiding or deleting a top-level comment takes its replies off the site with it.
- A **comment ban** covers comments and chat. It is not a site ban: the member keeps reading, liking and their login
  (`members_ban` ends their access to the site). It needs a future date, at most 10 years;
  calling it again moves the date.
- `member_user_id` is the login id (`members_list` → `member_user_id`).

## Erase

`members_erase` (see `members.md`) also removes what the member did here, in the same step:
likes, reports they made, read marks, their comment ban, and comments nobody else replied to.

**Other members' replies stay.** A comment others replied to, and the member's chat messages,
stay in place under **"Deleted account"** with a grey ghost, no link back to the member and
their words replaced by "Comment removed" / "Message removed". Messages they had deleted, or
that were hidden, go. When the last reply under such a comment goes, the empty comment goes
with it. A report's kept copy of the comment is cleared.

The preview (`removes_community`) says both numbers: `comments`, `likes` and `messages` are
removed; `kept_as_deleted_account.comments` / `.messages` stay without their author. An author with
`deleted: true` is such an account: it has no `member_user_id`, so it cannot be banned.

## Not in this version

Private messages between two members, notification e-mails, emoji reactions, likes on
comments, reporting a chat message, attachments and pre-moderation are not built. Do not
promise them.
