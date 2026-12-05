```yaml
lens: code-affected-set
outcome: reported
```

Task: review, through the code-affected-set lens, what the diff's changes force outside the lines it touches.

No findings under this lens. Every reader, doc and rule the changes reach is still correct.

**Per change, the set I found:**

1. **What `ArmDesktop` returns for a parent whose place is not known.** It used to return "" with no error; now it waits, then uses the stand-in anchor, and can return an error from the second `Query` or from a cancelled ctx. Covered.
   - `internal/reedcli/armwindowchild.go:83-87` logs any error, and its message ("placed once it shows") still holds.
   - `internal/kwinplace/child.go:50-54` (the `Arm` doc) still holds.
   - `internal/reedcli/doc.go:31-33` and the `window.go:3` header describe the arm verb in general terms, so they still hold.
   - `internal/kwinplace/doc.go:49-51` is updated by the diff.
   - The `ArmDesktop` doc comment is updated by the diff.
2. **How long the arm verb runs.** The new parent wait adds up to `armParentWait` (3s) inside `ArmVerbBudget` (7s), which `armTimeout` (15s) bounds. Covered.
   - The `ArmVerbBudget` doc ("the time the arm verb gives its plan and load", `child.go:45-48`) still holds.
   - A run that exceeds the budget is still logged by `armwindowchild.go:86`.
3. **The removed log line** "the window's desktop is planned once it shows, as its parent's place is not known yet". Covered.
   - No test, doc, stencil or fixture asserts it; a repo-wide search for the phrase finds nothing.
4. **The new `anchor` key on the pre-launch plan log, and the new give-up log line.** Covered.
   - Nothing parses either; they match the existing post-launch log at `flow.go:373-375`.
5. **`awaitParent` reused through a `Flow` copy with `parentWait` and `parentAbsentWait` replaced.** Covered.
   - Its error text quotes `f.parentWait` (`parentwait.go:47`), which in the copy equals the deadline span `armParentWait`, so the message stays true.
   - The post-launch caller (`flow.go:237`) is unaffected, since `Flow` is a value receiver.
   - `pattern/PATTERN-daemon-wakeups.md:127-129` describes this wait's backoff (1s floor, doubling to 8s), which the diff leaves as it is, so the entry still holds.
6. **The removed test row `AParentWhosePlaceIsNotKnownArmsNothing`.** Covered.
   - The behaviour it pinned is the one the goal removes, and three rows that assert the new behaviour replace it.
   - It is a behaviour change, not a loosened check, so no `Loosened-Check:` trailer is needed.
7. **Repository rules.** Covered.
   - `PATTERN-code-conventions`: the new bounds are named constants (`arm.go:20-23`).
   - `PATTERN-daemon-wakeups`: the wait is bounded and its wake floor is 1s.
   - `PATTERN-file-length`: `arm.go` stays small.
   - No other PATTERN entry covers `kwinplace`; a search of `PATTERN.md` and `pattern/` finds only the daemon-wakeups line.
8. **Commit messages and departures.** Covered.
   - 6e4485ebd carries a `Root-Cause:` trailer naming `Flow.ArmDesktop`'s early return, which the diff removes.
   - It has no `Pattern-Departure:` and no `Loosened-Check:` trailer, and neither is needed.
   - The directive declares no PATTERN changes, so nothing is owed under "Declared PATTERN changes landed".
9. **Stencil wording.** Covered.
   - The diff changes no stencil or spec, and no `.md`, `.tmpl` or `.yaml` outside `_lym` names `arm-window`, `ArmDesktop`, the arm script or `windowAdded`.

**Throwaway repositories:** none created.

**Tool calls:**
1. Grepped `.go` and `.md` files for the removed log phrase and the "not known" / "placed once it shows" wording, and read `internal/reedcli/doc.go:25-45`. My context had not searched for readers of the removed message or the reedcli package doc.
2. Grepped `.md`, `.tmpl` and `.yaml` files for arm-path names, and `PATTERN.md` and `pattern/` for `kwinplace`. The manifest held no doc, stencil or rule-document search.
3. Read `pattern/PATTERN-daemon-wakeups.md:95-150`, the one pattern file naming `parentwait.go`, which my context did not hold.
