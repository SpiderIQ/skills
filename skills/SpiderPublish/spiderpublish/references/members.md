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

**The invite's `login_url`** must be an `https://` address on one of the site's **verified** domains,
or the invite is refused (422, naming the domains) before anyone is added. Leave it out to invite
without an email.

**The mails members get are the site's own.** Reset password, sign-in link, sign-in code, the
invites and the login-email notices carry the site's name, logo, colours and footer, and come from
the site's name. Change their words and design like any site mail: `GET /api/v1/dashboard/content/emails`
lists them (group "Sign-in and invites"), `PUT /emails/{kind}` saves, `PUT /emails/design` styles every
mail. The link or code block cannot be removed, only its button's words; none of these mails can be
turned off.

**Ban has no end date.** A site ban lasts until `members_unban`; access ends within one session
refresh (15 minutes at most) and the person's login on other sites is untouched. There is no
`--until` — do not invent one by scheduling an unban unless the brand asks for exactly that.

**Delete login vs erase.** Delete login removes their sign-in on that site; the CRM Person and
the member row's history stay, and they may sign up again. Erase (the member's own "delete my
account" is the same erase) does three things, and cannot be undone:

- **Removes** the login (when no other site holds it), the member row, this site's profile
  values, galleries, records, phones, business ownerships, and comments and chat (they stay under
  "Deleted account", words removed: `community.md` § Erase).
- **Anonymises** the CRM Person when no other site of the workspace holds them
  (`anonymises_person: true`): name, email, phone and every other CRM field cleared, their list
  memberships, history values and invitations gone. Their bookings keep the time, service and
  status but lose the answers and notes. A Person another site still holds is kept
  (`anonymises_person: false`, `anonymises_person_why` says which).
- **Keeps** only what the law keeps: an order's tax record (`commerce_orders`: buyer email,
  amount, currency, lines, payment id, status, date), and every other site's membership.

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

### Sections — a profile per member group (a pet holder's pets, a groomer's salon)

A profile can be cut into **sections**, each with a `title`, a `kind`, the member **`groups`** whose
profiles carry it (none = every member) and who **sees** it (`visibility`). No sections = one default
section holding every field, so a profile made before sections answers exactly as before.

| `kind` | Shows | Set with |
|---|---|---|
| `fields` | the profile fields that name it (`fields[].section`; a field naming none falls into the first `fields` section) | fields |
| `records` | the member's **published** records of `collection` (one the site opened to members): a holder's pets | `collection` |
| `gallery` | gallery fields only | fields |
| `business` | the published directory listings of the businesses the member owns (read only) | — |
| `services` | what the member's staff page books | — |

- A member's groups: their member type on the site, plus **`business_owner`** while they own a business
  there. A person in two groups carries both groups' sections.
- A field may also name `groups` (only those profiles carry it) and, with `required: signup`,
  `signup_groups` (only those groups are asked for it at sign-up; none = every group).
- 🔴 A field is never seen wider than its section: a `public` field in a `members` section is
  **422 `FIELD_WIDER_THAN_SECTION`**. Other refusals: `UNKNOWN_SECTION`, `SECTION_HOLDS_NO_FIELDS`,
  `NOT_A_GALLERY_FIELD`, `SIGNUP_GROUPS_NEED_SIGNUP`, `COLLECTION_NOT_OPEN_TO_MEMBERS`.
- **Pets are seen by members** unless their records section is `public`.
- 🔴 Widening who sees a section is the person's call: ask before you send it (the lens asks first).

```
members_profile_schema_set fields=[{"key":"bio","visibility":"public","section":"about"},
    {"key":"salon","visibility":"public","section":"salon","groups":["business_owner"]}]
  sections=[{"key":"about","title":"About","kind":"fields","visibility":"public"},
    {"key":"pets","title":"My pets","kind":"records","collection":"pets","visibility":"members"},
    {"key":"salon","title":"My salon","kind":"fields","groups":["business_owner"],"visibility":"public"}]
spideriq members profile-schema sections --file sections.json   # sections only; the fields are kept
```

`sections` left out of a save = the stored ones stay; `[]` = none. The profile answers
(`/content/members/profile`, `/people/{id}`, `/people/by-handle/{h}`) keep `fields[]` as it was and
add **`sections[]`**, only those this viewer may see, each listing its `field_keys` (or its
`records` / `listings` / `services`), and **`counts`** `{records, followers, following}`.

### A gallery field

A People custom field of type `gallery` holds pictures. Put it in the profile like any other field:

- **The member fills it** on `/members/profile`: add (JPEG, PNG, WebP or GIF, 5 MB each, 24 at most), move, remove. The
  first upload makes the gallery. Phone apps use `POST /content/members/profile/galleries/{key}/pictures` (multipart
  `file`), `PUT …/order` with `{"asset_ids": [...]}` and `DELETE …/pictures/{asset_id}`.
- **`visibility` decides who sees it.** `members` pictures are never in a visitor's page, `staff` ones never on the site.
  A member's gallery is never in the keyless gallery read, also when the field is public.
- **You can set it instead** (`members_profile_set values={"photos":"<gallery id>"}`) to one of your own galleries. The
  member then sees it but cannot change it. A member's gallery cannot be given to another person (422).
- Erasing the member deletes the gallery and its files; the preview counts them (`removes_galleries`,
  `removes_gallery_pictures`).

## Sign-in summary

Each member row carries `last_sign_in_at`, `last_device_family` (`iPhone`, `Android phone`,
`Mac`, `Windows`, … `Other`) and `last_country` (two letters, or null). That is all: no IP
address, user agent string or token is ever stored on the member row or returned by these routes.

## A new member proves their email with a code

On by default for every site. A member who joins with email + password gets **no session**
until they type the 6-digit code the site emails them (the site's own brand, never SpiderIQ's).
The code lasts 10 minutes; 3 wrong tries end it; a new one can be sent (the brick waits 30 s).
A password sign-in of a login whose address is not proven yet sends a fresh code and answers
the same way. Logins that existed before the switch, and Google, SSO, sign-in links, sign-in
codes and invite links, count as proven: they are never asked.

```
# HTTP: GET /api/v1/dashboard/members/email-check            -> {enabled}
# HTTP: PUT /api/v1/dashboard/members/email-check {enabled}  -> {enabled, was}
#   members:write + a brand admin (the same as the members wall); audited.
```

What a sign-up form sees (the `<spideriq-auth>` brick v0.8.0 does all of this):

| Call | Answer when the code is owed | Then |
|---|---|---|
| `POST /api/auth/sign-up/email` | 200 `{code: "email_code_required", message}`, no cookie | show the code step |
| `POST /api/auth/sign-in/email` (right password, unproven) | 403 `{code: "email_code_required"}` | show the code step |
| `POST /api/auth/email-otp/verify-email {email, otp}` | 200 + the member cookie | signed in |
| `POST /api/auth/email-otp/send-verification-otp {email, type: "email-verification"}` | 200 `{success: true}`, whoever asks | a new code |

A wrong password stays the usual 401, and "send a new code" answers the same for any
address, so neither says whether an account exists. Off = sign-up signs in at once, as before.

## The terms a new member agreed to

Set the site's **terms version**: the "Last updated" date (or any short label) of the site's own
Terms page. Each new member keeps the value of the moment they join, with the time
(`terms_version`, `terms_accepted_at`). It is kept on every way in: email sign-up, an accepted
invite, a phone app's sign-up, and the first Google, SSO or Apple sign-in.

```
# HTTP: GET /api/v1/dashboard/members/terms-version                      -> {terms_version}
# HTTP: PUT /api/v1/dashboard/members/terms-version {terms_version}      -> {terms_version, was}
#   at most 64 characters, one line; null or "" = none. members:write + a brand admin; audited.
```

- **Members who joined before** have `null`: they are never given a date they did not see.
- **A change** applies to members who join after it. Nobody is asked again.
- **No version set** = nothing is kept for new members (both `null`).
- **Not kept** for members the server makes without a sign-up form: a dashboard invite that is not
  taken up, a directory listing claim, a booking that makes the booker a member.
- **Where you read it:** each row of `GET /api/v1/dashboard/members`, the `terms_version` and
  `terms_accepted` columns of the `members/members` lens (read only), the member's own
  `GET /content/members/profile` (My account) and the staff read
  `GET /api/v1/crm/site-users/users/{link_id}/profile` (`members_profile_get`).
- The wording on the sign-up form ("By creating an account you agree to …") is the site's own
  page: write it there, or in the sign-up brick's `signup-terms` line (next section). An erase
  removes the record with the member.

## The site's terms line on sign-up

The `<spideriq-auth mode="signup">` brick (from the release after v0.8.2) can show one line
between "Confirm password" and "Create account", with links to the site's terms and privacy
pages. The site sets it on the element; nothing is stored and sign-up is never blocked (no
checkbox). The terms version a member agreed to is kept by the server, not by this line.

| Attribute | Value |
|---|---|
| `signup-terms` | the sentence, plain text, at most 300 characters (longer = not shown). `{terms}` and `{privacy}` mark where the links go |
| `terms-href` · `privacy-href` | `https://…` or a path on the site (`/terms`). Any other address (`javascript:`, `data:`, `http:`, `//host`) shows the words without a link |
| `terms-label` · `privacy-label` | the link words; default `Terms of Use` and `Privacy Policy` |

```html
<spideriq-auth mode="signup" auth-target="site_members"
  signup-terms="By creating an account you agree to the {terms} and have read the {privacy}. You must be 18 or older."
  terms-href="/terms" privacy-href="/privacy"></spideriq-auth>
```

The sentence is drawn as text, never HTML, in the brick's muted text colour (`theme.muted`; links
in `theme.primary_color`). Links open in a new tab. No `signup-terms` = the form looks as before.
A page with no password form shows the line above the social buttons. The log-in form never shows
it. Two wrappers do not pass these attributes on yet, so only a page that writes the element
itself can set them: the publish-sdk `SpiderSignIn` block (a fixed attribute list in
`booking/widgets.tsx`) and the marketplace `spideriq/auth-login` block (a fixed list in its template).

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
| `membersUrl` = `https://spideriq.ai/api/v1/content/members/app` | one URL for every site: `POST /sign-in/complete` `{code, code_verifier}` → `{access_token, refresh_token, expires_in, website_id, member_id}`; `POST /token/refresh` `{refresh_token}`; `GET /members/me` (Bearer) → `{website_id, member_id, member_type, groups, staff_role}` |

- The access token is the site's member JWT (`Authorization: Bearer` works on every member route);
  `expires_in` is the site's idle session length (15 minutes at most). `website_id` is the site's
  project id, `member_id` the login id.
- `/members/me` also answers, read live on that site: `member_type` (the slug, `null` with no membership
  row), `groups` (slugs) and **`staff_role`**: `"admin"` or `"client"` when the member is the site's own
  team (an active member whose TYPE is Admin or Client), else `null`. Show team-only screens (a phone's
  Shop tab) on `staff_role`, never on `groups`: a site's own group can carry the word `admin`. The answer
  is never another member's; an unreadable membership is 503.
- Refresh tokens are used once. Presenting a used one again ends that whole sign-in. A ban, a deleted
  login, removal from the site or the site's absolute session length end it too.
- A redirect that is not exactly `<listed scheme>://member-sign-in`, a missing challenge or `plain` is
  refused on the page; nothing is ever sent to an unlisted app.

### Open a page of the site, signed in — `POST {membersUrl}/web-link`

A signed-in app that shows one of its site's pages in its own browser (a page lesson, a profile)
asks for a one-time link instead of making the member sign in on the website again:

```
POST https://spideriq.ai/api/v1/content/members/app/web-link
Authorization: Bearer <access_token>
{"path": "/lessons/x"}
→ 200 {"url": "https://<site>/api/auth/app/web-sign-in#t=…", "expires_in": 60}
```

- Open `url` exactly as given. The member is signed in on **the token's own site** (the body never
  names a site), as a sign-in link would, and lands on `path`. The pass is in the `#` part, so it
  never reaches a server log; it works **once**, within **60 s**, on that site only. A used, expired
  or other site's link lands on the site's sign-in page.
- `path` must start with one `/` (no `//`, scheme, host or backslash): else **422** `invalid_path`.
- **401** `invalid_session`: the app's sign-in ended or the account is gone, sign the app out.
  **403** `membership_closed`: banned or waiting for approval. **409** `no_site_domain`.
  **429**: 20 links a minute per member. **503**: retry. Only an app's token works; a website
  cookie token is 401 `invalid_token`.

## Sign-in on your own app's domain

A startup whose own app serves its domain (a Next.js site on a domain added "served by your own
app") can have the whole member sign-in there: password-reset links, sign-in links, invites and
Google sign-in come back to that domain instead of a SpiderIQ-served one. Off by default.

```
# HTTP: PUT /api/v1/dashboard/content/domains/{domain}/own-app/member-pages {on: true|false}
#   200 the domain, with serves_member_pages and member_page_check · 404 no own-app domain by that
#   name on this website · 409 its TXT record is not verified yet · 422 a page did not answer
#   (detail + member_page_check name each one; nothing changes). Dashboard: Domains → the domain.
```

Your app must answer, on that domain, every page a member link lands on. Turning it on fetches
each one first (GET, no redirect followed):

| Path | Used by | Answers when |
|---|---|---|
| `/reset-password?token=…` | the password-reset mail | status below 400 |
| `/login` | the lens invite; the log-in fallback | status below 400 |
| every published log-in and sign-up page of the site (`/<slug>`, with `?invite=…`) | invites | status below 400 |
| `/api/auth/*` relayed to `https://spideriq.ai/api/v1/content/members/auth/*` with `X-Content-Domain: <domain>` | sign-in posts, the sign-in link (`/api/auth/magic-link/verify?…`), Google's return (`/api/auth/sso/callback/<website_id>::google`) | `/api/auth/get-session` is 200 JSON |

- Which host a link names: the one the member asked on, then the own-app domain with this switch
  on, then the primary, then the site's own `*.sites.spideriq.ai` host. An invite (nobody asked)
  goes to the own-app domain. Another website's domain, or an unverified one, is never picked.
- **Google**: the address to add in the site's own Google project, under Authorized redirect URIs,
  is `https://<domain>/api/auth/sso/callback/<website_id>::google` (Users → Authentication lists it
  once the switch is on). Each site has its own Google project; SpiderIQ never changes it.
- **Sign-in limits**: relay with the website's `external` key (`X-Content-Key`) and the visitor's
  own address in `X-SpiderIQ-Visitor-IP`; each visitor then has their own limit. The key must be
  tied to this website: a key of another website, or of none, vouches for nothing (every visitor
  shares the site's one limit). One key's sign-in writes are capped at 120 a minute over all its
  visitors (429 past it, 503 when it cannot be counted). Never send a `site` key from your app.

## Sign in with Apple — the site's own Apple account

A site offers "Sign in with Apple" through **its own** Apple developer account: never a SpiderIQ
Apple app, never a SpiderIQ page between. The owner makes a Services ID and a Sign in with Apple
key at Apple and enters four values in the dashboard (Users → Authentication), or over HTTP:

```
GET    /api/v1/dashboard/apple-sign-in   (members:read)  → {apple: {services_id, team_id, key_id, has_private_key, complete, updated_at} | null, setup}
PUT    /api/v1/dashboard/apple-sign-in   (members:write) {services_id, team_id, key_id, private_key?}  → same shape
DELETE /api/v1/dashboard/apple-sign-in   (members:write) → 204 · 404 when not set up
```

- `private_key` is the `.p8` file's text. It is checked (a real ES256 key) and stored like the
  Google secret: never answered, never logged. Leave it out on a later save to keep the saved key.
  A bad value is 400 with a plain reason; a bad shape is 422.
- `setup` is what the owner enters back at Apple: `domains` and `return_urls`
  (`https://<host>/api/auth/oauth2/callback/apple`, one per verified site host) and `notices_url`
  (`https://spideriq.ai/api/v1/content/members/apple/notices/<project_id>`, Apple's
  Server-to-Server Notification Endpoint). Connect a new domain → add its return URL at Apple.
- Apple shows on the site's login page (`sso/providers` lists `{id: "apple"}`) only once the values
  are `complete`; the login brick and the `auth-login` component need no change. A site without
  them works exactly as before, and its Apple return is refused.
- The same join rules as Google: auto-provision is off by default (only invited people get in);
  banned or erased members are refused. A new member's name is Apple's name, else the email's
  part before `@`; a returning member's name is never overwritten. An `@privaterelay.appleid.com`
  address is a normal email.
- Apple's notices: a member who stops using Apple with the site, or deletes their Apple account,
  loses the Apple link and is signed out on that site, phones included. Email-forwarding changes
  are only logged. The notice must be signed by Apple for that site's Services ID (or one of its
  phone apps' bundle IDs): 200 verified · 400 not Apple's · 503 not set up or Apple's keys
  unreachable (Apple retries).
- Phone apps get Apple through the site's sign-in page (§ Phone app sign-in). A native iOS Apple
  button is not built: it needs a route that trades Apple's identity token.

## The members lenses — the roster, groups, profile fields and page access as tables

Six direct lenses on the one lens door (`lenses.md`), five in this table plus `members/joining`: open the
whole table, change the lines you mean, save once against the version you opened. A change is live at
once; a line left out is kept.

| Lens | One line per | You change | Waits for the person (ask first) |
|---|---|---|---|
| `members/members` | member, by email | `groups` | `status` ban/unban (also `members:moderate`), `role`, a new line (an invite: it emails them) |
| `members/groups` | group, by slug | `name`, `active`; a new slug makes a group (brand Admins only) | a delete (members keep their other groups) |
| `members/profile-fields` | profile field, by key, + `_site` | `visibility`, `editable_by`, `required`, `section`, `groups`, `signup_groups`; a new key puts an existing People custom field on the profile | `_site.members_see_each_other` on; taking a field off |
| `members/profile-sections` | profile section, by key, in order | `title`, `kind`, `groups`, `collection`, `fields` (the keys it holds); a narrower `visibility` | a wider `visibility`, a new public section, a public records section changing collection; a delete |
| `members/page-access` | page, by slug | `access` / `groups` that let fewer people in | anything that lets more people in |

```bash
spideriq lens open members/members --project <site>          # rows by email: name, status, groups, role, joined
spideriq lens save members/members --project <site> --base-version <version> \
  --changes '[{"key":"anna@x.com","values":{"groups":["vip"]}}]'
spideriq lens history members/members --project <site>       # who, when, old -> new; outside changes too
```

- **Scopes**: open needs a members scope; save needs `members:write` (a ban `members:moderate`).
- **Ask first**: 403 `lens.ask_first` lists the changes in `ask_first`. Nothing was written. Show the
  person; their own save is the write. Do not route around it with another tool.
- A member's `name` is their own login name (every site): given with an invite, never changed here.
  No member line is deleted here: erase stays `members_erase` with the person's yes.
- `members/members` is **not one transaction** (`"atomic": false` in the answer): a failed write puts
  the earlier ones back, and a 502 says what could not be.
- "Who joined this week": open `members/members` and read `joined`.
- **Deletes from an agent are held, and nothing is deleted.** In `members/groups` and
  `members/profile-fields` a delete from an agent key comes back in `pending_deletes`: these
  lenses keep no pending changes (`lens pending` lists nothing), so tell the person and let them
  delete it from their own login. A person's delete applies at once. `members/members` and
  `members/page-access` never delete a line (409 `lens.delete_forbidden`).
- **Undo a delete**: `spideriq lens undo members/groups --key <slug>` (or `lens_undo`) brings the
  line back with its editable values. `not_restored` lists what did not come back, for a group
  `needs_approval` on and `owners_can_give`, `is_staff`, `public_profile` off: set them again.
  A group whose members a rule picks cannot come back this way (422 `lens.undo_refused`).

---

## The member's own account (phone app or site)

These routes are the **member's**, not the brand's: they take the member's own sign-in (the site's
member cookie, or `Authorization: Bearer <access_token>` from a phone), never a PAT. All live under
`https://spideriq.ai/api/v1/content/members` (a site's pages reach the same routes through the site).

**Which site.** A site page sends its own host. A phone calling `spideriq.ai` with only a Bearer
token (no member cookie) is on **the token's own site**; a token for another site than the host
named is **403**.

**Checked live.** Delete, the people list, @handle and picture ask the members service on every
call whether this sign-in is still good, so a ban, a deleted login or a revoked phone is refused
at once (**401** sign-in ended · **403** not an active member · **503** the check could not run:
retry after 15 s). A token whose account is gone answers the same way on every route: **401**
`invalid_session` after an erase or the member's own delete, **403** `membership_closed` when the
brand banned the member or deleted their login. Sign the app out on either.
**503** `member_not_ready` is only a new sign-up still being set up: retry after 5 s. Each is
rate-limited per member (**429**, `Retry-After: 60`; **503** when the limit cannot be read).
Nothing is cached (`Cache-Control: no-store`).

### Sign out this phone — `POST /app/token/revoke`

`{"refresh_token": "…"}` → **200** `{"ok": true}` whether or not the token was live (RFC 7009);
ends that phone's sign-in only. A missing token is 400; 429 / 503 as above.

### Sign out everywhere — `POST /me/sign-out-everywhere`

No body → `{"ok": true, "phones": n, "sessions": n}`: every phone and browser of this login **on
this site**; the login on other sites stays signed in. Clears the site cookie.

### Delete my account — `DELETE /me`

| Body | Answer |
|---|---|
| none or `{}` | the preview: `{dry_run, action: "member_self_erase", resource_id, preview, confirm_token, expires_at}` |
| `{"confirm_token": "…"}` | `{"deleted": true, "user_deleted": bool}` and the site cookie cleared |

The token is valid **15 minutes, once**, for this member only. `preview` lists what goes: the
login itself (`deletes_login`: false when another site still holds it, null when that could not be
checked), this site's profile values, the picture (`removes_picture`), the @handle
(`removes_handle`), phones, and comments/chat under "Deleted account" — the same erase
the brand runs. `anonymises_person` says whether my name, email and phone leave the CRM too
(false only while another site of the brand holds me), `removes_booking_answers` how many
bookings lose what I wrote, and `keeps` what the law keeps (orders). Other sites keep the member; `user_deleted` is true only when no site holds the
login any more. Refusals: 410 token expired · 409 already used or the account changed · 403 a
token not this member's · 422 an unknown body field · **503 the members service could not delete
the login — nothing was removed**, try again.
A member who signed in with Apple: the site also tells Apple to end its link (Apple's revoke). A
failed revoke is tried again, 8 tries over a little more than two days; it never holds up or undoes the delete.

### People on this site — `GET /people?search=&cursor=&limit=`

Only while the site's `members_see_each_other` switch is ON (OFF: **404**, as if there were no
list). Active members of this site only, sorted by name, `limit` 1–50 (20), `search` ≤ 64 chars on
name or @handle. Each item: `{id, handle, name, image_url, picture_asset_id, fields}`; `fields` are
the `public` and `members` profile fields — **never** a `staff` field. `next_cursor` (opaque) or
null; a bad cursor is 422 `INVALID_CURSOR`. One member's page: `GET /people/{id}`.
A member and someone they blocked, or who blocked them (community block), are left out of each
other's list, and `GET /people/{id}` answers the signed-in viewer 404 `PROFILE_NOT_FOUND` for that pair.
An item's `id` is what a chat message names in `mentions` (`community.md` § Replies, links, …):
mentions need this same switch ON.

### Another member's records — `GET /people/{id}/records?collection=&cursor=&limit=`

Their **published** records (never a draft or one waiting for review) in the collections the site
opened to members, newest first, `limit` 1–50 (20): `{items: [{id, collection, title, slug,
image_url, path, data, published_at}], next_cursor, collections}`. `data` holds only what the member
filled in; no owner id is ever in it. Members see them; a signed-out visitor only where the team made
the records section `public` (else `collections: []`, and naming one is 403 `MEMBERS_ONLY`). The
profile must be one the viewer may open: switch OFF, a closed membership or a block either way is 404
`PROFILE_NOT_FOUND`; a collection members do not add to is 404 `COLLECTION_NOT_FOUND`.

### A profile by @handle — `GET /people/by-handle/{handle}`

The same answer as `GET /people/{id}`; works **signed out** (public fields only) when the switch is
ON. Unknown handle, switch OFF, a closed membership, or a block either way between the signed-in
viewer and that member: 404 `PROFILE_NOT_FOUND`.

### My @handle — `PUT /profile/handle`

`{"handle": "ada_l"}` → `{"handle": "ada_l"}`; `{"handle": null}` clears it. Per site, stored
lower-case, 3–30 characters, a letter first, then letters, digits or `_` (a leading `@` is
dropped). 422 `INVALID_HANDLE` · 409 `HANDLE_RESERVED` (admin, support, staff, …) · 409
`HANDLE_TAKEN` · 429 `HANDLE_COOLDOWN` — one change (clearing included) per **14 days**; the first
handle is free. The member's own `GET /profile` carries `handle`.

### My picture — `PUT` / `DELETE /profile/picture`

`PUT` the image as the raw body (`Content-Type: image/…`) or as multipart field `file` →
`{"picture_asset_id": "…", "image_url": "https://media.cdn.spideriq.ai/members/…webp"}`.
JPEG, PNG, WebP or GIF (by content), at most **5 MB** and 40 megapixels: **413**
`PICTURE_TOO_LARGE` · **415** `NOT_A_PICTURE` · 503 `PICTURE_UNAVAILABLE`. It is turned upright,
cropped square, 512 px, re-encoded as WebP with **no EXIF** (no location, no camera). 10 uploads an
hour. `DELETE` → `{"removed": bool}`. A new picture replaces the old one (the old file is deleted).

- The picture is a **SpiderMedia asset** of the brand (tag `member-picture`, folder
  `members/<project_id>`, `metadata.member = {project_id, member_user_id, contact_id}`), so the brand
  sees it in its media library. If the brand deletes it there, the member simply has no picture.
- `image_url` is **public but unguessable**, not private: anyone holding the URL can load it. It is
  shown only where the viewer may already see that profile.
- Erasing the member (theirs or the brand's) deletes the picture; the CDN may serve it for up to
  **one hour** after, and a browser that already loaded it for up to **four hours**.

## Refusals

| Status · code | Means | Do |
|---|---|---|
| 403 `MEMBERS_SCOPE_REQUIRED` | the token lacks the scope named in the body | ask for the scope; stop |
| 403 `lens.ask_first` / `members.scope_required` (a members lens) | the person decides / the key lacks the scope | show the person / ask for the scope |
| 428 `CONFIRM_REQUIRED` | a destructive call with neither dry_run nor a token | preview first |
| 410 / 409 / 403 on confirm | token expired / already used or the row changed / another tenant's token | preview again |
| 400 on `status=banned` via the member PATCH | tokens ban through the ban route | use `members_ban` |
| 403 `FIELD_NOT_EDITABLE` (on profile set) | the field is `editable_by: member` | change the schema, or ask the member |
