# Community — comments, likes, chat rooms, follow and 1:1 chat on a site, and moderating them

> **REQUIRES — read before you plan.**
> **Token scopes:** reading needs any `members:*` scope; `community_settings_set` needs `members:write`; hide, unhide, pin, unpin, delete (comments and chat messages), resolving reports and comment bans need `members:moderate`. Without it: **403 `MEMBERS_SCOPE_REQUIRED`** naming the scope. Ask a brand admin; do not retry. Dashboard sessions are not affected.
> **On MCP?** The 19 `community_*` tools are `@spideriq/mcp` (kitchen sink) **only**; `@spideriq/mcp-publish` answers a `community_*` call with a hint naming the kitchen sink. **CLI:** `spideriq community …` and `spideriq members ban-commenting`. **HTTP:** the routes below with the Bearer PAT. **Skill methods:** the same routes as `listComments`, `hideComment`, `unhideComment`, `pinComment`, `unpinComment`, `deleteComment`, `listReports`, `resolveReport`, `banCommenting`, `unbanCommenting`, `listCommentBans`, `listChatRooms`, `listChatMessages`, `hideChatMessage`, `unhideChatMessage`, `deleteChatMessage`, `getCommunitySettings`, `setCommunitySettings` — on the workspace's **default website** only (no site selector); another site = MCP `project` or the CLI `--project`.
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
| Body | 1 – 2,000 characters of plain text (may be empty with a picture or voice note) | 422 |
| A posting check cannot be made | — | **503 `community_check_unavailable`** |

## Replies, links, unread, typing, pictures, mentions, alerts

In every room, group or 1:1, for a signed-in member (migration 728). Under
`/api/v1/content/community/rooms/{room_id}`, member Bearer token or the site's member cookie.
**Writes re-check the member live** (a sign-out, ban or erase stops them at once: 401
`invalid_session` · 403 `membership_closed` · 503 `unavailable`); reads take the token. Every
route below is limited per member (429 `rate_limited` + `Retry-After`; a limit that cannot be
counted = 503). Not reachable from a website yet: the site relay `/api/community/*` does not
carry these routes (phone apps and own front ends call the API).

| Do this | Route | Limit |
|---|---|---|
| Post with a reply, files, mentions | `POST /messages` `{body, reply_to_id?, attachment_ids?, mentions?}` | the posting limits above |
| One message by its link (`link_path`) | `GET /messages/{message_id}` → `{room_id, message}` | 240 / min (reads) |
| The page around a link | `GET /messages?around={message_id}&limit=` → adds `has_more_after` | — |
| A thread (first message + replies) | `GET /messages/{message_id}/thread?after=&limit=` | reads |
| Follow / stop following a thread | `PUT` · `DELETE /messages/{message_id}/follow` (any message of it) | 60 / min (marks) |
| Mark unread from a message (me only) | `POST /unread` `{message_id}` (JSON only) | marks |
| Remove a 1:1 chat from my list / put it back | `PUT` · `DELETE /hidden` | marks |
| I am typing / stopped | `PUT` · `DELETE /typing` (lasts 6 s: send again while typing) | 40 / min |
| Who is typing | `GET /typing` → `{members, poll_after_s: 3}` | reads |
| Upload a picture or voice note | `POST /attachments` (the file as the body, or multipart `file` with a Bearer) → 201 `{id, …, expires_in_s}` | 30 / hour |
| Open a file | `GET /attachments/{attachment_id}` → 302 to a 5-minute link | 300 / min |

- **A reply** names one message of the same room (another room's = 404 `message_not_found`).
  Each message then carries `reply_to` `{id, removed, author, excerpt}` (removed: that message
  is gone or from a blocked member), `thread_root_id`, `reply_count`, `attachments`,
  `mentions` and `link_path`.
- **Unread**: the read mark moves just below the message and the room shows `marked_unread:
  true` for me only; reading the room (`POST /read`) clears it.
- **Hide**: a 1:1 chat only (a group room = 409 `not_a_direct_room`). The other member is
  not told. It comes back with the next message, or when I open it again. A chat with a
  deleted account can be hidden.
- **Files**: at most 4 a message, 8 waiting to be sent, sent within the hour. Pictures
  (JPEG, PNG, WebP, GIF, at most 5 MB) are re-encoded to WebP, at most 1,600 px a side, with no
  camera or location data. Voice notes are M4A or WebM audio (no video track), at most 3 MB
  and 5 minutes, their title, date and tags blanked. 413 `picture_too_large` ·
  `voice_note_too_large` · `voice_note_too_long` · 415 `not_a_picture_or_voice_note` · 422
  `attachment_not_found` (not my upload to this room, or already sent) · 503
  `attachments_unavailable`. The files are in a private store, never in the brand's media
  library; a file opens only for a member who may see its message (404 otherwise).
- **Mentions**: member ids from the people search, in group rooms only (422
  `mentions_not_here`), only while members see each other (422 `mentions_off`), and only of
  members who may open the room, not blocked, not me (422 `mention_not_found`).
- **Words** keep a small formatting set: `**bold**`, `*italic*` or `_italic_`, `~~struck~~`,
  `` `code` ``. Anything else a member types, HTML included, shows as text.
- **The phone alert** of a new message goes to the other member of a 1:1 room, to the members
  a group message names, and to those following its thread: never to the author, across a
  block, to a member who cannot open the room, or to a phone whose "Alerts on this phone" is
  off. It says only "You have a new message" (no words, no name) and carries the room and
  message ids.

## Between members: follow, 1:1 chat, block, report

Members do these themselves on the site, in the phone app or in React blocks; **no tool does
them for a member.** A member is named by their id on this site (`member_id`: the link id of
their profile page; every message author and list entry carries it) or `me`; another site's
id is a 404. Routes (member session, through the site relay `/api/community/*` or the API with
the member's Bearer token), under `/api/v1/content/community`:

**Which site** (these routes, and the comments, likes and chat rooms above). A site page sends its
own host. A phone calling `https://spideriq.ai` with only a Bearer token (no member cookie) is on
**the token's own site**; a token for another site than the host named is **403** `other_site`. A
token that expired or whose account is gone is **401** `invalid_session`, also on the reads a
signed-out visitor may make: sign the app out.

| Do this | Route | Needs the switch |
|---|---|---|
| Follow / stop | `PUT` · `DELETE /members/{member}/follow` (repeat = no change) | yes |
| Who they follow / who follows them | `GET /members/{member}/following` · `/followers?cursor=&limit=` | yes |
| Open the 1:1 room (made on first contact) | `POST /direct/{member}` `{body?}` → `{room, created, message}` | yes |
| Block / unblock | `PUT` · `DELETE /members/{member}/block` | no |
| My blocks | `GET /blocks` | no |
| Report a member (and one of their messages) | `POST /members/{member}/report` `{reason, note?, message_id?}` | no |

- **The switch** `follows_and_dms_enabled` (per site, **off** by default; `community settings
  set --follows-dms on`). Off = follow and 1:1 routes and rooms answer 404. Block and report
  always work.
- **A 1:1 room** is then a room like the others: `GET /rooms` lists it (`kind: "direct"`,
  `member`, unread), and messages, edit, delete, like, read and polling use `/rooms/{id}/…`.
  Only its two members open it; anyone else gets 404.
- Another member's follow lists show only while the site lets **members see each other**
  (`members.md`); your own always.
- **A block** works both ways: no new 1:1 messages, the follows between them go, and neither
  sees the other in people and follower lists or in group-room messages. The blocked member is
  not told: they get 403 `member_unavailable`, the same answer for a block either way.
- Limits (per member): follow 20 a minute, 300 a day (50 in the first day); a new person to
  message 5 a minute, 30 a day (5 in the first day); member reports 5 a minute, 20 a day (5 in
  the first day) → 429 + `Retry-After`. A banned member (comment ban) cannot follow or
  message. A check that cannot be made = **503**, never allowed.

## Who may comment (per site)

| Setting | Values | Default |
|---|---|---|
| `comments_enabled` | `true` · `false` (members still read) | `true` |
| `who_may_comment` | `members` (every active member) · `groups` (only `allowed_groups`) | `members` |
| `allowed_groups` | group slugs (`members.md` § groups) | `[]` |
| `follows_and_dms_enabled` | members follow each other and chat 1:1 | `false` |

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
| The report queue (comments and members) | `community_reports_list` | `community reports list --state open` | `GET /reports?state=open\|resolved\|all` |
| Resolve a report | `community_report_resolve` | `community reports resolve <id> --outcome hidden` | `POST /reports/{id}/resolve` `{outcome}` |
| Stop a member commenting until a date | `community_ban_commenting` | `members ban-commenting <user_id> --until 2026-12-31 [--confirm tok]` | `PUT /bans/{member_user_id}?dry_run=true` `{until, reason}` |
| Let them comment again | `community_unban_commenting` | `members unban-commenting <user_id>` | `DELETE /bans/{member_user_id}` |
| Comment bans | `community_bans_list` | `community bans [--all]` | `GET /bans?active_only=` |
| Who may comment; follow + 1:1 on/off | `community_settings_get` · `_set` | `community settings get` · `set --off` · `set --who groups --groups vip` · `set --follows-dms on` | `GET` · `PUT /settings` |
| Whom a member blocked, who blocked them | `community_member_blocks` | `community member-blocks <user_id>` | `GET /members/{member_user_id}/blocks` |

**Chat:**

| Do this | MCP | CLI | HTTP (`/api/v1/dashboard/community`) |
|---|---|---|---|
| Every room: name, open or not, time of the last message | `community_rooms_list` | `community rooms list` | `GET /rooms` |
| Messages (group rooms, any status) | `community_messages_list` | `community messages list --room <id> --status hidden` | `GET /messages?room_id=&status=&member_user_id=&cursor=&limit=` |
| Hide / show again | `community_message_hide` · `_unhide` | `community messages hide <id>` · `unhide` | `POST /messages/{id}/hide` · `/unhide` |
| Delete (preview first) | `community_message_delete` | `community messages delete <id> [--confirm tok]` | `DELETE /messages/{id}?dry_run=true` → `?confirm_token=` |

- **Resolving** closes every open report on that comment with one outcome: `dismissed`
  (nothing changes), `hidden`, `deleted` (the comment changes too), `banned` (records it;
  the ban is its own preview-then-confirm call).
- **A member report** (`kind: "member"`) sits in the same queue: `comment_author` /
  `reported_member_user_id` is the member reported; `message_id` + `body_when_reported` the
  message it names, if any. Resolving closes every open report about that member; `hidden` /
  `deleted` act on that message (422 `no_message_named` when it names none).
- **1:1 messages are never listed for staff.** A 1:1 message opens to staff (read, hide,
  delete) only once a member report names it.
- A report keeps the comment **as it was when reported** (`body_when_reported`) beside
  `body_now`; `edited_since_report` tells you the author changed it.
- Hiding or deleting a top-level comment takes its replies off the site with it.
- A **comment ban** covers comments and chat. It is not a site ban: the member keeps reading, liking and their login
  (`members_ban` ends their access to the site). It needs a future date, at most 10 years;
  calling it again moves the date.
- `member_user_id` is the login id (`members_list` → `member_user_id`).

## Erase

`members_erase` (see `members.md`) also removes what the member did here, in the same step:
likes, reports they made, read marks, their comment ban, comments nobody else replied to,
their follows and blocks (both ways), the mentions of them, the threads they follow and their
typing. Their pictures and voice notes stop opening at once and their files are then deleted.
Reports about them stay for staff, naming nobody.

**Other members' replies stay.** A comment others replied to, and the member's chat messages,
stay in place under **"Deleted account"** with a grey ghost, no link back to the member and
their words replaced by "Comment removed" / "Message removed". In a 1:1 room the other member
keeps the room with a "Deleted account" in it and cannot write there any more (409
`member_gone`); the room goes when both are gone. Messages they had deleted, or
that were hidden, go. When the last reply under such a comment goes, the empty comment goes
with it. A report's kept copy of the comment is cleared.

The preview (`removes_community`) says both numbers: `comments`, `likes` and `messages` are
removed; `kept_as_deleted_account.comments` / `.messages` stay without their author. An author with
`deleted: true` is such an account: it has no `member_user_id`, so it cannot be banned.

## Not in this version

Notification e-mails for new messages, muting a room, group 1:1 (more than two), emoji
reactions, likes on comments, pre-moderation, video files, and follow / message / reply /
picture buttons in the site's `<spideriq-community>` element are not built (the routes are; a
phone app or a React block calls them). A website reaches the reply, file and typing routes
only once the site relay carries them. Do not promise them.
