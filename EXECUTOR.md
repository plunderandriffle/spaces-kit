# EXECUTOR — why this kit ships no executor

**Spaces has no executor crons and no scheduled refreshes. That is an
audit finding, not an omission.**

The audit (2026-12-03) established what the page actually is:

- A **static, client-only page**: no server actions (the artifact
  runtime reports it has no local action worker), no database, no
  queue. Its interactions — filtering, modals, clipboard copy — run
  entirely in the visitor's browser.
- The member-specific surfaces the wider Spaces experience carries
  (My Spaces in the fullstorefront app, Joe-run actions) do **not**
  live in this page. They run on machinery that already exists outside
  it:
  - Joe-run gateway actions queue in the engine and drain through the
    **Spaces gateway executor** on the engine side (the same drainer
    that serves Super Muse Studios, SEO Audit Stage, and Affiliate
    Manager) — that executor belongs to the gateway, not to this kit,
    and a rebuild of this page neither creates nor configures it.
  - My Spaces mirrors a member's entitlements by queue + write-back
    against the member's own record, inside the member's own Muse
    session — again, not a cron this page owns.

**Rebuild rule:** if your copy of the storefront needs a button to
"just work," the button must either be pure client-side (like the
filters and copy buttons here) or route to an existing engine surface
(the bridge connection, the gateway, Whop sign-in). Never invent a
cron, a drainer, or a background job for this page — a Spaces rebuild
with an executor of its own is a different, unaudited system.
