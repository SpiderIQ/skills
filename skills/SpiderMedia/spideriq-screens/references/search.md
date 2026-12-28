# Search the library

`searchScreens` · MCP `screens_search` · CLI `spideriq screens search [words]`

## The one rule

**Different filters narrow (AND). Several values of one filter widen (ANY).**

```
type=login            type=signup         →  login OR signup
type=new-reservation  asks=phone          →  a reservation screen AND it asks for a phone number
```

HTTP repeats the name (`?type=login&type=signup`). The CLI takes repeats or commas
(`--type login,signup`). MCP takes a list.

## Filters

| Filter | Values | Matches |
|---|---|---|
| `type` | a type id | the screen's own type and its `also_types` |
| `group` | `restaurant`, `c1` … `c13`, `c5a`, `c5b` | every type of the group |
| `app` | `com.opentable`, `resy.com` | the Android/iOS package or the website domain, not the name |
| `business` | `restaurant`, `salon`, … | the kind of business the app is for |
| `platform` | `android` `ios` `web` `web-mobile` | |
| `side` | `owner` `guest` `staff` | who uses the screen |
| `mode` | `guest` `signed_in` | the state it was captured in |
| `asks` | an input kind: `phone`, `date`, `money`, … | a screen with at least one input of the kind |
| `element` | `calendar`, `bottom-sheet`, `chat-bubbles`, … | a UI part on the screen |
| `block` | a block's slug | the screens it can build |
| `flow` | a flow id | that flow only, **in step order** |
| `swept_after` | `YYYY-MM-DD` | captured after that day |
| `own` | `ours` `rivals` `both` (default) | `ours`: only our own apps' screens (`own_app: true`); `rivals`: only rivals' |
| `q` | up to 200 characters, the first 10 words | any of the words, in the title, description, input labels, buttons, app name and, with a key, the words on the screen |
| `limit` / `offset` | 1-50 (20) / 0 and up | |

Order: screens whose own `type` you asked for, then those with more of your words, then the fullest
card, then the newest. **One app can fill the first page.** Ask for `limit=50` and count the apps,
or name the apps with `app`.

## The answer

```yaml
total: 42
own: 0          # how many of the 42 are our own apps' screens
limit: 20
offset: 0
items:
  - id: 2026-12-07-wix/table-reservations-guest-form
    type: new-reservation
    app: {package: com.wix.admin, name: Wix Owner, version: 2.134821.0}
    asks: [{label: First name, kind: text, required: true}, …]
    picture: https://…
    srcset: …
```

Without a key the answer has `total_open`, `locked` and `own` in place of `total`: only the first 5
rival screens of each type are shown, `locked` is how many more rival screens a key would show,
`own` how many of our own apps' screens it would show (ours are never open), and `getScreen` on a
locked one is a 404. Every screen says `own_app: true` or `false`. **With `locked` above 0 you have not seen everything:** send a key before you
say "the library has only…".

## Gotchas

- **A name is not an app id.** `app=OpenTable` finds nothing; use `com.opentable` or `q=opentable`.
- **An unknown `type` is refused**, with `did_you_mean`. It never reads as "no results".
- **A wrong key is a 401**, not a visitor's answer.
- **A 503 "not set up on this server"** means the library is not switched on. It is not "no results": say so and stop.
- **An id holds a slash.** `getScreen` takes it as it is: `/screens/2026-12-07-wix/pay-sheet`.
- 60 requests a minute with a key, 30 without. A 429 says how long to wait.
- `format=yaml` costs an agent far fewer tokens than JSON.

## Verify

You can name the number of *apps*, not only screens, behind the answer you give.
