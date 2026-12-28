# Build an online course — modules, lessons, quizzes, enrollments

> **REQUIRES — read before you plan.**
> **On MCP?** ✅ The 36 `course_*` tools are in `@spideriq/mcp` (kitchen sink) **ONLY** — not in the atomic `@spideriq/mcp-publish` slice. HTTP fallback: `/api/v1/dashboard/content/courses/*` with the Bearer PAT. CLI: `spideriq content courses …`.
> **Lessons are gated.** `/courses/{course}/{lesson}` opens only for a signed-in site member who is **enrolled** (see *Getting learners in*) and has the lesson **unlocked**; a preview lesson is open to anyone. Not enrolled → the course page. Locked → the outline and why. Paid checkout is not available yet. Two things are NOT behind the gate: a **public video** (any video not uploaded as a lesson video: anyone with its address can watch it) and quiz **questions** read by form id (answers never are). A **protected** lesson video is gated like the lesson. Say so if asked.
> **Content is live on PUBLISH** (~60s edge cache). A site needs ONE deploy after the renderer update before its `/courses` pages exist.

A course is the fifth content type next to pages, posts, docs and press. It is
built from four things, top to bottom:

| Thing | What it is |
|---|---|
| **Course** | Slug (`/courses/{slug}`), title, subtitle, description, cover, price (`free`, or `paid` with `price_amount` in MINOR units + `currency`), `unlock_mode` (`sequential` or `open` — only the default rule for NEW lessons), `video_done_percent` (default 75), SEO fields. Statuses: `draft` → `scheduled` → `published` → `archived`. |
| **Module** | A titled section of the course, in order. |
| **Lesson** | A titled step inside a module, in order. `kind=standard` has its own body (markdown is fine) + optional video (`video_asset_id`, see *Lesson video*); `kind=page` shows an existing page (needs `page_id`) with the quizzes under it — **attaching a page locks it**: its own address stops answering, and menus, sitemap, llms.txt, `.md` and funnel steps drop it, until no lesson uses it. `is_preview` marks a free sample. Its own unlock rule: `unlock_after`, `unlock_at`, `unlock_after_days`. **Lessons start as DRAFT — only PUBLISHED lessons appear in the public outline.** |
| **Quiz** | An existing **form** (a `kind=form` flow — build it with the form tools first) attached to a lesson, with a `pass_mark` (default 70) and `required_to_unlock`. Mark answers on the form's choice fields: `correct: ["b"]` and `points: 2` (`select`, `picture_choice`, `checkbox` with options). |
| **Enrollment** | A CRM person (contact) on a course: `active`, `completed` or `revoked`, with a percent complete. Every change is written on the person's CRM timeline. |
| **Learner emails** | Two per course, on by default: **welcome** (enrolled) and **next_lesson** (a lesson just opened). Each has `enabled`, `subject`, `body` (plain text). |

---

## Build a course end-to-end (MCP)

```
course_create            { title: "Intro to widgets", subtitle: "Ship your first widget", price_mode: "free" }
course_module_create     { course_id, title: "Basics" }
course_module_create     { course_id, title: "Going further" }
course_lesson_create     { course_id, module_id: <Basics>, title: "What is a widget", body: { markdown: "…" }, status: "published", is_preview: true, duration_seconds: 300 }
course_lesson_create     { course_id, module_id: <Basics>, title: "Your first widget", body: { markdown: "…" }, status: "published" }
course_lesson_create     { course_id, module_id: <Going further>, title: "Widgets at scale", status: "published" }
course_quiz_create       { course_id, lesson_id: <Your first widget>, form_flow_id: <a kind=form flow>, required_to_unlock: true }
course_publish           { course_id }   // 409 login_page_required → publish a page with the Log in block first
```

Then read it the way a visitor's site does: `GET /api/v1/content/courses/{slug}` (or
`?format=md`) returns the course with its **outline** — module titles, lesson titles, durations,
preview flags. It never returns a lesson body or video.

## Getting learners in

- **A signed-in member, free course** — the site's own page calls `POST /api/v1/content/members/courses/{slug}/enroll` with the member's session. POST only (a link never enrolls anyone); rate limited. 409 `course_is_paid` on a paid course, 403 when the membership is waiting for approval or belongs to another site, 403 `enrollment_revoked` when staff removed this learner. Enrolling never creates a member: the site's join policy decides who may sign up.
- **You, by email** — `course_enroll_by_email { course_id, email }`. A member of the site is enrolled now (`manual`); anyone else is enrolled AND invited by email (`invite`), and lessons open once they accept. Inviting needs the brand's Admin role (a workspace API key has it).
- **You, by CRM person** — `course_enrollment_grant` / `course_enrollment_revoke`. A removed learner cannot enroll themselves again; only staff (grant, or by email) let them back in. `block: true` also bans their login on this site (brand admins; a token gets a preview first, then `confirm_token`): signing up again does not bring access back. No login yet → 409 `no_login`, nothing changes. Undo with `members_unban`: it restores the login, NOT the course.
- **A funnel** — `course_funnel_create { course_id }`: Sales page → Welcome, as DRAFT pages that link to the course. Edit and publish them like any page. One per course; repeating the call returns the same one. Free courses only.

⚠️ **Paid checkout is not available yet.** You can set a price, and staff can still enroll people by hand, but nobody can pay online: no tool here charges money, and a paid course refuses free sign-up and a funnel.

```
course_emails_get  { course_id }
course_emails_set  { course_id, welcome: { subject: "Welcome to {{ course.title }}", body: "Hi {{ learner.first_name }},\nstart here: {{ course.first_lesson_url }}" } }
course_emails_set  { course_id, next_lesson: { enabled: false } }
```

**Design them with blocks instead:** `site-emails.md` (`site_email_*`). This is the older, plain-text way to the same two mails.

Sending one email's settings replaces that email's stored settings; the other is untouched. Placeholders: welcome `learner.first_name` `course.title` `course.url` `course.first_lesson_url` `course.lesson_count` · next_lesson `learner.first_name` `course.title` `course.url` `previous_lesson.title` `lesson.title` `lesson.url`; any other is a 422. Each is sent at most once (per learner, or per learner and lesson), after an invite is accepted.

## In chat: the course lenses

The same course as four lenses through the one lens door (`lenses.md`); a key needs `content:read`
to open and `content:write` to save. Each instance is one course (`instance` = the course id).

| Lens | Rows | What waits for the person |
|---|---|---|
| `course/outline` | `course`, `module/<id>`, `lesson/<slug>`, `quiz/<lesson slug>/<form id>` | a LIVE course or lesson leaving `published` (unpublish, schedule again, archive); archiving the course |
| `course/learners` | one per learner, key = email in lower case; opened a page at a time (`params: {status}`) | every change: enroll or invite (a new row `<email>`), remove (`status: revoked`), let back in (`status: active`) |
| `course/emails` | `welcome`, `next_lesson`: `enabled`, `subject`, `body` | switching a mail on, and any change to a mail that is on; a mail that is off saves at once |
| `course/reviews` | one per review, key = the reviewer's email in lower case; a page at a time (`params: {status}`) | every change: hide (`status: hidden`), show (`status: visible`) |

- Publishing is saved at once. The answer's `live_now` names the rows learners see now; `lens undo` puts the old values back at once.
- Names, never ids: a lesson's `video` is one of this workspace's ready videos, the course's `author` one of the site's authors, `topics` a list of its categories; the schema's `choices` list them for that course (a name two share ends in `~` and 6 letters of its id). `outcomes` is a list of up to 8 lines. `null` (or `[]`) takes it off. A video still being prepared is not offered.
- A new lesson (`lesson/<new-slug>` with `title` and `module`) lands as a draft. A lesson delete archives it; undo brings it back.
- A quiz row shows its questions, and its correct answers only to a `content:write` key (a `content:read` key gets `withheld`); change them in the form (`forms/form`).
- A review's stars and words are the learner's: `course/reviews` only hides or shows one.
- Progress is read-only. Rows of `course/learners` are never deleted, and remove-and-block stays `course_enrollment_revoke` with `block: true`.
- A save is not one transaction (`atomic: false`): if one row fails, the rows already written by that save are put back.

## Rules that bite

- **DELETE archives.** `course_archive` and `course_lesson_archive` take the thing off every public surface and keep every learner's history. A module can be deleted only when empty; a quiz only before anyone attempted it (409 otherwise).
- **Reorder sends the WHOLE list.** `course_module_reorder` / `course_lesson_reorder` take every id exactly once with its new position. A partial list is refused and nothing moves.
- **Granting is idempotent.** `course_enrollment_grant` twice keeps ONE enrollment; granting a revoked learner re-activates them. The contact must be a CRM person of this workspace.
- **`member_group` is written once** at create (default `course-<slug>`). Renaming the course never changes it.
- **Quizzes are scored on the server** from `correct` / `points` only; a learner sees their score, never the key. All of a question's points or none. A form with no key passes on a complete submission (0 of 0). Never score with form **logic rules**: they are sent to the browser, so they expose the answer.
- **The members wall** (`PUT /dashboard/members/wall {enabled}`, brand admin) switches the site's page gates. Lessons stay locked either way.
- **The five unlock rules**:
  1. A lesson opens when its **order** rule AND every **time** rule hold.
  2. Order (`unlock_after`): `none` = open at once · `previous_done` = after the previous lesson in course order is complete · `previous_quiz_passed` = after it is complete AND its required quizzes are passed (same as `previous_done` when it has none).
  3. Time: `unlock_at` = not before that moment · `unlock_after_days` = not before enrolment + N days (0-3650).
  4. A preview lesson is always open; the first lesson in course order passes the order rule.
  5. A lesson is **complete** on ANY of: Mark complete (only offered when it has no required quiz), the video reaching the course's `video_done_percent`, or every required quiz passed.
- **`unlock_mode` is only a default.** A new lesson gets `previous_done` (sequential) or `none` (open). Changing the mode later does not touch existing lessons — `course_apply_unlock` rewrites all of them in one call.
- **The video percent comes from the learner's browser**, so it is not proof for compliance training.
- **Lesson video** = `video_asset_id`, a SpiderMedia video (ids: `catalog_list_assets kind=video`). Uploaded as a lesson video → **protected**: only an enrolled, signed-in learner can play it, from the site's own address. Any other video is public; the save says "not locked". A video has a state: `processing` shows "This video is being prepared" (publishing answers a notice), `failed` shows "not available". Another workspace's id, an image or a `.mov` → 422. Deleting a video a lesson uses → 409 `ASSET_IN_USE` naming the lesson. `video_media_id` is for old lessons only; never send both.
- **Getting lesson videos in** — files on a person's computer: `spideriq content courses import <folder> --course <course_id>`, run where the files are. Subfolders become modules, files become DRAFT lessons with protected video, in file-name order (2 before 10, the number is dropped from the title). `--dry-run` prints the plan. If it stops, run it again: it sends only what is missing. mp4, webm or mov, 2 GB each. One file you hold yourself: `course_lesson_video_upload_request` → PUT the bytes to `upload_url` with exactly `upload_headers` → `course_lesson_video_upload_complete` → `video_asset_id`. Without the file you cannot do the PUT: ask the person to run the command.
- **Search and AI crawlers** see `/courses` and `/courses/{slug}` (sitemap, llms.txt, llms-full.txt) — never a lesson, and a page used as a lesson is left out of them too. `robots: "noindex,follow"` on a course keeps its page out as well.
- **`courses` is a reserved route base** — a custom collection cannot use it.
- **Paid courses** need `price_amount` (minor units: 4900 = 49.00) and `currency`. Paid checkout is not available yet; set the price now, sell later.

## CLI

```
spideriq content courses create --title "Intro to widgets" --free
spideriq content courses modules create <course_id> --title "Basics"
spideriq content courses lessons create <course_id> <module_id> --title "What is a widget" --markdown "…" --status published
spideriq content courses import ./my-videos --course <course_id> --dry-run
spideriq content courses quizzes create <course_id> <lesson_id> --form <flow_id> --required
spideriq content courses apply-unlock <course_id> --unlock-after previous_done --unlock-after-days 0
spideriq content courses publish <course_id>
spideriq content courses enrollments grant <course_id> <contact_id>
spideriq content courses enrollments add <course_id> <email>
spideriq content courses emails <course_id> [--data '{"welcome": {"enabled": false}}']
spideriq content courses funnel <course_id>
```

## Showing a course on the site

**Five parts for any page** (marketplace category `courses`; `marketplace_search` finds them). They show
published courses only, take the site's theme colours, and every word in them is a setting.

| Part | Shows | Choose the course |
|---|---|---|
| `sys-course-list` | published courses, newest first; block `layout`: `grid` (default) or `list` | `data_binding.limit` for how many |
| `sys-course-card` | one course with a link to its page | optional; without one, the newest |
| `sys-course-outline` | modules and lesson titles, length, free previews | **required** |
| `sys-course-enroll` | enroll in a FREE course; Start or Continue for a learner | **required** |
| `sys-my-courses` | the signed-in member's courses and progress | none: no binding |

```json
{ "type": "component", "component_slug": "sys-course-outline", "component_version": "1.0.0", "data": {},
  "data_binding": { "source_id": "courses", "filter": { "slug": "intro-to-widgets" } } }
```

- The course goes in `data_binding.filter.slug`, **never in `props`**. `layout` is a field of the block, next to `props`.
- `sys-course-enroll` and `sys-my-courses` need a published log-in page: a signed-out visitor is sent there and comes back.
- A course with a price shows no price and no enroll button: nobody can pay online yet.
- Lessons, their video and quizzes stay on the lesson page; no part carries them.
- Needs the site's renderer update (one deploy) and the parts live on the platform.

**Your own part:** the `courses` data source lists published courses for a `kind='dynamic'` component (fields:
`slug`, `title`, `subtitle`, `cover_image_url`, `cover_image_alt`, `price_mode`, `price_amount`,
`currency`, `published_at`, `lesson_count`, `duration_seconds`; filters `price_mode`, `slug`, and
`outline=true` with a `slug`, which adds `modules`: module and lesson titles, never lesson content).
