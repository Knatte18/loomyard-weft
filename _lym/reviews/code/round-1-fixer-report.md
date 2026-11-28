---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "The trim repeats until no home changes, as proposed, but keeps the members already on their home first. Trimming by order key alone could trim a window standing on its home, which then counts among the others, lowers the room again and leaves a free zone unused with both windows reported full."
  - id: F3
    disposition: fixed-differently
    reason: "The left desktop's grid is built again after all applies, as the first proposal says. Where the windows sit is read again first, given-back windows come last, the grid is capped at the screen's capacity, and a window left without a zone or untiled says so in its reason. The simpler ordering alternative was not taken, since two desktops that swap windows have no such order."
  - id: F4
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
---

# Fixer report, code round 1

## Changes

- F1: `retileVerbName` names the verb in `Use`, the reed pre-run skip check and the verb's error prefix.
- F2: `planRetile` trims every home before building any grid, and a trimmed window counts among its desktop's others (fixed differently, see above).
- F3: `Flow.putBack` builds a left desktop's grid again around a window that did not get to its home (fixed differently, see above).
- F4: a member counts as retiled only when the apply report shows it on its home alone; otherwise it is reported with `reasonNotLanded`.
- F6: the mode lookup is `retileWindowMode`, pinned by `TestRetileWindowMode`; `TestRetileVerb_RefusesOutsideAHub` pins the refusal.
  The test records an origin for the prime, since without one a prime read under its own name yields the same mode.
  The unverified fixture fact: the refusal runs in a `git init` directory under `t.TempDir()`, which has no Bolt checkout.
- F7: applied windows are recorded however the applies end, and the verb's error envelope keeps the report's lists when it has any.
- F8: rows for a member on another screen and for an entry that took a newer window.
- F9: the package doc lists the unreadable mode and the full home.
- F10: the summary's blast radius names `reedcli`; its behaviour and test text follows the fix.
- F11: the contract test moves two windows in one apply.
  It is tier3 and was not run, only compiled through `go vet`.
- F12: the overview row names the retile, not the verb.
- F13: both error texts are compared exactly.

Commits: `b6f133fe4`, `3278e9c21`, `3e910c3d2`, `3e78c1270` for the self-check, and `582e80073` for the comment repair.

The comment repair followed a gate finding: comment lines the round added wrapped at a fixed column or reached 120 characters.
The listed comments are now one sentence per line, with no code changed.

`lym gate test ./internal/kwinplace ./internal/reedcli` passed after the last change.
The tier1 reed verb tests passed after the first commit.
The later commits change only comments in `internal/reedcli`.

## Self-check

- fix-code-correctness, MEDIUM (the put-back could cut the window it was run for): fixed differently.
  Given-back windows are cut first, so no window of another is left loose, and the reason says the desktop has no zone.
- fix-code-correctness, LOW (`trimToRoom` doc): fixed.
- fix-consistency, LOW (summary's tests paragraph): fixed.
- fix-consistency, LOW (`recordRetiled` doc): fixed.
- fix-consistency, LOW (summary line length): fixed.
- fix-proposal, MEDIUM (capped put-back grid): fixed, merged with the first line.
- fix-proposal, LOW (a failed apply may have moved its window): fixed by reading the windows again before the put-back.
- fix-affected-set, LOW (reed package doc): fixed.
- fix-affected-set, LOW (unplaced-window docs): fixed.
- fix-affected-set, LOW (put-back's apply report discarded): fixed differently.
  The report is read for the given-back windows; the members were already confirmed on the desktop by the first apply.

## Disputed

## Deferred

## Rulings
