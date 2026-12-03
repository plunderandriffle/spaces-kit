# SPEC — the Spaces storefront page, as built and verified

**What it is:** one static page (client-only; no server actions, no
stored data, no forms). It is the public storefront of the Muse
Factory and the S4 landing page's own source: the deployed landing
page at www.plunderandriffle.com/spaces carries this same wiring.

## Sections (in order, as rendered)

1. **Hero** — "The Muse Factory storefront." Positioning: until
   Facebook ships an app store where you can one-click share your Muse
   app, this page is that store — one click to add a Space, one click
   to share yours. CTAs: "Open your Joe on Telegram — one tap" and
   "Browse the Spaces". Standing checkmarks under the hero: *Sign in
   with Whop — that's the whole gate · Runs on a free Muse plan ·
   Members pay wholesale pricing.*
2. **How a Space gets from Muse to this page** — the bridge in 4
   steps: Built in the Factory → Listed on Whop → Posted here → Opened
   the way it runs. Plus the rule block: the whole bridge is Whop
   OAuth — sign-in and entitlement both come from Whop; where a Space
   runs on your own key, BYOK is always free.
3. **The Spaces** — filter row + the 12-card grid from `CATALOG.md`.
   Intro states the label system and that "Joe" always means the
   member's own Joe. Free Spaces note both unlock doors (Whop sign-in
   or a member referral).
4. **What you get through the Muse Factory** — Muse (yours from
   Day 0, does ~95% of every setup) and Super Muse (the upgrades).
5. **Day 0: gratitude first, earning switched on** — the 4-step Day-0
   sequence: Muse Mail first → thank-you account signup through the
   referrer's link → Muse saves your affiliate code (read back as
   proof) → first thank-yous out to 4–5 past clients.
6. **One tap to your Joe** — the member's-own-Joe section: three steps
   (tap + Whop sign-in → we find the Joe on YOUR account → open it in
   Telegram with your Space picked). No bot yet → the one-click
   create-your-Joe step. No link to any specific person's bot, ever.
7. **Built a Space? Share it here** — the creator section with the
   one-click copy button for the Add-to-Joe prompt (`ADD-PROMPT.md`)
   and its copied-state confirmation.
8. **Footer** — "Spaces — the Muse Factory storefront · Sign in with
   Whop · Wholesale pricing for members · Runs on a free Muse plan."

## Modals (the Add flows)

Every Add button opens a 3-step modal whose steps depend on the card's
flow type (`SCHEMA.md`): `joe` (Whop sign-in → entitlement → your own
Joe opens it), `own` (Whop sign-in → entitlement → your own Muse sets
it up; states plainly that Joe doesn't run this one), `factory`
(Super Muse shell), `rung` (graduation). Kit cards have no modal —
they link to their live page / kit. A separate "Open your Joe"
resolver modal carries the signed-out framing: the bot link appears
only after sign-in, resolved from the member's own record.

## Wiring rules (stage gates, not suggestions)

- **Primary conversion = get their bridge code.** Add flows route to
  the site's Whop sign-in surface (`/bridge-code`, which carries the
  Continue-with-Whop OAuth entry and the member's own code minting).
- **Two standing copy points, always present:** wholesale pricing;
  runs on a free Muse plan.
- **No forms.** The page is Muse-to-Muse: no personal-info
  collection anywhere. Buttons and copy prompts are the working
  elements.
- **No vendor names or raw offer links** anywhere on the page.
- **No hardcoded bot links.** Telegram/Joe actions open the resolver
  flow; a member's bot URL is built only from their own record after
  sign-in.
- **Copy prompts carry the connect link inside the copied text**
  (the Factory's bridge endpoint + the /bridge-code fallback) — an
  agent prompt with no address is a dead end.

## Verified behavior (S0 exercise, 2026-12-03, local render of the
## artifact's built page)

- Page loads; H1 "The Muse Factory storefront."; 12 cards render.
- Filters work; "For realtors" → exactly 3 cards.
- Thank You Engine Add modal shows the `own` flow verbatim, including
  "your Joe doesn't run this one" and the referral-unlock line.
- Copy button writes the exact Add-to-Joe prompt to the clipboard
  (read back headlessly) and shows the copied confirmation.
- Mobile viewport (390px): no horizontal overflow.
