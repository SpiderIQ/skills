# Top-10 lists in a directory — the recipe

A **list** answers one real question with ten places from the site's own directory, for example "The best
breakfast in Chicago" or "Brooklyn groomers open on Sunday". It has a title, a "Last updated" date, an
intro, a "how we ranked" line and a reason per place. Every place shows a score that is **computed from
Google data**. The page is ready for search engines: an `ItemList` plus a `Restaurant`/`LocalBusiness` per
place, a sitemap entry, and links from each listing's page ("In these lists").

**You draft. A person (or the site's agent, when the owner said so) publishes.** A list is a draft until
`directory_list_publish`. Content is live on publish: no deploy.

```
 rule ──► the server picks the places ──► you write: intro · method · a reason per place
 (category, place,     (one per brand, no chain,       (each sentence cites a FACT of the listing)
  filters, order)       score = popularity·quality·fit)        │
                                                               ▼
                         a person reads it ──► directory_list_publish ──► /lists/<slug> is live
                                                   (refused while thin, a reason or the method is missing)
```

## Doors

| What | MCP (kitchen sink `@spideriq/mcp`) | CLI | HTTP |
|---|---|---|---|
| List the lists (drafts too) | `directory_lists_list` | `spideriq directory lists list` | `GET /dashboard/content/directory/lists` |
| One list + each place's facts | `directory_list_get` | `… lists get <slug>` | `GET …/directory/lists/{slug}` |
| Draft | `directory_list_create` | `… lists create --file list.json` | `POST …/directory/lists` |
| Change texts, rule, reasons, order | `directory_list_update` | `… lists update <slug> --file patch.json` | `PATCH …/directory/lists/{slug}` |
| Pick again from today's listings | `directory_list_rebuild` | `… lists rebuild <slug>` | `POST …/lists/{slug}/rebuild` |
| Publish / back to draft | `directory_list_publish` (`status`) | `… lists publish|unpublish <slug>` | `POST …/lists/{slug}/publish`, `/unpublish` |
| Delete (preview first) | `directory_list_delete` | `… lists delete <slug> [--confirm <token>]` | `DELETE …/lists/{slug}?dry_run=true` |
| Public read (no key) | — | — | `GET /content/directory/lists?category=&place=` · `/lists/{slug}` |

Writes need `content:write`, reads `content:read`. The `@spideriq/mcp-publish` package does not carry these
tools (its list is kept small). Use the kitchen sink, the CLI or HTTP.

## Step 1 — pick a topic that the data can answer

Copy **only topics and method** from list sites such as top10berlin: never their text, photos or
rankings. A topic is good when a field of the listings decides it:

| Kind | Example | Decided by | Today |
|---|---|---|---|
| Plain type | "The best breakfast in Chicago", "Seafood in Memphis" | `google_categories` | ✅ |
| Opening day | "Groomers open on Sunday" | `open_on` (the listing's hours) | ✅ where hours are filled |
| Popularity | "Best rated with 50+ reviews" | `min_reviews`, `min_rating` (a real rating only) | ✅ |
| Feature | "Wine bars", "Live music", "Beer gardens" | a Google category that says it | ✅ for the few that exist |
| Occasion, mood, season | "First date", "Rooftop", "Fireplace", "Late night" | needs data we do not hold | ❌ wait for the data (never guess) |

**Topic seeds.** Start from these. Check the count first: `directory_list_create` answers with
`build.count` and `build.thin`.

- **Gusto (restaurants):** breakfast · brunch · seafood · family restaurants · fine dining · buffet ·
  wine bar · cocktail bar · beer garden · live music · dinner theater · pizza · steakhouse · sushi ·
  cheesesteak (Philadelphia) · barbecue · open on Sunday (where hours exist).
- **YAP (groomers):** open on Sunday · best rated with 50+ reviews · mobile groomers (comes to you) ·
  cat groomers · self-service dog wash · groomers with day care.
- **Another startup:** first the plain types of its categories, then opening days, then "best rated with
  N+ reviews".

**One list per site while it is tested.** Do not roll out lists city by city until the owner says so.
Do not make neighbourhood pages.

## Step 2 — the rule

```json
{
  "title": "The best breakfast in Chicago",
  "category": "restaurants",
  "city_slug": "chicago-il",
  "place_name": "Chicago",
  "rule": {
    "google_categories": ["breakfast", "brunch"],
    "min_reviews": 50,
    "size": 10,
    "chains": "out",
    "one_per_brand": true,
    "order": "score",
    "fit": { "open_on": ["Sunday"], "has": ["website", "photo"] }
  },
  "editor_name": "Dana Editor"
}
```

| Key | Default | Meaning |
|---|---|---|
| `size` | 10 | places on the list (3–50) |
| `min_places` | = size | fewer candidates than this → the list is **thin** and cannot be published |
| `google_categories` / `exclude_google_categories` | — | words matched inside Google's categories ("breakfast" matches "Breakfast restaurant") |
| `min_reviews`, `min_rating` | — | `min_rating` reads a **real** rating only: a placeholder never passes |
| `open_on` | — | a day (`Sunday`): open that day (hours set and not "Closed") |
| `chains`, `chain_min_locations` | `out`, 5 | a chain = an own website domain held by 5+ listings of the site |
| `one_per_brand` | true | two branches of one brand → the best one stays |
| `order` | `score` | or `reviews`, `rating` |
| `weights` | popularity .5 · quality .3 · fit .2 | the score's mix (a part no place has is left out) |
| `fit` | — | evidence for the list's purpose: `google_categories`, `open_on`, `has` (website, photo, hours, phone), `name_has` |
| `exclude` | — | public_ids to leave out |
| `schema_type` | auto | `Restaurant` when a Google category says restaurant, else `LocalBusiness` |

Unknown keys are refused, not dropped (`invalid_list_rule`, naming each problem).

**The score** (0–5, always labelled "computed from Google data"):

- **popularity** = the review count on a log scale (the most reviewed place gets 5);
- **quality** = the Google rating, **only when it is real**. A placeholder 4.0 or a 1,024 review count
  never counts (PD-43 rule);
- **fit** = the share of the rule's fit checks the place meets.

The score is **never** put in an `AggregateRating`: Google refuses review markup that a site gives its own
picks. The rating shown on a place is Google's rating, and only when it is real.

## Step 3 — read the facts, then write

`directory_list_get <slug>` gives each place `score.facts` (rank, name, city, postal_code,
google_categories, review_count, rating when real, domain, price_level, and hours on the rule's days),
`score.evidence` (which fit checks it met), plus `build.dropped` (chain, same_brand, excluded) and
`publish_problems`.

**Every sentence of a text traces to a field.** If no field says it, do not write it ("cosy", "romantic",
"the best pancakes" are not in the data).

| Part | Words | What it says |
|---|---|---|
| Title | ≤ 70 characters | the question in the words people type. **No year**: the page adds the year of the last real change. A thin list is titled "The N best …" with N = the real count |
| Intro | 60–120 | how many candidates there were, what the rule kept, one true pattern ("three of the ten say Pancake in their name") |
| Method (`method`) | 15–40 | how the places were picked, the data's date, and what we did not do: "Ranked by Google review count and fit on 30 Dec 2026, one place per brand, no national chains. We have not visited these places." |
| Reason per place | 30–60 | why **this** place fits **this** list: the place (ZIP or city) + the list's criterion + one concrete fact. "Elly's Brunch & Cafe (60630) opens at 6:30 am on Sundays and serves until 2:45 pm; 2,394 people have reviewed it on Google." |
| Editor (`editor_name`) | a real person's name, or leave it empty | never an invented person |

Send the reasons with `places: [{public_id, reason}]` on create or update. On update, `places` is also
**the order**: you may reorder the rule's candidates or drop one (leave it out). A place the rule does not
pick is refused (`place_not_a_candidate`).

## Step 4 — refuse a thin or a weak list

Publishing is refused (`list_not_publishable`, with `problems`) when:

- `list_too_thin`: fewer places than `min_places`. **Never pad to 10.** Either set `size` and
  `min_places` to the real count and title it "The 9 best …", or leave it unpublished until the data
  covers it;
- `reason_missing`: a place has no reason;
- `method_missing`: the method line is empty.

Also refuse it yourself, even when the server would publish it, if:

- a reader from the city would distrust it (the famous names are missing from our data: say so to the
  person, do not publish);
- the reasons all say the same thing ("many reviews"): the data cannot answer this topic yet;
- the topic needs data we lack (occasion, mood, late night with no hours).

## Step 5 — hand it over

Tell the person the list's slug, its preview (`directory_list_get`) and what you did not check. A person
publishes: `directory_list_publish` (or `spideriq directory lists publish <slug>`). The page is then at
`/<directory_base>/lists/<slug>` on a Liquid site, and at the startup's own route on a Next.js site
(`TopListPage` in `@spideriq/publish-sdk/directory`). The list index is at `/<base>/lists`,
`/<base>/lists/<category>` and `/<base>/lists/<category>/<place>`.

`updated_at` ("Last updated") moves **only** on a real change of the texts, the places or their order. A
rebuild that picks the same ten in the same order does not move it. Never touch a list to make it look
fresh.

## Do not

- Put a paid or subscribing business in the ten. Paid placement is an open owner decision (D3). Until it
  is made, the ten are earned.
- Copy another site's text, photos, rankings or reasons. Copy only topics and method.
- Write a fact no field holds, or a superlative no field proves.
- Make neighbourhood pages, or add a data source (that is separate work).
- Publish more than one test list per site before the owner rolls lists out.

## See also

`references/directory-pages.md` (the directory, its URL prefix, the listings) · the door note
`docs/services/catalog/doors/publish-data.md` § Top-10 lists.
