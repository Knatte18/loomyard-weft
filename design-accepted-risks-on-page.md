# Record the operator's answer to each open risk in the threat model

`accepted-risks-on-page` · Task · enhancement, docs · starting · Worktree-Create

The operator answered the fifteen open risks in `docs/security.md` on 2026-12-26: eleven accepted, four refused.
The page still lists all fifteen as open.

## Change

In `docs/security.md`, move these eleven from Open risks to Accepted risks, each with its text and links kept,
and with the operator's decision of 2026-12-26 on the board note `accept-open-security-risks` as its source:

- Landing with no human reader
- Credentials an agent can read
- Acting as the operator
- Action scripts
- The word of a relay
- Readable files on an own-user farm
- Announcements on a local network
- The orch's config writes
- A hostile dependency
- Trusted providers
- Script in a dev-mode hub view

State the shared source once for the group, not on every item.

These four stay under Open risks, and the section's opening says the operator refused them on that date and wants them closed:

- Unmarked text
- Edits after vetting
- Secrets by name only
- Peers behind a Windows port proxy, its part on key files without limit

Rewrite the opening sentences of both sections to match, and any sentence elsewhere on the page that the move makes wrong.
Name no board entry for the four: the entries go once their work lands.
