```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff back to the Goal in the decision record.

**Decisions.** The record has no plan, no `## Decisions` entries and no `Added after Discussion` entries, so I took the goal points from its Goal paragraph:
- G1: pair writes the list of lacking packages into a file in the farm directory.
- G2: pair clears that list once nothing is lacking.
- G3: while the hub is paired and its farm machine lacks a package, a gate call warns and names the setup script.

**Changes and what each traces to:**
- C1 adds `farmlacking.go`: the notice type, `farmLackingPath`, `recordFarmLacking` and `farmLackingWarning`. It traces to G1, G2 and G3.
- C2 is the `pair.go` hunk at line 324 that writes the notice when the probe answers. An empty `lacking` list clears it. It traces to G1 and G2.
- C3 is the `run.go` hunk at line 225 that prints the warning when the call may place runs on the farm. It traces to G3.
- C4 adds the `lymdirs.FarmLackingName` constant. It is forced by C1, under PATTERN-code-conventions' one-named-constant rule.
- C5 lists the new format in `PATTERN-sole-parsers.md`. It is forced by C1; that file says "A format another task adds joins this list with its sole parser."
- C6 updates `docs/gate-farm.md`, the `farmdoc.go` comment and the `pair.go` long help text. These are forced by C2 and C3, which made the existing docs on the join log stale.
- C7 adds `TestFarmLackingWarning` and the new assertions in `TestFarmPair`. They are forced by C1, C2 and C3 as tests of the new behaviour.
- C8 moves `originSlug` and `holdsParentLock` unchanged from `run.go` into `runparentlock.go` (commit 81b025dff). It is forced by C3:
  - `run.go` was 999 lines at the base and 1002 after commit 186ecc479.
  - That is past the 1000-line cap in PATTERN-file-length.
  - The moved code is byte-identical (diff 002, lines 212–239 against 262–289).

**Each goal point and the changes that build it:**
- G1 is built by C1 and C2.
- G2 is built by C1 and C2.
- G3 is built by C1 and C3.

**Findings:** none. Every change traces to a goal point or is forced by one that does, and every goal point is built.

Tool calls:
1. `git show` of `run.go` at the base and at 186ecc479 with `wc -l`, plus a `--stat` of 81b025dff. My context did not hold `run.go`'s length before and after the warning commit, which I needed to show whether C8 was forced by the line cap.

No throwaway repositories created.
