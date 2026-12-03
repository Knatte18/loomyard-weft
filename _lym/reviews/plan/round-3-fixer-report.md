---
dispositions:
  - id: F17c
    disposition: fixed-differently
    reason: "The proposed overview clause names only the unlisted area hub as the worker's reaching input and drops D7's refusal, while the proposed card 18 text and the code (`internal/creelcli/hubdirectory.go:99-100,143-144`) also reach the refusal while the records cannot be opened; the overview names both inputs and keeps D7's refusal, and card 18 line 20 points at the two inputs below instead of the proposed `reached only by that input`, which named an input before the card states it."
  - id: F19
    disposition: fixed
---

## Changes

- **F17c** (fixed differently):
  - `_lym/plan/18-spawn-site-refusals.md` line 22 is replaced with the proposed text, which says the worker builds its geometry through `hubDirectory.Geometry`, never `creelcli.hubGeometry`, and reaches the refusal for an area hub no registry entry lists yet and while the records cannot be opened.
    The existing citation of `TestHubDirectory`'s Startable row is kept; the row is at `internal/creelcli/hubdirectory_test.go:176`.
  - Line 20 now reads "`spawnDaemon`'s refusal is reached from outside the area only by the two inputs named below, and takes no reaching test", and line 21 says "Each other path".
  - `_lym/plan/00-overview.md` `### Decision: tests`: the creel clause names both reaching inputs and keeps D7's refusal.
    It reads "a guard behind `hubDirectory.Startable` and D7's refusal that another hub's outbound worker reaches only for an area hub no registry entry lists yet or while the records cannot be opened, with no reaching test".
- **F19** (fixed as proposed): `_lym/plan/22-area-slack-records.md` line 82 is replaced with the proposed text.
  For an area hub, `wakeLoop.watch` creates no directory and opens the forwarding directory through `OpenBeneath` with `O_RDONLY|O_DIRECTORY`.
  It holds the descriptor and watches its `/proc/self/fd/<n>` path, and when the open fails it falls back to `diskCheck` polling.
  The inbox `MkdirAll` stays.
  Checked: `fswatch.Watch` filters events on `filepath.Base` (`internal/fswatch/fswatch.go:88`), so the base-name filter still matches under a `/proc/self/fd` path.
  Still unverified, as the review says: whether inotify delivers events through that path. The card's fallback covers the case where it does not.

No test was added or changed, so nothing was red-checked.
The edits change prose only and no target.

## Self-check

- fix-consistency, LOW: the overview's "only" named one reaching input where card 18 names two. Fixed: the overview names both.
- fix-consistency, LOW: card 18 line 20 said "the input" (singular). Fixed: it now says "the two inputs named below".
- fix-claims, MEDIUM: the overview clause omitted unreadable records. This duplicates the first fix-consistency finding and is fixed the same way.
- fix-claims, LOW: the singular "input" on card 18 line 20. This duplicates the second fix-consistency finding and is fixed the same way.
- fix-proposal, MEDIUM: the overview clause dropped a reaching input. This duplicates the first fix-consistency finding and is fixed the same way.
- fix-proposal, LOW: the overview dropped D7's refusal. Fixed: the clause names `hubDirectory.Startable` and D7's refusal.
- fix-affected-set: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
