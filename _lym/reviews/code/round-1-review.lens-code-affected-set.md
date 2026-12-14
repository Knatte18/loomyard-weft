```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I traced what calls, reads, asserts or describes it, and checked whether the diff left any of those wrong.

**Per change: the set found, covered or not**

1. **`Check.LandlockMissing` and `layerLandlock` removed, and the leniency in `checkStart` dropped** (`internal/tenting/tenting.go`, `internal/shuttleengine/tenter.go`).
   - Go callers: none left (grep finds no hits). Covered.
   - `shuttleengine/doc.go`: the leniency line is removed. Covered.
   - `TestTentReach` rows: replaced with rows for state n/a. Covered.
   - `pattern/PATTERN-tent-git-writes.md:127`: still says "Where tenter reports its landlock layer not enforced, neither refusal applies." **Not covered.**
2. **`Config.TentingState` added, and the dobby upkeep, the operator session, creel, the strand broker and the hub view now gate on state `on`.**
   - `beamcli/dobbyprime.go` comments: updated. Covered.
   - `beamcli/doc.go:326-332`: still says "while the tenting switch is on" three times. **Not covered.**
   - `creelengine/tenting.go` interface doc: updated. Covered.
   - `creelengine/doc.go:73-83`: still says "A strand is also tented while its hub's switch is on" and "while the hub's switch is on". **Not covered.**
   - `strandbroker` facts and the decide message: updated. Covered.
   - `strandbroker/refusal.go:39`: the `RuleTenting` comment still reads "while the hub's tenting switch is off". **Not covered.**
   - `decide_test` asserts only the rule, not the message text. Covered.
   - `pattern/PATTERN-agent-addressing.md:25`, the rule text: "a sender is tented when its hub has `shuttle.tenting` on". Creel now judges by state `on`. **Not covered.**
   - `pattern/PATTERN-strand-broker.md:77`: "the dobby starts it while `shuttle.tenting` is on". The dobby now starts creel only in state `on`. **Not covered.**
3. **Off Linux now resolves to state n/a.** The diff drops "as off Linux" from `shuttleengine/doc.go:120`. `shuttleengine/doc.go:201` still says "With the switch on and no lym binary to run tenter, as off Linux, … it is an error". **Not covered.**
4. **Hub view gains the n/a state** (the `header.html` template and `HeaderFacts.TentingNotApplicable`).
   - The viewcli integration test is updated. Covered.
   - `docs/hub-view.md:154`: still says "The tenting switch shows `shuttle.tenting`, `on` or `off`". It has no n/a, and the overview doc is the only one that changed. **Not covered.**
5. **Reed's tenting switch** (the option, the click line, the binding argvs and the `tenting-set` verb).
   - Every test of the count of `bindingArgvs` arguments, every set-option count and every pin list is updated (`attach_test`, `windowsize_test`, `bindings_test`, `barstate_test`, `barpush_test`). Covered.
   - Reed and shuttlecli doc comments, and `docs/overview.md`: updated. Covered.
6. **New machinesetup state `n/a`.**
   - `Complete` and the `Item.State` doc: updated. Covered.
   - `install.go`'s `needsInstall` and the recheck treat n/a as not installable. Correct.
   - Both `doc.go` and `overview.md` are updated. Covered.
7. **Commit trailers.** Each of the three `Loosened-Check:` lines in d69f5c7ea names the test, the change and an observed result on such a kernel. Accepted. There is no `Pattern-Departure:` trailer.
8. **Declared PATTERN changes:** the directive declares none, so nothing is raised.

**Findings**

- **MEDIUM, consistency.** `pattern/PATTERN-tent-git-writes.md:127` still exempts starts "where tenter reports its landlock layer not enforced". The diff removed that leniency from `checkStart` (`internal/shuttleengine/tenter.go`, around old lines 207-218), and state n/a now skips the check start altogether. The background contradicts the code, and its "Held by `TestTentReach`" claim no longer holds for that line.
- **MEDIUM, consistency.** `pattern/PATTERN-agent-addressing.md:25` still says "a sender is tented when its hub has `shuttle.tenting` on". `creelcli/tenting.go:66` now returns `TentingState() == TentingOn`, so in state n/a a hub with the switch on no longer makes its senders tented. The rule text no longer matches the code.
- **LOW, consistency.** `pattern/PATTERN-strand-broker.md:77` says "the dobby starts it while `shuttle.tenting` is on". `beamcli/dobbyprime.go:115` now gates on state `on`.
- **LOW, consistency.** `docs/hub-view.md:154` describes the tenting switch as showing only `on` or `off`. The diff adds the n/a display (`internal/hubview/templates/header.html:42`) without updating this doc.
- **LOW, consistency.** `internal/shuttleengine/doc.go:201` still names "as off Linux" as a case of the switch being on with no tenter, which now errors. Off Linux, `KernelEnforces` is false (`tenter`'s `LandlockABI` returns `ErrUnsupported` there), so the state is n/a and code runs untented with no error. The diff fixed the same phrase at doc.go:120 but missed this one.
- **LOW, consistency.** `internal/beamcli/doc.go:326`, `:329` and `:332` still say the dobby starts creel, watches the policy and renews logins "while the tenting switch is on". The diff changed those functions to gate on state `on` (`dobbyprime.go:53/77/98/115`) and updated their comments, but not the package doc.
- **LOW, consistency.** `internal/creelengine/doc.go:75` and `:83` still say "while its hub's switch is on". The diff redefined `HubTenting` as tenting on, meaning the switch on and a kernel that enforces tenter (`creelengine/tenting.go:20-21`).
- **LOW, consistency.** `internal/strandbroker/refusal.go:39`: the `RuleTenting` comment still reads "while the hub's tenting switch is off". The refusal now also fires in state n/a, and `decide.go:193-199` was reworded to say so.

Tool calls:
1. Grep for leftover `LandlockMissing` callers, the old broker message, the `beamcli` and `creelengine` doc paragraphs, the `refusal.go` comment, n/a test coverage and `tenting-set` mentions. My context lacked these consumers outside the diff.
2. Read `shuttleengine/doc.go:170-203`, `tenter.go` `RequireTenter`, `PATTERN-agent-addressing.md:20-30` and `PATTERN-strand-broker.md:72-80`. I had only grep hits for these lines, not their text.

No throwaway repositories created.
