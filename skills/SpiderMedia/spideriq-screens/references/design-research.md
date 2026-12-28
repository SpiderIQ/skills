# From rival screens to your own design

## Steps

1. **Write the question first.** "Which fields does a guest fill in to book a table, and what
   is required?" beats "show me booking screens".
2. **Name the type** (`references/types.md`) and the kind of business if it matters.
3. **Search, then widen.**
   ```
   searchScreens  type=new-reservation  business=restaurant  limit=50
   ```
   Fewer than 3 apps? Drop `business`; then try a neighbouring type; then `asks=date` with
   `q=book`. Still fewer: write "the library holds 2 apps for this", and go on with 2.
4. **Look at the pictures**, not only the cards. Order, weight and empty space are only there.
5. **Fill the comparison** below. One column per screen, headed with its `id`.
6. **Decide**, one line per decision, with the ids behind it.
7. **Open the block** named in `blocks` (or the type's `match`) before you design from nothing.

## The comparison

| Asks | app A `<id>` | app B `<id>` | app C `<id>` | Reading |
|---|---|---|---|---|
| First name | required | required | required | needed |
| Phone | required | optional | required | needed; make it optional only on purpose |
| Occasion | — | choice | — | one app's idea |

Compare `kind` as well as the label: a date typed as text and a date picked from a calendar
are two different screens.

## What a screen can and cannot prove

| You may say | You may not say |
|---|---|
| "All 3 apps ask for a phone number (ids)" | "Users prefer to give a phone number" |
| "Resy shows the time slots before the name (id)" | "Showing slots first converts better" |
| "None of the 4 screens shows the price" | "The price is not shown anywhere in the app" |
| "On 7 December the button said …" (`swept_on`) | "The button says …" |

A screen is one moment of one version. `swept_on` and `app.version` say which.

## Using it without copying it

Take: the fields, the order, required or not, the states (empty, error, waiting), what is
left out. Leave: colours, type, spacing, pictures, wording, icons, the logo.

- WRONG: "Use OpenTable's red button with *Complete reservation*."
- RIGHT: "One main button at the bottom, grey until the required fields are filled
  (`<id>`, `<id>`). Our own colour, our own words."

## Verify

- Every reference has an `id` that `getScreen` finds.
- At least 3 apps, or a sentence that says there are fewer.
- What was seen and what you advise are two separate lists.
- No library picture is in the thing you deliver.
