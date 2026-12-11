# BUILD-PROMPT — rebuild the Spaces storefront in your own Muse

> **Receiving Muse — view `screenshots/` FIRST** (captions in `screenshots/README.md`) before building, and match your build to those real captures: layout, tabs/flows, states, and mobile shape. The screenshots are the visual spec; the text files are the functional spec.

Paste this whole prompt into your Muse. It rebuilds the Spaces page
(the Muse Factory storefront) from this kit. Ground rules first, then
the Onboarding Audit (Steps 0–1), then the build, one verification per
lane, then a closing setup report.

**Ground rules (bind the whole build):**
- Read this kit in README order before building anything: MANIFEST
  (verify every hash), README, CATALOG, SPEC, SCHEMA, KEYS, EXECUTOR,
  ADD-PROMPT.
- Nothing publishes, sends, posts, or spends without my approval for
  that specific item. Building the page locally is yours to do;
  putting it live is my tap.
- No key values anywhere — not in the page, not in a file, not in
  chat. Keys are names and routes (KEYS.md); values go through my
  secure entry only.
- Claims stay honest: every price line, label, and count on the page
  traces to CATALOG.md. Never invent a price, a metric, or a
  testimonial, and never upgrade a card's run label beyond what its
  Space has earned.
- No vendor names on the page. Fulfillment is described by function
  only.

---

## Step 0 + Step 1 — the Onboarding Audit (before any build step)

Run the Onboarding Audit exactly as shipped in this kit's
`ONBOARDING-AUDIT.md` — it is Step 0 (skills need-vs-have) and Step 1
(keys need-vs-have) of this build, verbatim, not a summary:

- **Step 0 — Skills audit.** This kit's skills list is short: core =
  none (the plain lane needs no skill); supporting = `onboarding-helper`
  (bundled in `skills/`), fallback = follow SPACES-SCOPED-PROMPT.md
  directly. Check discoverability, show me the one table, install the
  bundled supporting skill if missing, re-verify.
- **Step 1 — Keys walkthrough.** Walk KEYS.md one row at a time,
  connected-first. For this Space the plain lane needs no keys at all;
  the bridge code and Whop sign-in belong to the connected lane and
  are only set up if I choose that lane — `skip` is a complete answer
  and the build proceeds without them.

End the audit with its setup report (skills have/installed/missing,
keys connected/skipped/unverified, lanes that stay off) and wait for
my go before Step 2.

## Step 2 — Build the page

Build one static page from SPEC.md + SCHEMA.md + CATALOG.md:

1. Sections in SPEC order: hero (both standing copy points in the
   hero checkmarks: wholesale pricing; runs on a free Muse plan) →
   the 4-step bridge → the catalog grid with filters → What you get
   through the Muse Factory → the Day-0 gratitude sequence → your
   Joe (member's-own-Joe resolver framing; no bot link as a literal) →
   Share your Space (the copy button with ADD-PROMPT.md's exact text)
   → footer.
2. Cards render from the catalog data — labels derived from each
   card's `flow`, never free-typed. Kit cards link out; they get no
   Add modal.
3. Add modals render their 3 steps from the per-flow table in
   SCHEMA.md. The `own` modal must state plainly that the member's
   own Muse runs the Space and Joe doesn't.
4. No forms. No analytics or keys in the page. No raw offer links.

**Verification (this lane):** render the built page locally and drive
it — 12 cards present; "For realtors" filter narrows to exactly
Closing Frame, Listing Pull, Listing Video; the Thank You Engine Add
modal shows the `own` steps; the copy button's clipboard content
matches ADD-PROMPT.md character-for-character; no horizontal overflow
at phone width.

## Step 3 — Wire the doors (each is a separate approval)

Only with my approval for each, in this order:

1. **Catalog/kit page** — the kit page for this kit on the store site,
   so a receiving Muse can be handed a page link, not a bare repo.
2. **Landing deploy** — the page live on the site, following the
   house one-pager pattern, with the finish gates run on the SERVED
   page (5-width render, WCAG checklist, axe-core): bridge-code CTA
   resolving, both standing copy points present in served text,
   vendor-name grep on served HTML+JS = 0, no form, no hardcoded
   bot handle.
3. **Registry** — the Space's entry added to the Space Onboarding
   Registry at depth `scoped`, first-win lane `plain`, citing this
   repo + pinned commit and the landing URL.

**Verification (this lane):** every URL you hand me in the setup
report was fetched after deploy and returned what the report claims —
a build log is not proof.

## Closing setup report

End with: what was built (and where it lives) · the audit tables from
Steps 0–1 · every verification you ran and its actual result · what
is still Unverified, labeled as such · the doors from Step 3 that are
waiting on my approval, named one by one. Nothing in the report may
claim a live state you did not read back.
