# Site emails: design the mails a website sends to its own people

> **REQUIRES — read before you plan.**
> **Token scopes:** `content:read` to look and preview, `content:write` to save, reset or send a test. Without it: **403 `CONTENT_SCOPE_REQUIRED`** naming the scope. Ask a brand admin; do not retry.
> **On MCP?** The 8 `site_email_*` tools are `@spideriq/mcp` (kitchen sink) **only**. **CLI:** `spideriq content emails …`. **HTTP:** `/api/v1/dashboard/content/emails…` with the Bearer PAT.
> **Live on save, no deploy.** The next mail that goes out uses what you saved. Try words with `site_email_preview` first: it saves and sends nothing.
> **No HTML, anywhere.** A mail is a list of blocks; we write the HTML, the dark version and the plain-text part.

One **design** is shared by all mails of the website (colours, font, logo size, footer, sender). Each
**mail** has a subject, a preview text and blocks. A mail nobody changed follows our default, and gets
our improvements by itself. This is not bulk mail: a mail goes out only when its event happens.

---

## Design a mail from nothing

```
1  site_email_list                                   which mails exist, and their `kind`
2  site_email_design_get                             the look; read `warnings`
3  site_email_design_update { accent, footer_text }  once per website, not per mail
4  site_email_get { kind }                           placeholders · required_blocks · block_types
5  site_email_preview { kind, subject, preview_text, blocks }   try it; read `text` and `warnings`
6  site_email_update  { kind, subject, preview_text, blocks }   save it: live now
7  site_email_test_send { kind }                     one "[Test]" mail to the workspace owner
```

```json
{ "kind": "course_welcome",
  "subject": "You're in: {{ course.title }}",
  "preview_text": "{{ course.lesson_count }} lessons. The first one is open.",
  "blocks": [
    {"type": "heading", "text": "You're in"},
    {"type": "text", "content": [
      {"text": "Hi {{ learner.first_name | there }},\n\nYou now have "},
      {"text": "full access", "bold": true},
      {"text": " to {{ course.title }}."}]},
    {"type": "lesson_card", "title": "Start here"},
    {"type": "button", "slot": "open_course", "label": "Start the first lesson"},
    {"type": "divider"},
    {"type": "sign_off", "text": "Maya, {{ site.name }}"}
  ] }
```

## The blocks

`block_types` in `site_email_get` is the list for that mail; these are the usual ones.

| Block | Fields |
|---|---|
| `heading` | `text` |
| `text` | `text`, or `content`: pieces of `{text, bold, italic, link}` |
| `button` | `label`, `link` |
| `image` | `src` (a picture in this website's Media library), `alt`, `link` (optional) |
| `divider` | none |
| `sign_off` | `text` |
| `lesson_card` and other cards | `title`; we fill in the rest |
| `code` | `slot`; only in a mail that carries a code |

## Rules that bite

- **`blocks` replaces the whole list.** Read the mail, change the list, send all of it.
- **Every slot in `required_blocks` must be there once.** A required button is `{type, slot, label}` with **no `link`**: we build the link (422 `link_is_ours`). Leaving the block out is 422 `required_block_missing`.
- **Only the names in `placeholders`.** Another name is 422 `unknown_placeholder`, with the line. `{{ name | fallback }}` sets what a reader without that value sees.
- **Links are `https://`, `mailto:` or one link placeholder.** Anything else is 422 `bad_link`.
- **A left-out field stays, `null` goes back to the default.** `site_email_reset` puts the whole mail back.
- **`course_id` = one course's own version.** Without it you change the mail of every course that has no version of its own.
- **`enabled: false`** stops a mail. Mails people need (`can_turn_off: false`, like a sign-in code) refuse it.
- **Members' sign-in mails** are the group "Sign-in and invites": `member_password_reset`, `member_sign_in_link`,
  `member_sign_in_code`, `member_added_new`, `member_added_existing`, `member_site_invite`, `member_team_invite`,
  `member_team_join`, `member_email_changed`, `member_email_confirm`. They go out in the website's name and design,
  never SpiderIQ's; none can be turned off. An invite's sign-in link must be `https://` on a verified domain of
  the site (422 otherwise).
- **A test goes to the workspace owner; you cannot name an address.** 20 an hour. 409 `no_test_recipient`: ask a person to send it from Users › Emails.
- **`reply_to` needs a person.** We mail a confirm link to the new address and keep the old one until it is opened. Ask before you set it.
- **Fix the preview's `warnings`** before you say it is done: low contrast, an SVG logo (Gmail and Outlook show none), no postal address in the footer.
- `course_emails_set` and the `course/emails` lens are the plain-text way to the same two course mails: new words sent there replace the blocks. Use the tools on this page.

## CLI

```
spideriq content emails list
spideriq content emails get course_welcome
spideriq content emails preview course_welcome --file mail.json --html preview.html
spideriq content emails set course_welcome --file mail.json [--course <course_id>] [--on | --off]
spideriq content emails test course_welcome
spideriq content emails reset course_welcome [--course <course_id>]
spideriq content emails design [--file design.json]
```

A person does the same under **Content Studio › Users › Emails**, and finds earlier versions there in History.
