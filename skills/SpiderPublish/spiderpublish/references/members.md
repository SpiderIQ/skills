# Site members — who can sign in to a site, their profiles, bans and erasure

> **REQUIRES — read before you plan.**
> **Token scopes:** `members:read` (lists), `members:write` (invite, approve, type, groups, profile values, the profile schema), `members:moderate` (ban, unban, delete a login, erase). A token without the scope gets **403 `MEMBERS_SCOPE_REQUIRED`** naming the scope — ask a brand admin to grant it; do not retry. Dashboard sessions are not affected.
> **On MCP?** The 14 `members_*` tools are `@spideriq/mcp` (kitchen sink) **only**. **CLI:** `spideriq members …`. **HTTP:** the routes below with the Bearer PAT. **Skill methods:** the same routes as `listMembers`, `getMemberLogin`, `getMemberActivity`, `inviteMember`, `approveMember`, `setMemberType`, `setMemberGroups`, `banMember`, `unbanMember`, `deleteMemberLogin`, `eraseMember`, `getMemberProfile`, `setMemberProfile`, `getMemberProfileSchema`, `setMemberProfileSchema` — a method that takes `link_id` acts on that member's own site; `inviteMember`, `setMemberGroups` and the profile schema act on the workspace's **default website** (no site selector); another site = MCP `project` or the CLI `--project`.
> **⚠️ Destructive = preview, then confirm.** Ban, delete login and erase take `?dry_run=true` first (returns a `confirm_token`, valid once), then `?confirm_token=…` to act. A token call with neither is **428 `CONFIRM_REQUIRED`**. The MCP tools and the CLI preview by default.
> **No deploy needed.** Member changes are live at once; the "My profile" page is served by the site itself.

Members are the people who sign up and sign in **on a brand's own website** — a separate
identity world from dashboard users. One person on two sites is **two member rows**
(one per site) sharing **one login**.

---

## Two ids — use the right one

| Id | Where you get it | Used by |
|---|---|---|
| `link_id` | `id` on each `members_list` row | everything about one member on one site: approve, type, ban, unban, delete login, erase, profile |
| `user_id` | `member_user_id` on the same row | `members_set_groups` only (groups belong to the login on the bound site) |

## The verbs

| Do this | MCP | CLI | HTTP |
|---|---|---|---|
| List (pending first, keyset pages) | `members_list` | `members list --status pending` | `GET /api/v1/dashboard/idap/leads/users?q=&site=&type=&status=&limit=&cursor=` |
| One member: login + activity | `members_get` | `members get <link_id>` | `GET /api/v1/crm/site-users/users/{link_id}/login` · `/activity` |
| Invite to the bound site | `members_invite` | `members invite <email> --login-url …` | `POST /api/v1/dashboard/members/invite` |
| Approve a pending member | `members_approve` | `members approve <link_id>` | `POST …/users/{link_id}/approve` |
| Change their type | `members_set_type` | `members set-type <link_id> <type>` | `POST …/users/{link_id}/type` `{member_type}` |
| Replace their groups | `members_set_groups` | `members set-groups <user_id> g1 g2` | `PATCH /api/v1/dashboard/members/{user_id}` `{groups}` |
| Ban (preview → confirm) | `members_ban` | `members ban <link_id>` then `--confirm <token>` | `POST …/users/{link_id}/ban?dry_run=true` → `?confirm_token=` |
| Unban | `members_unban` | `members unban <link_id>` | `POST …/users/{link_id}/unban` |
| Delete their login on the site | `members_delete_login` | `members delete-login <link_id>` | `DELETE …/users/{link_id}/login?dry_run=true` → `?confirm_token=` |
| Erase from one site | `members_erase` | `members erase <link_id>` | `POST …/users/{link_id}/erase?dry_run=true` → `?confirm_token=` |

`invite`, `set_groups` and the profile schema act on the **bound site** (`spideriq.json`, or the
`project` argument / `--project`). The rest name the site through the member's `link_id`.

**Ban has no end date.** A site ban lasts until `members_unban`; access ends within one session
refresh (15 minutes at most) and the person's login on other sites is untouched. There is no
`--until` — do not invent one by scheduling an unban unless the brand asks for exactly that.

**Delete login vs erase.** Delete login removes their sign-in on that site; the CRM Person and
the member row's history stay, and they may sign up again. Erase removes the login, the member
row and the values of this site's profile fields together (the CRM Person itself stays); the
preview lists the fields it will clear, and which comments and chat messages go or stay under
"Deleted account" (`community.md` § Erase). Neither can be undone.

---

## Profiles — which People fields a site shows its members

A site's member profile is a list of **People (contacts) custom fields**, each with three settings:

| Setting | Values | Meaning |
|---|---|---|
| `visibility` | `public` · `members` (default) · `staff` | who may see the value on a profile page (`staff` = only the brand, in the CRM) |
| `editable_by` | `member` (default) · `admin` · `both` | who may change it |
| `required` | `none` (default) · `signup` · `always` | `always` = a member cannot clear it |

Plus one switch, `members_see_each_other` (default **false**): while false, every member sees
only their own profile at `/members/profile`; when true, an active member's page
`/members/<link_id>` shows its `public` (and, to signed-in members, `members`) fields.

```
members_profile_schema_get                       # fields + the switch + People fields not used yet
members_profile_schema_set fields=[{"key":"bio"},{"key":"city","visibility":"public"}]
members_profile_get  link_id=…                   # every field, as staff see it
members_profile_set  link_id=… values={"tier":"Gold","city":null}   # admin-editable fields; null clears
```

- Every `key` must already exist as a People custom field (create it under CRM custom fields
  first) — an unknown key is **422 `UNKNOWN_PROFILE_FIELD`**.
- 🔴 `visibility: public` is **not** the custom field's own `is_public` flag (that one publishes
  leads data). Never flip `is_public` to show a field to members.
- Values are type-checked by the custom field's type; a bad value is 422 naming the key.
- Members edit their own values at **`https://<site>/members/profile`** (sign-in required; the page
  sends them to `/login` and back). Link to it from the site's nav — no page to build.

## Sign-in summary

Each member row carries `last_sign_in_at`, `last_device_family` (`iPhone`, `Android phone`,
`Mac`, `Windows`, … `Other`) and `last_country` (two letters, or null). That is all: no IP
address, user agent string or token is ever stored on the member row or returned by these routes.

## Phone app sign-in

A site's own phone app (built by OPVS) signs a member in on the **site's own sign-in page**, with
every way that page already offers (password, sign-in link, code, provider). Turn it on by listing
the app; an empty list turns it off.

```
spideriq members phone-apps set gusto=com.gusto.app --project <project_id>
spideriq members phone-apps get --project <project_id>
# HTTP: GET|PUT /api/v1/crm/site-users/{project_id}/phone-apps  {apps:[{scheme, bundle_id}]}  (members:write to change)
```

| URL the app is given | Is |
|---|---|
| `memberSignInUrl` = `https://<site>/api/auth/app/sign-in` | the page the app opens with `code_challenge` (S256), `code_challenge_method=S256`, `redirect_uri=<scheme>://member-sign-in`; it sends a one-time code (60 s, single use) back to that app only |
| `membersUrl` = `https://spideriq.ai/api/v1/content/members/app` | one URL for every site: `POST /sign-in/complete` `{code, code_verifier}` → `{access_token, refresh_token, expires_in, website_id, member_id}`; `POST /token/refresh` `{refresh_token}`; `GET /members/me` (Bearer) → `{website_id, member_id}` |

- The access token is the site's member JWT (`Authorization: Bearer` works on every member route);
  `expires_in` is the site's idle session length (15 minutes at most). `website_id` is the site's
  project id, `member_id` the login id.
- Refresh tokens are used once. Presenting a used one again ends that whole sign-in. A ban, a deleted
  login, removal from the site or the site's absolute session length end it too.
- A redirect that is not exactly `<listed scheme>://member-sign-in`, a missing challenge or `plain` is
  refused on the page; nothing is ever sent to an unlisted app.

## Refusals

| Status · code | Means | Do |
|---|---|---|
| 403 `MEMBERS_SCOPE_REQUIRED` | the token lacks the scope named in the body | ask for the scope; stop |
| 428 `CONFIRM_REQUIRED` | a destructive call with neither dry_run nor a token | preview first |
| 410 / 409 / 403 on confirm | token expired / already used or the row changed / another tenant's token | preview again |
| 400 on `status=banned` via the member PATCH | tokens ban through the ban route | use `members_ban` |
| 403 `FIELD_NOT_EDITABLE` (on profile set) | the field is `editable_by: member` | change the schema, or ask the member |
