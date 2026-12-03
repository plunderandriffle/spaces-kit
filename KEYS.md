# KEYS — what a rebuild needs, names and routes only

**No key values live in this kit, ever.** Values enter only through the
recipient's own secure entry, into their own storage. This checklist is
derived from what the Spaces page and its lanes actually touch.

## Plain lane (browse, filter, copy prompts, add a Day-0 Space)

| Key | Required? | Notes |
|---|---|---|
| — none — | — | The plain lane needs **no keys at all**. The page is static and public; the Day-0 Spaces it adds run in the member's own Muse on their own accounts (e.g. Thank You Engine uses the member's own account with the card-mailing service, obtained inside that Space's own setup — not part of this kit). |

## Connected lane (Super Muse side: My Spaces, Joe-run Spaces, records)

| Service | What it's for in this Space | Required / optional | Where the recipient gets their own | Verification call |
|---|---|---|---|---|
| Plunder & Riffle bridge key (the member's own bridge code, exchanged for their permanent bridge connection) | The connection every connected surface reads through: entitlements (`list_my_spaces`), Affiliate Manager record saves, gift invites, My Spaces write-back | Required for the connected lane only — never for browsing or a Day-0 add | The member signs in with Whop at `plunderandriffle.com/bridge-code` and mints their own one-time code there; their Muse exchanges it at the Factory connect address via secure entry | Their Muse lists the member's Spaces through the connection and reads the result back (the Spaces appear, with the run labels from CATALOG.md) |
| Whop account (OAuth sign-in — not a key) | Sign-in and entitlement: the Add flows and the member's-Joe resolution key off the member's Whop identity | Required for any Add | The member signs in with Whop on the site's own sign-in surface; no key is issued to or stored by this kit | The member's entitlement read shows the added Space on their own record |
| Telegram account (the member's own) | Where the member's own Joe lives; Joe-run Spaces open there | Optional — only for the `joe` lane | The member creates their own bot from the one-click Joe template (their Muse walks it; the bot token is theirs, entered by them in the template's own flow, never through this kit) | The member's own Joe answers in Telegram and lists the gateway Spaces they're entitled to |

## Rules

- Check connected-first: a member who already has a bridge connection
  is never re-asked for a code.
- A skipped key is recorded as skipped, and the lanes that need it
  stay visibly off — for this Space that means: no connection → the
  page still browses, filters, copies, and adds Day-0 Spaces.
- BYOK is always free: bringing your own key never carries a charge
  from Plunder & Riffle.
