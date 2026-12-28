# The 139 screen types, 16 groups

`listScreenTypes` answers the live list with `counts` (approved, open) and the block that builds
each (`match`: `kind`, `block`, `name`, `readiness`, `also`, `why`). With a key `match` may also say `basis`;
without one it never does. Use this page to pick an id without a call.

## Picking one

- **The most specific type wins.** A form that books a table is `new-reservation`; `create` goes in `also_types`.
  The seven of *Core job* fit almost anything, so they come last.
- **Who uses it decides the group.** A venue's own day list is `o-today`; a guest's bookings are `reservation-list`.
- **Often mixed up:** `verify-email` (type the code) and `forgot-sent` ("check your mail") · `plans` (compare) and
  `paywall` (blocks you until you pay) · `plan` (what I have now) · `invite` (I invite) and `accept-invite` (I was invited) ·
  `failed` (something broke) and `denied` (no permission) · `card` (the payment card), not a content card ·
  `report` (report or block a person), `a-report` (rate or report an AI reply) and `o-report` (the owner's numbers).
- **Nothing fits?** Leave `type` out and say so. Do not pick the nearest wrong one.

## Restaurants (`restaurant`)

| id | Screen |
|---|---|
| `new-reservation` | Book or add a table reservation |
| `reservation-list` | Reservations of a guest or a venue |
| `booking-settings` | Reservation rules of a venue |
| `dish` | One dish |
| `menu-section` | A section of a food menu |
| `menu-settings` | Settings of a food menu |

## Start (`c1`)

| id | Screen |
|---|---|
| `launch` | Launch, splash |
| `update` | Update needed or maintenance |
| `welcome` | Welcome |
| `look` | Look around without an account |

## User (`c2`)

| id | Screen |
|---|---|
| `signup` | Sign up |
| `login` | Log in |
| `verify-email` | Verify email |
| `verify-phone` | Verify phone |
| `forgot` | Forgot password |
| `forgot-sent` | Check your mail |
| `new-password` | New password |
| `accept-invite` | Accept an invite |
| `twostep` | Second sign-in step |
| `session-ended` | Session ended |
| `logout` | Log out |

## Onboarding (`c3`)

| id | Screen |
|---|---|
| `start-setup` | Setup start |
| `step` | One setup step |
| `step-perm` | Permission step in setup |
| `setup-left` | Save and close the setup |
| `setup-back` | Come back to the setup |
| `step-failed` | Setup step failed |
| `step-review` | Check your answers |
| `setup-done` | Setup done |
| `setup-list` | Setup checklist on home |

## Main app (`c4`)

| id | Screen |
|---|---|
| `home-empty` | Home, first time |
| `home` | Home |
| `tabbar` | Tab bar |
| `topbar` | Top bar |
| `more` | Menu, More |
| `search` | Search |
| `results` | Search results |
| `no-results` | No results |

## Core job (`c5`)

| id | Screen |
|---|---|
| `list` | List of things |
| `detail` | One thing |
| `create` | New thing, a form |
| `edit` | Edit a thing |
| `confirm` | Are you sure, or check before sending |
| `saved` | Done, saved |
| `history` | History |

## Owner tool (`c5a`)

| id | Screen |
|---|---|
| `o-today` | Owner's day at a glance |
| `o-setup` | Set up the business tools |
| `o-work` | Owner's work queue: orders, bookings, jobs |
| `o-item` | One order, booking or job |
| `o-customer` | One customer |
| `o-msg` | Message a customer |
| `o-edit` | Edit what the business sells or shows |
| `o-stock` | Stock and availability of items |
| `o-pause` | Pause taking orders or bookings |
| `o-hours` | Opening hours |
| `o-team` | Staff list |
| `o-invite` | Invite staff |
| `o-role` | What a staff member may do |
| `o-help` | Help for the owner |
| `o-report` | Numbers and reports |
| `o-pay` | Take or set up payments |
| `o-balance` | Balance and payouts |
| `o-market` | Marketing and promotion |
| `o-noshow` | No-shows and deposits |
| `o-places` | Several locations |
| `o-advice` | Tips to grow the business |

## Agent-first (`c5b`)

| id | Screen |
|---|---|
| `a-talk` | Conversation with an AI agent |
| `a-composer` | Message box to an AI agent |
| `a-threads` | List of AI conversations |
| `a-first` | First open of the agent |
| `a-guess` | Check what the agent understood |
| `a-plan` | The agent's plan before it starts |
| `a-progress` | Agent working |
| `a-approve` | Approve before it goes out |
| `a-draft` | Edit the agent's draft |
| `a-waiting` | The agent waits for you |
| `a-viewer` | The agent's result outside the chat |
| `a-tabs` | Normal tabs with the agent's results |
| `a-done` | What the agent did, and undo |
| `a-failed` | The agent got stuck |
| `a-report` | Rate or report an AI reply |
| `a-consent` | What the AI sees |
| `a-person` | Ask for a person |
| `a-limit` | AI limit reached or agent down |
| `a-rules` | What the agent may do alone |
| `a-tools` | Connected tools of the agent |
| `a-voice` | Talk mode |
| `a-who` | Who the customer is, for the agent |

## Messages (`c6`)

| id | Screen |
|---|---|
| `notifications` | Notifications |
| `push-ask` | Ask for push notifications |
| `chat` | Chat with a person |
| `rate` | Ask for a rating |

## My account (`c7`)

| id | Screen |
|---|---|
| `profile` | My profile |
| `change-contact` | Change email or phone |
| `change-password` | Change password |
| `security` | Devices and two-step |
| `settings` | Settings |
| `notif-choices` | Notification choices |
| `language` | Language and look |
| `delete-account` | Delete account |
| `deleted` | Deletion started |

## Workspace (`c8`)

| id | Screen |
|---|---|
| `create-company` | Create a company |
| `company` | Company profile |
| `switch` | Switch company |
| `members` | Members |
| `invite` | Invite a member |
| `pending` | Pending invites |
| `member` | One member |
| `roles` | Roles |
| `leave` | Leave or hand over |
| `no-right` | You cannot do this |

## Billing (`c9`)

| id | Screen |
|---|---|
| `plans` | Plans and prices |
| `paywall` | Locked feature, upgrade |
| `pay` | Pay, checkout |
| `paid` | Paid |
| `pay-failed` | Payment failed |
| `plan` | My plan |
| `card` | Payment method |
| `invoices` | Invoices |
| `limit` | Limit reached |
| `cancel` | Cancel the plan |

## Support (`c10`)

| id | Screen |
|---|---|
| `help` | Help |
| `articles` | Help articles, FAQ |
| `article` | One help article |
| `contact` | Contact support |
| `new-ticket` | New ticket |
| `tickets` | My tickets |
| `ticket` | One ticket |
| `report` | Report or block |

## Legal (`c11`)

| id | Screen |
|---|---|
| `privacy` | Privacy |
| `terms` | Terms |
| `ai-consent` | AI and my data |
| `mydata` | My data |
| `delete-web` | Delete the account by web page |

## When wrong (`c12`)

| id | Screen |
|---|---|
| `offline` | No internet |
| `failed` | Something failed |
| `notfound` | Not found |
| `denied` | Permission refused |

## Admin (`c13`)

| id | Screen |
|---|---|
| `admin` | Admin: people, content, payments, log |
