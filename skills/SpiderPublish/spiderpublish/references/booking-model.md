# reference/booking-model

> **REQUIRES — read before you plan.**
> **Package:** reference only — the data model behind forms / booking / funnels.
> **The callable surface:** `forms-booking.md` (forms + booking) and `funnels.md` (the Flow graph). **This skill can drive all of them over HTTP**; on MCP they are `@spideriq/mcp` (kitchen sink) only.
> **Canonical URL for every `kind`:** `/f/<flow_id>`. Never compose `/book/<id>` by hand — that mistake put 8 broken iframes into production (the W13 incident).
> **Not sure which universe you are in?** SKILL.md → *Step 0*.


The `booking_flows` data model — `kind` discriminator, `flow` JSONB shape, the booking engine, the `kind='form'` vs `kind='booking'` URL collision, and the W13 incident that codified Rule 62. Cited by every `booking/` recipe.

## TL;DR

- **One table, four discriminators.** `booking_flows.kind ∈ { 'form' | 'booking' | 'funnel' | 'commerce' }`. `funnel` is alpha (Funnels P2/P3); `commerce` is reserved (future).
- **Same URL surface for all kinds.** `https://<tenant>/f/<flow_id>` regardless of kind. Legacy `/book/<id>` 301-redirects for `kind='booking'` only and silent-fails for `kind='form'` (the W13 incident root cause).
- **The booking engine serves `kind='booking'`.** SpiderPublish computes the free times itself, per website, from its opening hours, services, tables and lanes, and takes a real booking. **Cal.com is optional and not needed.** Publish with `flow_id` alone; leave `title`, `length_minutes` and `team_id` out of both `form_publish` and `booking_flow_publish`. Never pass a made-up `team_id` such as 0.
- **No opening hours = no free times.** Set them first, per website (below).
- **Visual-check assertion:** `dom.shadow_hosts.includes("spideriq-form")`. NEVER `body_text_preview` (cross-origin iframe = opaque to parent DOM). Rule 62.

## The `booking_flows` row

One row per form / booking / funnel / commerce flow. Key columns:

| Column | Type | Notes |
|---|---|---|
| `flow_id` | UUID | Canonical handle. Use this in every URL + tool call. |
| `kind` | text | `'form' | 'booking' | 'funnel' | 'commerce'`. Discriminator — every tool must branch on it. |
| `name` | text | Display name. Shown on the dashboard list + as `<title>` on `/f/<id>` chrome (when settings.SEO defaults apply). |
| `business_id` | UUID | FK → `businesses`. For `kind='form'`, the backend resolves a per-tenant sentinel business — pass nothing. For `kind='booking'`, the website's own business (`POST /booking/setup` makes it). |
| `status` | text | `'draft' | 'active' | 'paused' | 'archived'`. `/f/<id>` 404s unless status is `'active'`: `form_publish` / `booking_flow_publish` set it, and unpublishing (`form_unpublish`, or `POST /flows/{flow_id}/unpublish` for a booking flow) makes it `'paused'`. `booking_flow_update` cannot change it. |
| `flow` | JSONB | The flow document — see "Flow JSONB shape" below. |
| `schema` | JSONB | Reserved for per-flow schema overrides (rarely used). |
| `schema_version` | text | Currently `'1.0.0'` for everything. Reserved for forward-compat. |
| `version` | int | Incremented on every publish. |
| `published_at` | timestamptz | Last publish time. |
| `is_locked`, `locked_by_actor_id`, `locked_at`, `locked_reason` | various | P4 page-lock pattern extended to forms — see `form_lock` / `form_unlock`. |
| `template_id` | UUID | When the form was cloned from a `booking_templates_global` row. Optional. |

## Flow JSONB shape (the `flow` column)

```json
{
  "kind": "form",
  "flow": [
    {
      "type": "FormStep",
      "id": "step_1",
      "fields": [
        { "id": "name",  "type": "text",  "label": "Your name",  "required": true },
        { "id": "email", "type": "email", "label": "Work email", "required": true }
      ]
    }
  ],
  "logic": [],
  "variables": {},
  "hidden_fields": [],
  "welcome_screens": [],
  "thankyou_screens": [],
  "theme": { "preset": "card-light", "tokens": { "--primary": "#ec4899" } }
}
```

| Key | Shape | Notes |
|---|---|---|
| `kind` | `'form'` etc. | Mirrors the column. Validated for consistency. |
| `flow[]` | Array of `{type, id, fields/...}` step objects | `FormStep` for forms; `BookingStep` / `SelectStep` / `PageStep` for booking + funnel. |
| `logic[]` | Array of `{id, when, op, then}` rules | Conditional routing — see `form_add_logic_rule`. |
| `variables{}` | `{ <name>: {type, default} }` | Declared variables for arithmetic / branching. |
| `hidden_fields[]` | Array of `{key, label, default_value?}` | URL-query-string capture (`?utm_source=twitter` → only declared keys are sourced; everything else is stripped). |
| `welcome_screens[]` | 4-key max: `title, description?, button_text, attachment?` | Pre-form intro. |
| `thankyou_screens[]` | 7-key strict (`extra=forbid` post-PR-#841): `id, title, description?, attachment?, button_mode, redirect_url?, is_default` | Post-submit screen. Exactly one MUST have `is_default=true` when the list is non-empty. **No `button_text` on ThankyouScreen** — CTA label is derived from `button_mode`. |
| `theme` | `{preset?, tokens?}` | Visual identity — see [`forms-booking.md#build-form`](forms-booking.md#build-form) for the 6 presets + token catalog. |

## URL surface — the most-important table in this doc

| URL | Status | What it does |
|---|---|---|
| `https://<tenant>/f/<flow_id>` | ✅ Canonical | Renders both `kind='form'` AND `kind='booking'`. The Liquid renderer picks `templates/forms-standalone.liquid` (form) or `templates/booking-standalone.liquid` (booking) server-side based on `kind`. |
| `https://spideriq.ai/f/<flow_id>` | ✅ Also canonical | If the tenant hasn't deployed a custom domain (no `domain_list` entry), the form serves from `spideriq.ai/f/<id>` with minimal chrome. This is what `form_preview_url` returns by default. |
| `https://<tenant>/book/<flow_id>` | 🔁 301 → `/f/<id>` for `kind='booking'` only | Legacy URL kept for back-compat. **Silent-fails for `kind='form'`** — that's the W13 incident. |
| `https://forms.spideriq.ai/render/<flow_id>?embed=inline` | Internal cross-site iframe shell | What `embed.spideriq.ai/v1/loader.js` mounts inside the host page. Don't link to it directly. |

### Why the same URL serves both kinds

Forms and bookings share infrastructure (auth, sessions, submission persistence, embed loader). Splitting URL space `/f/` vs `/b/` would have meant two renderer templates, two CF Worker routes, two cache layers, two SEO surfaces — none of which add user value. The `kind` discriminator on the DB row is enough; the renderer reads it and picks the right Liquid template.

### Why `form_preview_url` returns a `spideriq.ai/f/<id>` URL, not the tenant's custom domain

`form_preview_url` is pure string composition — it doesn't call `domain_list` to find your tenant's verified domain. It returns `${apiUrl}/f/<flow_id>` where `apiUrl` is the workspace's configured `api_url` (default `https://spideriq.ai`). For a shareable URL on the tenant's verified domain (e.g. `demo.spideriq.ai/f/<id>`), call `content_list_domains`, pick the primary, and compose the URL yourself — OR deploy the tenant's site so the `spideriq.ai/f/<id>` URL is the canonical one. (S4-B5 fix 2026-05-20.)

## The booking engine — `kind='booking'`

### What a website needs before anyone can book

Everything is per **website (project)**: services, tables and lanes, hours, bookings. One website never sees another's. Name the website with `X-Project-Id` (CLI/MCP: the bound project); without it the workspace's default project is used.

**The quick way: start from the kind of business.** `GET /api/v1/dashboard/booking/setup` lists the kinds (`solo` · `sales_team` · `restaurant` · `groomer` · `range_trainer`) and what each makes. `POST /api/v1/dashboard/booking/setup` `{kind, currency?, timezone?, business_name?, party_min?, party_max?}` makes, in one go, the website's **own** business (from Settings › Account; `business_name` only when the website has no name), the kind's starter services (no price until you set one) and tables or lanes, opening hours when the website has none, and a **draft** flow. One setup per website: a second answers 409 `booking_exists` with its `flow_id`. A booking never takes a business row from lead data. Rename that business with `PATCH /api/v1/dashboard/booking/setup/business` `{name}`. The dashboard does the same at Booking › Set up booking. Then set prices and publish (step 5). By hand, the steps are:

1. **Opening hours and timezone**: `PATCH /api/v1/dashboard/booking/settings`. Without hours nothing can be booked (`reason: no_business_hours`).

```json
{
  "general": { "timezone": "Europe/Berlin" },
  "availability": {
    "business_hours": { "mon": [["09:00", "12:00"], ["13:00", "17:00"]], "sat": [["18:00", "02:00"]] },
    "holidays": [ { "date": "2026-12-25", "name": "Christmas" }, { "date": "2026-12-31", "hours": [["09:00", "12:00"]] } ],
    "slot_step_minutes": 30,
    "default_buffer_minutes": 0,
    "default_lead_time_minutes": 60,
    "default_max_advance_days": 60
  }
}
```

A missing weekday is closed. A window that closes at or before it opens runs into the next day. A holiday without `hours` is closed all day.

2. **Services**: `service_create` (`duration_minutes`, optional `buffer_before_minutes` / `buffer_after_minutes`). With `needs_resource_kind` (`table` · `lane` · `room` · `equipment`) each booking takes that resource; without it the business takes one booking of that service at a time. A website with one active service never asks; with several the visitor (or your call) must name one.
3. **Tables, lanes, rooms** (only when a service needs them): `POST /api/v1/dashboard/booking/resources` `{kind, name, quantity, capacity}`. A table is picked by party size (`capacity` ≥ party); `quantity: 3` is three of them.
4. **Staff** (only when customers book a person, below).
5. **Publish**: `booking_flow_publish({flow_id})` → `confirm_token` → call again with it.

**Each service has its own page** at `/services/<slug>` on the website (`slug` is made from the name; set it on `service_create`/`PATCH /booking/services/{id}`). It shows the picture, length, price, description and who does it, and a Book link that opens the booking with that service chosen. The data is public: `GET /api/v1/content/booking/services[/{slug}]` (the website from the domain). A switched-off or deleted service answers 404, and the path then serves the CMS page of the same address if there is one.

**A booking by hand** (a phone booking): `POST /api/v1/dashboard/booking/bookings` `{flow_id, service_id?, staff_id?, party_size?, slot_start, customer: {name, email?, phone?}, note?, notify}` on a **published** flow. It takes the same free times a visitor sees (`409 slot_taken` when one was just taken) and is confirmed at once, even with a person who asks first. With `notify` and an email, the customer gets the confirmation and the change-my-booking link; they are not made a member.

### The visitor's path (all public, no token)

```
GET  /api/v1/booking/{flow_id}/availability/days?month=2026-12[&service_id=][&party_size=]   → which days have a free time
GET  /api/v1/booking/{flow_id}/availability/times?date=2026-12-02[&…]                          → that day's times (morning / afternoon / evening)
POST /api/v1/booking/{flow_id}/hold-slot   {slot_start, slot_end, service_id?, party_size?, release_hold_id?}   → 10 minutes
POST /api/v1/booking/{flow_id}/submit      {hold_id, slot_start, slot_end, contact, consent, extra}             → the booking + manage_url
```

`booking_availability_days` / `booking_availability_times` (MCP) and `spideriq booking availability days|times` (CLI) read the first two. Dates are the website's calendar; labels are written in the visitor's timezone (`X-Customer-Timezone`). An empty list is a full or closed day; `reason` says when nothing can EVER be free (`no_business_hours` · `nothing_to_book` · `party_too_large`).

`submit` needs two headers: `X-Customer-Timezone` and `Idempotency-Key`. **The key must be a fresh random UUID per booking** (`crypto.randomUUID()`), reused only to retry that same submit; never an email, a counter or a date, because a key someone can guess replays your answer to them. A retry with the same key, hold and email returns the same booking and its `manage_url`; with the key alone it has no link.

The database refuses two bookings (or holds) of the same thing at overlapping times, so a lost race answers 409 `SLOT_TAKEN`: pick another time. One hold is one booking; a retried submit returns the same one, also when both arrive at the same moment. 409 `SLOT_EXPIRED` means the hold ran out.

On a tenant site the widget calls `/api/v1/booking/*` on the site's own host (the renderer relays it). `GET …/slots` still answers for old pages; do not build on it.

### Confirming the visitor's email (the email code)

A flow with the email code on refuses a `submit` that does not carry `email_confirmation`: 403 `email_not_confirmed`. It is on for every flow made from now on and off for the flows that existed before it shipped, so their pages keep booking as they did. `GET …/render` says which (`email_code: true|false`).

```
POST /api/v1/booking/{flow_id}/email-code          {email, hold_id}   → 202 {sent, expires_in, resend_after, hold_expires_at}
POST /api/v1/booking/{flow_id}/email-code/verify   {email, code}      → {confirmed, email_confirmation, expires_at}
POST /api/v1/booking/{flow_id}/submit              {…, email_confirmation}
```

- The code is 6 digits and lasts 5 minutes. It is sent again only once the last one ran out. Every email gets the same answer, booked before or not.
- A send needs a live hold and extends it to 10 minutes, never past 30 minutes from when the hold was made.
- `email_confirmation` lasts 30 minutes and is good only for that email and that flow.
- A refusal names itself twice: `error.error_code` (`code_wrong`) and `error.code` (`CODE_WRONG`).

| Answer | Means |
|---|---|
| 429 `code_still_valid` | the last code still runs; `Retry-After` says how long |
| 429 `too_many_codes` | 5 sends an hour for one email, 20 for one address |
| 400 `code_wrong` | wrong code; `tries_left` says how many (5 in all) |
| 400 `code_expired` | no code, it ran out, or the tries are used: send a new one |
| 409 `hold_too_old` | the hold is near its 30-minute cap: pick the time again |
| 409 `slot_expired` | the hold is gone |
| 503 `email_code_unavailable` | the code cannot be checked right now; nothing is booked |

**Switch it** per flow: `booking_flow_email_code({flow_id, on})` (MCP), `spideriq booking flows email-code <flow_id> on|off` (CLI), `GET|PATCH /api/v1/dashboard/booking/flows/{flow_id}/options`.

**The widget** (`<spideriq-booking>` v0.5.0 and later) asks for the code by itself: the visitor fills every field on one page, gets the code, then confirms. A `submit` answer carries `can_sign_in: true` when that booker can now sign in to the website (code-confirmed, the website takes members); the done screen then says so. Pages pinned to an older bundle keep booking only on flows with the code off.

**Events for the page around it** (v0.5.0): `spiderflow:step` `{flowId, index, total, fieldId}`, `spiderflow:complete` `{flowId, responseId}` (the booking id) and `spiderflow:error` `{flowId, message}`, as CustomEvents on `document`, the same as forms. On `/f/<id>` in a frame, the page's bridge posts `complete` and `error` to the parent (`apps/embed-loader/README.md` § postMessage protocol). No email, code or answer is ever in them.

**Signed-in members** skip the code: on the website's own host, `GET /api/v1/content/members/booking-pass?flow_id=` returns their email and an `email_confirmation` for it.

**Becoming a member.** On a website with member sign-in, a new booker who confirmed the code becomes a member: no password (they sign in later with an emailed code), no member group. Someone already on the member list, a banned one included, is left as they are. Off per website: `booking_site_customers({become_members: false})`, `spideriq booking customers-become-members off`, or `PATCH …/booking/settings {"customers": {"become_members": false}}`.

### Changing a booking

- **Visitor**: the confirmation email and the success screen carry `/book/manage/<token>`: move it to a free time, or cancel. A link dies 24 h after the booking's start; `POST /manage/{token}/reschedule` answers with the `manage_url` of the new time, so switch to it.
- **Member**: on a website with member sign-in, `GET /api/v1/content/members/my-bookings?scope=upcoming|past` lists the signed-in member's own bookings on that website; `POST …/my-bookings/{id}/reschedule` `{new_slot_start}` and `…/cancel` follow the manage link's rules (a request still waiting can only be cancelled). Another person's booking is a 404. On the website itself this is the page `/members/bookings` for a member who is not staff (coming bookings with Change time and Cancel, then past ones), and `/members/booked-by-me` for staff; the browser calls `{site}/api/members/my-bookings*` and `{site}/api/members/booking-pass` on the website's own host.
- **Emails**: the confirmation, move and cancel emails carry the booking code (`BK-` + 8 letters of the booking id) and a calendar invite (`invite.ics`): one event per booking, updated on a move, cancelled on a cancel. Their Change time and Cancel buttons open the manage page; opening it changes nothing.
- **Business**: `booking_reschedule` / `booking_cancel` with `booking_id` (any free time, inside the hours or not), `booking_complete`, `booking_no_show`. CLI `spideriq booking bookings reschedule|cancel|complete|no-show`. A move or cancel emails the visitor unless `notify: false`.

### Test bookings

A flow published by the site builder and not linked to a calendar is in test mode: the same path, marked `test: true`, no email, no contact. While the website has no hours, a test flow is open 09:00 to 17:00 every day **in the website's timezone, UTC when it has none** (the old test grid was in the visitor's): a visitor in California then sees 01:00 to 09:00. Set the website's timezone.

### Staff — booking a person

A staff member is a **site member**, of a member type with `is_staff` on, whom the business added. Nobody is invited to staff, a member cannot add themselves, and there is no separate staff login.

1. **A type that serves customers**: a member type (group) with `is_staff: true`, and the member active in it (`members` surface).
2. **Add the person**: `booking_staff_list({candidates: true})` → `booking_staff_add({member_link_id, service_ids})`. Without `service_ids` nobody can book them: `not_bookable` says why (`no_services` · `inactive` · `membership_closed`).
3. **A step that asks**: the flow's select step with `idap_source: "idap://staff"`. It lists the people who do the chosen service, with "Anyone available" first; with no staff the step is left out.

| Field | Meaning |
|---|---|
| `working_hours` | `{"mon": [["09:00","17:00"]]}` in the website's timezone, inside its opening hours. A missing day = not working. `null` = the opening hours. |
| `time_off` | `[{start, end, reason?}]`, ISO 8601 with an offset. |
| `accepts_requests` | Off (default): a booking is confirmed at once. On: it is a **request** (next heading). |
| `active` | Off: nobody can book them for now. Bookings stay. |

`booking_staff_update` changes only what is sent; a list replaces the old one. `booking_staff_remove` previews first (`confirm_token`), keeps the membership and the bookings, and adding the person again brings their hours back. CLI: `spideriq booking staff list|get|add|update|remove`. One person who works for several websites of the same workspace has one day: a booking on one closes that time on the others.

On the website the person has `/members/bookings` (answer requests, see what is coming), `/members/booked-by-me` (their own bookings as a customer), `/members/hours` and `/members/services`. Staff pick their own services, and turn their own "Ask me first" (`accepts_requests`) on or off, only when `staff.choose_own_services` is on in the booking settings (off by default; the dashboard switch reads "Staff pick their own services and their own 'Ask me first'"). The business can set both either way.

**Public page.** `{site}/members/<member_link_id>` shows a staff member, with their services, to anyone only when BOTH are on: the business's **Public page** switch on their member type (`public_profile`, off by default) and the person's own **Show my public page** (`show_public_page`, on by default, on `/members/hours`). Only the person changes theirs; the business cannot. Either off = 404. `booking_staff_get` returns both (`public_pages_on`, `show_public_page`). A link that books someone: `/f/<flow_id>?service=<service_id>&staff=<staff_id>`.

### Requests — a person who approves

With `accepts_requests` on, `submit` answers `status: "requested"` and keeps the time. The visitor is told it is a request, not a booking; the person is emailed. Exactly one of these ends it:

| Answer | Tool · CLI | What happens |
|---|---|---|
| Yes | `booking_approve` · `bookings approve` | `confirmed`, at the time asked for. |
| No | `booking_decline` · `bookings decline` | `declined`, the time is free at once. Cannot be undone. |
| Another time | `booking_suggest` (1 to 3 `starts`) · `bookings suggest --at …` | The time asked for is given up, each suggested time is held, and the visitor picks one on their manage link. |
| None by `answer_by` | — | `declined` by itself. |

`booking_list({view: "requests"})` is what waits, oldest deadline first; `answer_by` is the deadline. `view: "upcoming"` and `"past"` are the inbox's other tabs.

The business and the person are emailed each request with **Confirm · Decline · Suggest another time**. Each opens a page on spideriq.ai with one button; nothing happens until it is pressed. The link stops working once anyone answers (there, in the dashboard, or on `/members/bookings`), when the request expires, or for a person no longer staff. Agents answer with the tools above, never these links. 409 `REQUEST_EXPIRED` = too late. A visitor who moves a booking with such a person makes a **new request and gives up the old time at once**: read `status` in the answer. A visitor can cancel a request.

### A member's own calendar

A person connects their **own** calendar, signed in in their own browser: the business never types it in. The business (or an agent) **invites** a site member by email; the mail comes from the website's own name and opens a page on the website's own domain where the person connects **Google**, **Microsoft 365 / Outlook**, **Apple / iCloud**, any **CalDAV** server, **Exchange**, or a **calendar link** (ICS, read only), and ticks which calendars count. A signed-in member can also open the same page from their own "Connect a calendar" button.

- **Inviting.** `booking_calendar_invite` (CLI `spideriq booking calendars invite <member_link_id>`): one active member who has signed in to the website, by `member_link_id` from `booking_calendar_list` or `booking_staff_list`. The link works **once, for 3 days**; `booking_calendar_invite_resend` gives a **new** link and the old one stops; `booking_calendar_invite_cancel` stops it. `send_email: false` only makes the link (hand it over yourself); a mail that cannot go still returns the link with `email_error`. At most 50 invites an hour per website and 10 calendars per person.
- **No own domain, no invite.** A website on its free `*.sites.spideriq.ai` address cannot invite: 409 `no_domain`, "This site has no verified domain yet, so the invite link has nowhere to go. Connect its own domain first." Connect the website's own domain first.
- **Google and Microsoft** sign in with the **website's own app**, set up once in the dashboard (Booking → Settings → Calendar), so the sign-in screen shows the website's name. Until it is set up those two say "coming" on the page; the other four work at once. No tool takes an app secret or a password: the person types theirs on the page.
- **Busy times.** A staff member's connected calendars are busy in the free times. When a calendar cannot be read, that person has **no free times** until it can (never a time that may clash).
- **A sign-in that stops.** A Google / Microsoft sign-in whose renewal fails three times (or is withdrawn) shows `status: "needs_reconnect"`; the person gets at most 3 reconnect mails, 48 hours apart. `booking_calendar_reconnect_link` makes one (5 days, that calendar only, the same account).
- **Writing.** Each booking, move and cancel is written into the member's chosen calendar (the first writable one, changeable on the page). A booking whose calendar write failed still stands; the business list shows `calendar: "not_updated"` on it (`"updated"` when it went in, `null` when nobody connected a calendar).
- **A moved booking that becomes a request.** When the customer moves a confirmed booking with someone who approves requests, and the request is then declined or runs out, the customer's email carries a calendar CANCEL for the old event and the provider calendar drops it too.
- Agents never connect a calendar themselves: only the person can.
### Several businesses on one website — business owners

A website (a pet app) can list several businesses (a groomer, a vet), each with its own booking flow. Once two or more businesses have a live flow, **each flow books only its own business**: its services (`business_id`), its people and its tables. A person or table with no business belongs to the website's own business (the one `booking_setup_start` made). A website with one business works as before.

- **Start booking for one business**: `booking_setup_start({kind, business_id})` (CLI `spideriq booking setup groomer --business <id>`) makes its starter services and tables and a DRAFT flow; its hours are its own. 409 `booking_exists` when that business already takes bookings.
- **One business's bookings**: `booking_list({business_id})`; the dashboard counts take it too.
- **Add a booking by hand** (a phone call, a walk-in): `booking_add({flow_id, slot_start, customer_name, customer_phone|customer_email})`; confirmed at once.
- **The business owner** runs it from the startup's own app, never from SpiderIQ: a site member tied to the business as its owner (a claim of its directory listing, or the team's owner add). The app calls `/content/members/business[/{business_id}/…]` with the member's session: every booking of the business (`?view=requests|upcoming|past|day&date=`), answer, move, cancel, complete, add by hand (a time outside the hours only after the owner says yes, never over a booking), hours, services, people, tables. Anyone else is 403 `not_business_owner`; another business's booking is 404. The member joins the website's `business_owner` group with their first owner tie and leaves it with their last; the group shows the "My business" tab, it never grants access. An owner adds as their people only members who took their invite (or their own removed people); anyone else is 404 `member_not_found`. Turn off owners adding their own people with `staff.owners_add_staff: false` in the booking settings.

### Not there yet

Charging at booking. Do not promise it, and do not send visitors to Cal.com.

## Visual-check — the Rule 62 assertion

When you `content_visual_check({ page_url: "https://<tenant>/f/<flow_id>", viewport: "desktop" })` on a form-rendering URL, the sidecar Playwright instance loads the page and returns:

```json
{
  "success": true,
  "screenshot_url": "https://media.spideriq.ai/visual-check/...",
  "dom": {
    "shadow_hosts": [ "spideriq-form" ],
    "elements_seen": 142
  },
  "body_text_preview": "<!doctype html>... [host page chrome, NOT iframe contents] ...",
  "console_errors": []
}
```

**To assert the form mounted correctly, check `dom.shadow_hosts.includes("spideriq-form")`. NEVER `body_text_preview`.**

### Why

The form renders inside a cross-origin iframe served by `forms.spideriq.ai/render/<id>?embed=inline`. The iframe's body is **opaque** to the parent page's DOM — Playwright sees the host page's HTML, not the iframe's contents. Asserting `expected_text: ["First name"]` against a working form returns `expected_text_missing: ["First name"]` and incorrectly reports FAIL. The correct signal is the presence of the `<spideriq-form>` custom element in `dom.shadow_hosts` — that proves the loader mounted the host element, which only happens after the loader's preflight succeeds.

This rule is codified in:
- The `content_visual_check` MCP tool description (`packages/mcp-tools/src/publish/content.ts:1805`)
- VSCode extension v0.4.0 visualCheckPanel's "Add assertion" affordance
- `?format=llm` `guidance.warn` on `GET /forms/<id>`
- catalog/LEARNINGS.md Rule 62

If you remove the rule, the cycle is: visual-check FAILs → agent assumes the form is broken → agent re-deploys / patches a non-existent bug → cycle repeats. Empirically caught by Antigravity Verifier B 2026-05-20.

## The W13 incident (why honest URL composition matters)

2026-05-18: Antigravity (a paying IDE-agent client) called `form_preview_url` on a `kind='form'` flow and received `https://<tenant>/book/<flow_id>` — because the tool's `description` had been written when only `kind='booking'` existed and was never updated for forms. The agent confidently built 8 iframes around `/book/<id>` URLs and shipped 8 "We couldn't load this booking" cards to production. ~24h triage cycle; client trust damaged.

What `form_preview_url` returns now (post-S4-B5):

```
{ "public_url": "https://spideriq.ai/f/<flow_id>", ... }
```

Notice it returns `/f/<id>`, not `/book/<id>`, regardless of `kind`. Same for `form_get_embed_snippet`. **Never compose form URLs by hand.** The W13-class incident class is structurally closed by the tools themselves; recipes must reinforce by always calling the tool, never string-templating.

Codified in:
- LEARNINGS.md Rule 62 (visual-check assertion)
- LEARNINGS.md Rule 65 (template-honesty about server-side picker variants)
- LEARNINGS.md Rule 67 (probe deploy path before naming a URL in a worktree)
- catalog/CLAUDE.md "Agent honesty contract"

## Field types (25, verbatim from `app/schemas/booking.py FieldType`)

When authoring fields via `form_create` / `form_add_field`, only these `type` values are accepted. The validator 422s on anything else.

```
Basics:        text · email · phone · tel · textarea · select · checkbox · consent ·
               number · date · time
Specialty:     rating · nps · opinion_scale · picture_choice · file_upload · statement
IDAP-anchored: url · country · region · postal_code · address · datetime · currency · place
```

**Anti-hallucinations the API 422s on:**

| ❌ Don't | ✅ Do |
|---|---|
| `short_text` | `text` |
| `long_text` | `textarea` |
| `yes_no` / `boolean` / `radio` | `select` with two `options`, OR `checkbox` for single toggle |
| `file` | `file_upload` (with required `accept` array) |

**Per-field-type conditional requirements** (422 with structured envelope post-PR-#841):

| Field type | Required | Forbidden |
|---|---|---|
| `rating` | `shape ∈ {star, heart, thumb, thunderbolt}` | — |
| `opinion_scale` | `steps` (integer, 5..11) | — |
| `nps` | — | `steps` (fixed 0..10) |
| `picture_choice` | `options[]` (≥2, each with `image_url`) | — |
| `file_upload` | `accept[]` (MIME types) | — |
| `statement` | `body` | `required: true`, `crm_target`, `media` |

`crm_target` is NOT accepted on `form_create`; set per-field after with `form_update_field` (F-9).

## Anti-patterns

1. **Composing `/book/<id>` for a `kind='form'`.** Use `form_preview_url` / `form_get_embed_snippet`. The W13 root cause.
2. **Asserting on `body_text_preview` after `content_visual_check` for a form.** Use `dom.shadow_hosts.includes("spideriq-form")`. Rule 62.
3. **Passing `business_id` on `form_create` for `kind='form'`.** 422. The backend resolves the per-tenant sentinel business — pass nothing.
4. **Passing `crm_target` on `form_create` field shapes.** Use `form_update_field` after create — F-9 caveat.
5. **Adding a `button_text` to a `ThankyouScreen`.** 422 post-PR-#841 — the CTA label is derived from `button_mode`. To customize, set `button_mode: "redirect"` + `redirect_url`. `WelcomeScreen` DOES accept `button_text` (different shape).
6. **Forgetting to publish.** `/f/<flow_id>` returns 404 until `status='active'`. `form_validate` runs locally; `form_publish` flips the status.
7. **Skipping `form_validate` after a long edit session.** 14 rule classes for free — catches "added a `picture_choice` field without `image_url` on its options."

## See also

- [`forms-booking.md#build-form`](forms-booking.md#build-form) — gold-standard form-design recipe (theme presets, tokens, per-question media)
- [`forms-booking.md#build-lead-gen-form`](forms-booking.md#build-lead-gen-form) — end-to-end 6-call lead-gen pipeline
- [`forms-booking.md#clone-form-template`](forms-booking.md#clone-form-template) — one-shot template clone
- [`forms-booking.md#clone-booking-template`](forms-booking.md#clone-booking-template) — booking equivalent
- [`forms-booking.md#embed-form`](forms-booking.md#embed-form) — inline / popup / standalone embed
- [`deploy-protocol.md`](deploy-protocol.md) — `form_publish` and `form_delete` gate flavour
- [`tool-surface.md`](tool-surface.md) — `form_*` tool family map
- catalog/LEARNINGS.md Rules 62 / 65 / 67 — source incidents
