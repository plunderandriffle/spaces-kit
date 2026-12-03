# CATALOG — the Spaces catalog data (source of truth for a rebuild)

The catalog a rebuild renders. Every row is traced to the live page as
exercised on 2026-12-03 (12 cards rendered; labels read off the cards;
flows opened). **Run labels are claims — a card may only carry a label
its Space has actually earned:**

- `own` — **Day 0 — runs in your own Muse.** Scoped Spaces: the
  member's own Muse sets them up and runs them locally. No key, no
  credits, nothing through Joe.
- `joe` — **Joe can run this.** The Space is registered in the Spaces
  gateway (the member's own Joe runs its actions after Whop sign-in;
  entitlement checked server-side; gateway actions cost the credits
  stated on the Space's own surface).
- `kit` — **Kit + live page.** A real product with its own live page
  and kit repo; NOT in the gateway. Its card links out — it never
  implies a Joe run.
- `factory` — **The upgrades live here.** Super Muse, the free shell.
- `rung` — **Next rung — after your first win.** Graduation Spaces,
  key-gated by design; never a Day-0 door.

## The 12 cards

| # | Space | Gateway slug | Label / flow | Audience tag | Price line (as shown) | Card action |
|---|---|---|---|---|---|---|
| 1 | Thank You Engine | — (scoped) | Day 0 — runs in your own Muse (`own`) | Start here | Free to start — a $10 trial covers your first sends, at wholesale pricing | Add — Whop sign-in → own-Muse flow |
| 2 | Muse Mail | — (scoped) | Day 0 — runs in your own Muse (`own`) | — | Free — step one of every Day 0 | Add — Whop sign-in → own-Muse flow |
| 3 | Affiliate Manager | `affiliate-manager` | Joe can run this (`joe`) | Day 0 · Free | First 5 links free — this is how Day-0 earning gets switched on | Add — Whop sign-in → Joe flow; or ask your Joe |
| 4 | SEO Lite | — (scoped) | Day 0 — runs in your own Muse (`own`) | — | Free — the hosted deep audit is the Super Muse rung | Add — Whop sign-in → own-Muse flow |
| 5 | SEO Audit Stage | `seo-audit-stage` | Joe can run this (`joe`) | Graduation | Free to run — the deep-dive rung after SEO Lite, on your own key. BYOK is always free | Add — Whop sign-in → Joe flow; or ask your Joe |
| 6 | Homeowner Quotes | — (kit) | Kit + live page (`kit`) | — | Free to start — Muse runs the whole chase for you | Live page: /vendorquotesaver · Kit: plunderandriffle/vendor-quote-saver-kit |
| 7 | Closing Frame | — (kit) | Kit + live page (`kit`) | For realtors | Gift plans from $49 — part of the realtor trifecta | Live page: /closinggift |
| 8 | Listing Pull | `listing-pull` | Joe can run this (`joe`) | For realtors | Paste a link — Muse pulls the listing in for you | Add — Whop sign-in → Joe flow; or ask your Joe |
| 9 | Listing Video | `listing-video` | Joe can run this (`joe`) | For realtors | Paste a link, get a film — your Joe can run it straight from Telegram | Add — Whop sign-in → Joe flow; or ask your Joe |
| 10 | Super Muse Studios | `super-muse-studios` | Joe can run this (`joe`) | First one free | First personalized commercial free — send a link or a story, get a film | Add — Whop sign-in → Joe flow; or ask your Joe |
| 11 | Super Muse | — (shell) | The upgrades live here (`factory`) | — | Free through the Factory — the shell itself is never sold | Factory flow modal |
| 12 | Mission Control | — (graduation) | Next rung — after your first win (`rung`) | — | Graduation — after your first Space is earning | Rung flow modal |

## Card blurbs (the page's own words, shortened only for length)

1. **Thank You Engine** — The front door of the whole Factory. Send real
   thank-you cards to your past clients — printed and mailed for you.
   Muse does all the work; you just approve each card. We lead with
   gratitude, and it costs nothing to start.
2. **Muse Mail** — The inbox your Muse can read. Signups, codes, and
   receipts land where Muse can act on them — so your Day-0 setup
   starts here, with no extra personal inbox to juggle.
3. **Affiliate Manager** — Every link and code you earn with, saved in
   one place. Muse grabs your affiliate code himself and files it
   here — then reads it back to prove it landed. Your links get
   collected once, not chased forever.
4. **SEO Lite** — A free SEO checkup of your website, run by your own
   Muse — a clear, tier-labelled report of what's helping, what's
   hurting, and what to fix first. No key, no credits, nothing to
   install by hand.
5. **SEO Audit Stage** — The full hosted audit, on stage. One input —
   a business name and city, or a URL — and the complete report runs:
   what's helping, what's hurting, and the fix for each, ready to hand
   to your Muse.
6. **Homeowner Quotes** — Tell Muse what your home needs — a furnace,
   a roof, a repaint. Muse finds local pros, gathers real quotes, and
   lines them up side by side for your one-tap approval. Nothing gets
   sent without your say.
7. **Closing Frame** — Paste a listing, get a framed painting of the
   home — the closing gift your clients actually keep. Listing in,
   painting out; Muse handles the in-between.
8. **Listing Pull** — Paste a listing link from any portal — Listing
   Pull fetches the full listing into Muse: the details, the photos,
   the works. It's the raw material every other listing Space builds on.
9. **Listing Video** — Paste any listing link and get a finished
   listing film — a narrated video of the home, produced for you. The
   listing goes in as a URL; a watchable film comes back.
10. **Super Muse Studios** — Ground zero for Super Muse videos. Watch
    the series, then make your own: send a link or a short story and
    get a custom ~30-second storyline produced with Super Muse. Your
    first personalized commercial is free.
11. **Super Muse** — The shell you get free when you come through the
    Muse Factory — and the home of every upgrade. Start on a free Muse
    plan; when you're ready to stop just adding Spaces and start
    shipping your own, this is where it happens.
12. **Mission Control** — Your whole Factory on one board — your Spaces,
    your invites, and your rooms in one place. The graduation rung:
    come here once your first Space is earning and you're ready to run
    the full set.

## Filters

All Spaces · Day 0 — free to start · For realtors · Graduation.
(Verified 2026-12-03: "For realtors" narrows the grid to exactly
Closing Frame, Listing Pull, Listing Video.)

## Rules a rebuild must keep

- The 5 gateway Spaces are the only `joe` cards. A Space joins the
  gateway by manifest registration + queue/write-back executor on the
  engine side — never by relabeling its card.
- Free Spaces state both unlock doors the page promises: Whop sign-in,
  or a member referral (referral mechanism: see README "Unverified").
- No raw offer/affiliate links anywhere in the catalog. Affiliate
  Manager resolves links at the moment of use.
- No vendor names. Fulfillment is described by function only
  ("printed and mailed for you").
