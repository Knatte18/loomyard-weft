# An area states its inside folders and outside reach in one plain contract

`area-contract-show` · Task · feature, cwd, docs

Depends on: [`area-session-folders`](design-area-session-folders.md), [`area-session-fol-ruling-36c58f`](design-area-session-fol-ruling-36c58f.md)

## Seen (operator, 2026-12-05)

To pitch the closed area to people outside lym, its interface must be extremely clear:
what a lym process can do inside, a given set of folders,
and, strictly but plainly, what it can reach outside.
Today that contract is spread over the `closed-area` record's D1 to D17 and the area's ruleset file.

## Idea

One contract, printed by one verb such as `lym area show`, lists for a hub and for one session:

- **Inside:** each folder the process may read, and each it may write, per session as `area-session-folders` narrows it.
- **Outside:** each host exit by name, each socket it may connect to, and the network, which stays open.

The list is read from the ruleset the area enforces, never written by hand beside it,
and a doc page states it for a reader who has never used lym.
