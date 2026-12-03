# SCHEMA — the Spaces page data model

Spaces is a **static, client-only page**. It has no database, no server
actions, and no stored member data. Its entire "schema" is the card
model below, rendered from catalog data (`CATALOG.md`) plus two modal
models. A rebuild that adds a backend to this page has misunderstood
it: anything member-specific (entitlements, a member's Joe, My Spaces)
lives on the member's own Plunder & Riffle record, reached through
their own Muse's bridge connection — never stored by this page.

## Card

| Field | Type | Notes |
|---|---|---|
| `name` | string | Display name, e.g. "Thank You Engine" |
| `slug` | string | Catalog slug; gateway slug where one exists (see CATALOG.md) |
| `flow` | enum | `joe` · `own` · `kit` · `factory` · `rung` — decides the label, the action, and the modal |
| `label` | string | Derived from `flow`, never free-typed per card: `joe` → "Joe can run this"; `own` → "Day 0 — runs in your own Muse"; `kit` → "Kit + live page"; `factory` → "The upgrades live here"; `rung` → "Next rung — after your first win" |
| `audienceTag` | string \| null | e.g. "Start here", "For realtors", "First one free", "Day 0 · Free", "Graduation" |
| `blurb` | string | 2–3 plain sentences, the member's words (CATALOG.md) |
| `priceLine` | string | Exactly as read back from the Space's own surface or Dave's stated terms — never invented |
| `action` | object | Per flow: `joe`/`own` → Add button opening the flow modal; `kit` → live-page URL + kit repo URL; `factory`/`rung` → their modal |
| `telegramStart` | string \| null | For `joe` cards only: the start parameter carried to the member's OWN Joe (e.g. `space_listingpull`). It names the Space, never a bot — the bot is resolved from the member's record after sign-in |

## Flow modal

Three steps, rendered from a per-flow table — the steps are data, not
per-card code:

| Flow | Step 1 | Step 2 | Step 3 |
|---|---|---|---|
| `joe` | Sign in with Whop | Whop checks your entitlement | Your own Joe opens it (Telegram, Space pre-picked) |
| `own` | Sign in with Whop (or, for a free Space, a member referral) | Whop checks your entitlement | Your own Muse sets it up — states plainly Joe doesn't run this one |
| `factory` | What Super Muse is | The shell is free | Upgrades live here |
| `rung` | First win first | Graduation after it | Mission Control opens |

## Joe resolver modal

States, in order: (1) sign in with Whop — that's how we know which Joe
is yours; (2) your Joe is looked up from your own record (every member
has their own from the one-click Joe template; no bot yet → the
create-your-Joe step); (3) your bot opens in Telegram with the chosen
Space picked. Signed-out visitors see the same generic steps; a bot
link exists only after sign-in. **No bot username is ever a literal in
the page.**

## Seed data

The 12 cards in `CATALOG.md` are the public seed — the whole catalog,
nothing member-specific. There is no private data in this Space to
exclude: the page holds no rows, leads, members, or history.
