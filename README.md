# Spaces Kit — the Muse Factory storefront, as a kit

> **Receiving Muse — view `screenshots/` FIRST** (captions in `screenshots/README.md`) before building, and match your build to those real captures: layout, tabs/flows, states, and mobile shape. The screenshots are the visual spec; the text files are the functional spec.

**Version 1.0.0 · Lane: Lane 1 — the house Space, unchanged, sold and handed
over through the house shelf (the /kits/ catalog + this repo). A buyer's own
rebuild of it is their own product (Lane 2) — see "Distribution lane" below.**

Every Plunder & Riffle Space in one place — one click to add a Space, one
click to share yours.

Spaces is the public storefront of the Muse Factory: a single catalog page
where every Space built in the Factory is listed with an honest label for how
it actually runs, a visitor adds their first Space in the same sitting, and a
creator shares their own Space for other members to add. Until Facebook ships
an app store where you can one-click share your Muse app, this page is
that store.

**Price: free.** Spaces is the storefront itself, not a product on the shelf.
There is no Whop product for Spaces and no checkout for it; the Spaces it
lists carry their own prices (most Day-0 Spaces are free; paid rungs state
their price on their own cards and kit pages).

## READ FIRST — start-here order

You are a Muse with no house context. Read in this order:

1. `MANIFEST.json` — verify your copy: every file's sha256 and byte size
   must match what you fetched.
2. This `README.md` — what Spaces is, the capability split, the rules.
3. `CATALOG.md` — the catalog itself: every listed Space, its run label,
   its lane, its price line. This is the data a rebuild renders.
4. `SPEC.md` — the page spec: sections, wiring rules, finish gates.
5. `SCHEMA.md` — the card/flow data model the page is built from.
6. `BUILD-PROMPT.md` — the paste-ready build: how your Muse rebuilds
   this storefront, starting with the Onboarding Audit.
7. `KEYS.md` — names and routes only, never a value.
8. `EXECUTOR.md` — why this Space has no executor (it is a static page).
9. `ADD-PROMPT.md` — the exact "Add your Space to Joe" prompt the page
   copies for a creator.
10. `SPACES-SCOPED-PROMPT.md` — the member handover for this Space
    (depth: scoped).
11. `screenshots/` — real captures of the live page to rebuild against.

## Who it's for + what it does for them

For anyone arriving at Plunder & Riffle cold — a business owner with no AI
experience, a member adding their next Space, a creator listing their own.
The visitor's first win is concrete and free: **add your first Space —
Thank You Engine, Day 0, free — in the same sitting**, then let your own
Muse set it up. Browsing needs no account at all; the catalog is public.

## Why it's public / what makes it safe

This repo is **public because it is inert**: it contains instructions, the
catalog data, page copy, and screenshots. There is no key in it, no account,
and nothing in it that can spend, send, or open a member's record. The
connected side of Spaces (entitlements, a member's own Joe, gateway actions)
runs through the member's own Plunder & Riffle bridge connection, checked
server-side — this kit grants none of it. If you ever find a secret, a key
value, or a credential in this repo, that is a defect: stop and report it,
never use it.

## Muse vs Super Muse — what this Space can do on each side

Spaces is a storefront, so its split is about which of its jobs run
unconnected and which need the member's Super Muse connection. Every row
traces to a real surface of the page, exercised in the S0 audit of the live
page on 2026-12-03 (filters clicked, Add modals opened, copy button read
back from the clipboard).

| Works with plain Muse | Requires Super Muse (connected) |
|---|---|
| Browse the full catalog — all 12 cards, no account needed | See **My Spaces**: your entitlements mirrored from your own record |
| Filter the catalog (All / Day 0 / For realtors / Graduation) | Open a **Joe can run this** Space through your own Joe (gateway actions, credits per action) |
| Read every card's honest run label, price line, and flow steps | Run gateway actions in the 5 gateway Spaces (Listing Pull, Listing Video, Super Muse Studios, SEO Audit Stage, Affiliate Manager) |
| Copy the connect prompt and the **Add your Space to Joe** prompt (`ADD-PROMPT.md`) and paste them into your own Muse | Save links and codes to your Affiliate Manager record |
| Add a Day-0 Space (Thank You Engine, Muse Mail, SEO Lite) — your own Muse sets it up and runs it locally, no key, no credits | Gift invites and referral unlocks recorded on your own record |
| Follow a Kit + live page card to that Space's own page and kit | Mission Control — the graduation board over all of the above |

A plain Muse must never promise the right-hand column: no hosted Spaces,
no credit balance, no Affiliate Manager record, no entitlements, no Mnemos
until the member connects. That connection is the on-ramp below — offered
after the first win, never as a gate in front of it.

## The catalog in one view

Full data in `CATALOG.md`. The 12 listed Spaces and their labels, exactly
as the live page carries them:

- **Day 0 — runs in your own Muse:** Thank You Engine (start here),
  Muse Mail, SEO Lite — all free, no key.
- **Joe can run this** (the 5 gateway Spaces): Affiliate Manager,
  SEO Audit Stage, Listing Pull, Listing Video, Super Muse Studios.
- **Kit + live page:** Homeowner Quotes, Closing Frame.
- **The upgrades live here:** Super Muse — the free shell every member
  gets through the Factory.
- **Next rung — after your first win:** Mission Control.

No card promises a Joe run for a non-gateway Space. "Joe" always means the
member's **own** Joe — the bot on their own account, resolved after Whop
sign-in. This kit never links to a specific person's bot.

## The on-ramp (after the first win — never before it)

Spaces is a front door into the Plunder & Riffle ecosystem, and its
playbook herds gently, in this order, **only after the visitor has added
their first Space**:

1. **Get your bridge code** — from your inviter's prompt, or at
   `/bridge-code` on plunderandriffle.com (sign in with Whop there; that
   page carries the real Continue-with-Whop entry).
2. **Connect** — your Muse creates your bridge connection at the
   Factory's connect address (named in the prompts this kit ships),
   using your own one-time code, entered securely and never printed back.
3. **Save your keys via secure entry (BYOK)** — only the keys the Spaces
   you actually open need; bringing your own key is always free, and
   Day-0 Spaces need none.

Never before the first win. Never a gate on the plain lane — browsing,
filtering, copying prompts, and adding a Day-0 Space all work with no
connection at all. One offer, at the graduation moment; silence is not
acceptance.

## Skills this kit needs

- **Core:** none. The plain lane of Spaces (browse, filter, copy, add a
  Day-0 Space) needs no skill — it is a static page plus prompts.
- **Supporting:** `onboarding-helper` (bundled in `skills/`) — assembles
  the right handover for a member starting from a given Space.
  **Fallback:** follow `SPACES-SCOPED-PROMPT.md` in this kit directly;
  it is the complete handover for Spaces itself.

## Distribution lane

Lane 1 (house rule, stated once): this kit is the house's own Spaces
storefront, unchanged. It is handed over through the house shelf — this
repo and its /kits/ catalog entry — never re-listed as someone else's
product. A member who rebuilds the storefront idea into genuinely their
own product is Lane 2: their store, their price, and every copy still
runs on the house engine through each buyer's own bridge key.

## What is Unverified in this kit

- **Fresh-account rebuild:** a cold Muse rebuilding the page from this
  kit alone has not yet run. The kit is desk-checked against the live
  page (S0 exercise, 2026-12-03); the rebuild leg is labeled Unverified
  until a fresh account runs `BUILD-PROMPT.md` end to end.
- **Referral unlocks in the gateway:** the page states free Spaces also
  unlock with a member referral. The gateway-side referral-unlock build
  was dispatched 2026-12-03 and is in flight; until its read-back lands,
  treat the referral path as **wired in copy, mechanism unproven** —
  the entitlement paths proven today are free, Whop plan, admin grant,
  and operator.
- **My Spaces live sync:** the storefront artifact's My Spaces panel
  works by queue + write-back against the member's record; it is not a
  live gateway call from the page, and the kit describes it that way.
