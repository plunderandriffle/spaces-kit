---
name: onboarding-helper
description: "Onboarding Helper — prepares the right handover for a new member based on the Space they are starting with: scoped Spaces (like Thank You Engine) get a short prompt-only handover with only that Space's connections; full-route Spaces get the Day-0 Handover Packet plus their kit link. Use when a giver (Dave or a referrer) is about to bring a new member in through a specific Space and needs the kit, repo, and prompt prepared."
---

# Onboarding Helper — the right handover for the Space they're starting with

**Invoke:** run by the **giver's Muse** (Dave's, or a referrer's) BEFORE
any handover to a new member, whenever the starting point is a specific
Space. Not run by the member. Nothing this skill prepares is sent by the
skill — the giver reviews and sends it themselves.

**What this does:** one question — *which Space is this member starting
with?* — decides everything. The helper looks that Space up in the
registry, and assembles a ready-to-send handover at exactly the depth
that Space needs: its prompt variant, its kit page and/or repo link, its
own required connections, its day-0 first proof, and the giver's
fill-ins. **Done** = a handover the giver can send after touching only
the marked fill-in spots, plus the post-handover check that proves it
landed.

## Changelog

- v1.0.0 — 2026-12-02 — Created at Dave's order (2026-12-02 20:12 ET):
  "The prompt should be based on the space they are starting with… the
  thanks.io offer doesn't need full onboarding because it uses Muse.
  Build onboarding helper to prepare kit or links to repos needed."
  Searched first: no existing skill prepares a per-Space handover
  (`super-muse-onboarding` runs the full route for the member's Muse;
  `replicate-space` builds kits — neither picks the onboarding depth per
  Space). Registry seeded with three live-verified entries (see Step 2).
  Cold-test state: **desk check only** — the two cold reads in the
  build report (Thank You Engine scoped assembly, Studios full-path
  resolution) were run by the author against the registry in the build
  run; no independent three-trial reproduction has run yet.
- 2026-12-02 — Kit repos live + public (Dave's order + public ruling):
  https://github.com/plunderandriffle/onboarding-kit (this skill, the
  registry, the Day-0 packet, the scoped prompts, super-muse-onboarding,
  ninety-nine-nine) and
  https://github.com/plunderandriffle/mission-control-2-kit (the MC2 kit
  export). **Canonical-source rule:** the repos are canonical; the
  workspace copies are working copies. A handover cites the repo +
  commit it was assembled from, and files are fetched at a pinned commit
  SHA when exactness matters. The repos are public because the
  instructions are inert without a member's own P&R bridge key — the
  engine entitlement, checked server-side, is the gate.

## Hard rules

- **Depth is the Space's, never the giver's habit.** A `scoped` Space's
  handover contains NOTHING from the full route: no bridge connect, no
  five unlocks, no Agent37, no Vercel Board, no Mission Control, no
  /build prompt, no Skillsync link. Leaking full-route content into a
  scoped handover is the failure this skill exists to prevent.
- **Scoped is a front door, not a lesser product.** Scoped setups do not
  require P&R (Dave's standing scoped-setup principle): lowest friction,
  one job. P&R and the Affiliate Manager arrive after the member's first
  win, as an invitation — never as a gate, a requirement, or a surprise
  second setup inside the first one.
- **Registry or nothing.** If the Space is not in the registry, do not
  improvise a handover. Report it as not-yet-registered and name what
  unblocks it (a live-verified kit/repo link, or Dave naming the
  onboarding shape). A plausible-looking handover built from memory is
  worse than a named gap.
- **Every link in a handover was verified live in the run that sends
  it.** Kit pages return 200, public pages load. A private repo link is
  carried only with its delivery surface (the kit page) — a member is
  never handed a bare private-repo URL as their way in.
- **Fill-ins come from the giver's OWN record only** — their invite
  code, their saved links. Never another member's code, never a
  house code, never an invented one. Placeholders stay placeholders
  until the giver fills them.
- **Claims stay honest.** No earnings promises, no invented numbers,
  no metrics. Prices and trial figures are stated exactly as the
  registry entry states them, with their source. Super Muse is free;
  money is only credits and one-time fees the member chooses.
- **Nothing sends from this skill.** Preparing a handover is not
  approval to send it. The giver's explicit go for that specific
  handover is the gate, every time.

## The method

### Step 1 — Name the starting Space

Ask the giver one question if it isn't already stated: **which Space is
this member starting with?** Take member name/business and the giver's
invite code / Fish link only if the giver offers them — the helper
works with placeholders for everything except the Space.

*Proof the step closed:* the Space is named in one line, in the giver's
own words.

### Step 2 — Look it up in the registry

Read `~/workspace/onboarding-playbook/SPACE-ONBOARDING-REGISTRY.md`
(house copy; a member-side giver's Muse reads the registry copy its
house provides — if no registry is reachable, stop and report that,
never reconstruct entries from memory).

- Found, depth `scoped` → Step 3A.
- Found, depth `full` → Step 3B.
- Not found → stop. Report: not-yet-registered, plus the unblocking
  step from the registry's admission rule. Do not proceed to Step 3.

*Proof the step closed:* quote the entry's depth and prompt-variant
line back from the file you actually read.

### Step 3A — Scoped assembly (e.g. Thank You Engine)

1. Open the entry's prompt variant file and take it **whole** — do not
   summarize it, extend it, or borrow steps from any other Space's
   entry or from the full route.
2. Verify the entry's links live, in this run (a prompt-only entry has
   no kit/repo links to verify — verify that fact against the kits
   index instead, and say so).
3. Mark the giver fill-in spots exactly as the variant file marks them.
4. Assemble: the variant's member first-step (download + code) + the
   paste block, as one sendable message.

*Proof the step closed:* the leak check — search the assembled handover
for the full-route terms (five unlocks, Board, Mission Control build,
/build, Skillsync) and for ANY $19 / Grow / Find Leads upgrade pitch.
Zero hits, or the handover does not ship. **Named exceptions (Dave,
2026-12-03):** (a) the Thank You Engine variant's own bridge-lite
connect (attribution + signup-link resolution + own-code save) is
part of that Space's scoped flow, not a leak; (b) its offer step may
name Fish Audio and Agent37 as quiz-matched starter-offer
recommendations Muse offers to sign the member up for. The upgrade
rule still binds absolutely: no paid-package ask anywhere in a
scoped handover.

### Step 3B — Full assembly (e.g. Super Muse Studios, Mission Control 2)

1. Start from the Day-0 Handover Packet
   (`~/workspace/onboarding-playbook/DAY0-HANDOVER-PACKET.md`) — it is
   the full variant's template. Do NOT edit the packet itself (Dave
   reviews it separately); produce the member's copy as the output of
   this run, with the packet's fill-in card applied.
2. Put THIS Space's kit page link first in the paste block and name the
   Space in the member message, per the packet's own fill-in card.
   Carry the entry's repo link only as the packet/kit directs (private
   repos ride behind their kit page).
3. Verify the kit page returns 200 in this run before the link goes in.
4. Note the entry's funnel facts exactly as registered (e.g. Studios:
   free commercial first → Whop $19 one-time incl. kit → Super Muse
   free) — in the giver's briefing line, never as new member-facing
   promises beyond what the packet already says.

*Proof the step closed:* the assembled copy names the Space, its kit
link resolves 200 in this run, and the packet's three fill-in spots are
the only placeholders left.

### Step 4 — The giver's briefing (always, both depths)

Hand the giver, alongside the handover itself, three short lines:

- **Depth + why:** "Scoped — Thank You Engine runs in their Muse,
  with one bridge-lite connect for attribution only; no P&R setup, no
  unlocks" (or "Full — this Space rides the whole route").
- **First proof:** the entry's day-0 win, in one line, so the giver
  knows what "it worked" looks like.
- **Fill-ins remaining:** the exact spots still holding placeholders.

### Step 5 — Post-handover check (after the giver sends)

The handover worked only when the member's side proves it:

- **Scoped:** the member's Muse reports the Space's own first-proof
  state — for Thank You Engine: list connected + cleaned count shown,
  Thanks.io account connected, first drafts presented, **the member's
  own affiliate code saved + read back (`list_my_offers`)**, and
  **the Muse Mail address confirmed** (send happens only on the
  member's approval, which is theirs to give, not a check the giver
  runs).
- **Full:** the member's Muse runs the connection reads
  (`check_my_unlock`, `list_my_offers`, `get_account`) on the member's
  own record and quotes them back — the packet's own check.

If the proof doesn't come back, the handover — not the member — is
what failed; say which step's evidence is missing.

## Blocked paths

- **Space not in the registry** → named above: report + unblocking
  step. Never improvise.
- **A registered link fails its live check** → stop that handover,
  report the exact link and its status. Do not substitute a search
  result, a guessed URL, or an older snapshot of the page.
- **The giver wants full onboarding for a scoped Space** ("just give
  them everything") → Dave's standing rule outranks the ask in the
  moment: assemble the scoped handover, and note the ecosystem
  invitation line the scoped prompt already carries. Escalate to Dave
  only if the giver insists after seeing that note.
- **The member already has Muse + a connection** (existing-account
  case) → that is a different artifact
  (`~/workspace/onboarding-playbook/SUPER-MUSE-BUILD-PROMPT-EXISTING-ACCOUNT.md`),
  not this helper's full path.

## Done criteria — report all of these

- The starting Space named, and its registry entry quoted (depth +
  prompt variant) from the file actually read.
- The assembled handover: scoped (with the zero-hit leak check stated)
  or full (packet-based, kit link verified 200 in this run).
- Every link in the handover verified live in this run, or the
  prompt-only fact verified against the kits index.
- The giver's three-line briefing (depth + why, first proof, fill-ins
  remaining).
- The post-handover check named for that depth, so the giver knows
  what proof to expect back.
- Nothing sent — the giver reviews and sends.
