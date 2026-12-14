```yaml
lens: repo-invariants
outcome: reported
```

Repo-invariants lens: the repository invariants each card breaks without touching the line that breaks them (test seams, doc text the card makes false, card order).

**Per card, each invariant checked:**
- **Card 1:**
  - Doc text: `pattern/PATTERN-lym-files.md` is edited by the card. Held.
  - Seams: no new struct. Held.
- **Card 2:**
  - Test seam: the card adds the first tests to the new package `internal/lymrelease` but names no `testmain_test.go` calling `tmuxkit.Main`. **Broken.**
  - Doc: the card creates `doc.go`. Held.
  - Order: functions with no production caller until cards 8, 10 and 12 are allowed. The test-only-code guard carries `//lym:only upkeep`, and `pattern/PATTERN-test-only-code.md` says "A card may therefore add a function that only a later card calls". Held.
- **Card 3:**
  - The card extends `doc.go`.
  - Pin and refused records go through `internal/state`. Held.
- **Card 4:**
  - The `allowedLinkCalls` key and the PATTERN-lym-files links section are both edited by the card.
  - The `main_test.go` header is named. Held.
- **Card 5:**
  - The `deps` seam is hand-built in the tests.
  - `PATTERN-cli-cobra` is edited for `machinecli`.
  - `doc.go` is edited. Held.
- **Card 6:**
  - `TestCommand_ExactChildSet`, `cli.go` and `cli_test.go` are covered.
  - `pattern/PATTERN-cli-cobra.md:66` ("`quarrycli` uses `internal/planglyph`") is not updated, though the probe now also uses `lymrelease`, `lymtemp`, `buildvcs` and `output`. **Broken (LOW).**
  - `verbs_test.go`'s "four verbs" header describes that file's own tests and stays true. Held.
- **Card 7:**
  - Hello fields and the new messages are pinned by `TestDecodePairing`'s FieldNames and seam lines, which the card edits.
  - `farmwire/doc.go` is edited. Held.
- **Card 8:**
  - The card extends `doc.go`. No reflective seam on `Machine`. Held.
- **Card 9:**
  - No reflective seam test covers farmlisten `State` or `Farm` fields. Held.
  - `farmlisten/doc.go` says "A listener told to drain refuses new leases and ends once no run is active". The card changes that rule (the listener also waits for an install under way) but lists `doc.go` under Extends only. **Broken (LOW).**
- **Card 10:**
  - `hubevents/doc.go` says "Knock-offs, landings and run starts are important." The card adds `KindReleaseRefused` to `importantKinds` but only lists `hubevents/doc.go` under Uses. **Broken.**
  - `farmcore/doc.go` and `gatecli/doc.go` are extended. Held.
- **Card 11:**
  - `buildCommand`'s callers and the tests are listed. Held.
- **Card 12:**
  - The card creates `tools/deploy/doc.go` and removes the `main.go` package comment. Held.
  - `testmain_test.go` already exists in `tools/deploy`. Held.

**Findings:**

1. **BLOCKING / design** — `_lym/plan/02-release-manifest.md`
   - Summary: card 2 creates the first test functions of the new package `internal/lymrelease` (`TestSignAndVerify`, `TestTreeHash`, `TestNextSerial`) but creates no `internal/lymrelease/testmain_test.go` whose `TestMain` runs `tmuxkit.Main`. `PATTERN-test-isolation` requires one in every test package, and no later card adds it.
   - Fix: add `internal/lymrelease/testmain_test.go` to card 2's Create list, shaped like `internal/farmcore/testmain_test.go`.
   - Evidence: `pattern/PATTERN-test-isolation.md:22-26` ("Every test package runs its tests through `tmuxkit.Main`"); `internal/farmcore/testmain_test.go:1-15`; every touched package (farmlisten, farmcore, machinecli, quarrycli, tools/deploy) holds a `testmain_test.go`.

2. **MEDIUM / consistency** — `_lym/plan/10-replacing-start.md`
   - Summary: card 10 adds `KindReleaseRefused` to `importantKinds` and rewords the comment above it. `internal/hubevents/doc.go:24` still says "Knock-offs, landings and run starts are important.", which becomes false. The card lists that file under Uses, not Edit.
   - Fix: move `internal/hubevents/doc.go` to card 10's Edit list and name the release-refused kind in that sentence.
   - Evidence: `internal/hubevents/doc.go:24`; `internal/hubevents/importance.go:14-16`.

3. **LOW / consistency** — `_lym/plan/09-listener-release.md`
   - Summary: card 9 makes `drainWhen` and `Run` wait for an install under way before the listener ends. `internal/farmlisten/doc.go:165` ("A listener told to drain refuses new leases and ends once no run is active.") then gives an incomplete end condition. The card lists `doc.go` under Extends, which allows only additions.
   - Fix: move `internal/farmlisten/doc.go` to Edit and reword line 165 to name the install wait.
   - Evidence: `internal/farmlisten/doc.go:165`.

4. **LOW / consistency** — `_lym/plan/06-quarry-probe.md`
   - Summary: `pattern/PATTERN-cli-cobra.md:66` names what `quarrycli` calls ("`quarrycli` uses `internal/planglyph`"). The probe adds calls into `lymrelease`, `lymtemp`, `buildvcs` and `output`, and no card updates the line. Card 5 does make the matching update for `machinecli`.
   - Fix: add `pattern/PATTERN-cli-cobra.md` to card 6's Edit list and name `lymrelease` (and `lymtemp`) beside `planglyph`.
   - Evidence: `pattern/PATTERN-cli-cobra.md:66,76`.

No throwaway repositories created.

**Tool calls:**
1. grep for reflective and seam tests and the enforcement allowlists: needed to find which shared structs a seam test pins, which the manifest lacked.
2. Read the test-only-code guard's roots, `registration_test`, hub event tests and seam lines: needed to check card order against the reachability guard.
3. Read the test-only-code guard's tier, the `machinecli` seam, and grep of the gate-farm and child-processes patterns: needed to judge whether cards 2–8 could fail the guard.
4. Read the PATTERN-test-only-code staging rule, the child-processes rule, the gate-farm pattern and the `farmlisten/doc.go` claims: needed for the doc text the cards change.
5. Read the `PATTERN-cli-cobra` lists, `hubevents/doc.go`, the `gatecli` and `farmcore` docs and the quarry "four verbs" sites: needed for doc text the cards make false.
6. Read the TestMain invariant in `PATTERN-test-isolation` and `farmcore/testmain_test.go`: needed to confirm what a new test package must hold.
