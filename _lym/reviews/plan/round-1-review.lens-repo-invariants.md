```yaml
lens: repo-invariants
outcome: reported
```

Lens: repo-invariants. For each card I checked test seams and tier tags, doc text the card falsifies, and whether its gate can pass from the state the earlier cards leave.

**Per card, each invariant checked**
- **Card 1:** no code, so no seam or doc invariant applies. Held.
- **Card 2:** `rig_test.go` declares no test, so no tier applies; seams and doc held. Card 4's `Uses` of the rig builders orders it after card 2.
- **Card 3:** tier and seam held. `drive.go` is on the ratchet at 1035 lines and may only shrink: **at risk** (finding 2). The doc comment of `TestDecideDrive` stays true. Held.
- **Card 4:** the doc comment of `TestGoDriver_Settle` (`drive_test.go:67`) is rewritten in the card. `drive_test.go` is tier0 only. Held.
- **Card 5:** target `rig_test.go` comes from card 2 through the derived edge 2→4→5. Order held. D8 grep held.
- **Card 6:** the false comment at `entries_batten_test.go:19-20` is removed. Held.
- **Card 7:** `conformance_test.go` is tier0 only. The comment at `entries_samplersession_test.go:12` is updated in the card. Held.
- **Card 8:** `entries_gate_test.go` is tier0 only. Order after card 6 held.
- **Card 9:** `TestCoverageGuard` checks registry reach, not test presence, so the deletions don't touch it. Held.
- **Card 10:** the header rewrite of `testsupport_test.go` is in the card. Held.
- **Card 11:** the doc of `rerouteStuck` and the file comment of `reroute.go` are rewritten in the card. `shedengine/doc.go:62-67` describes behaviour that stays. `run.go` (899 lines) has room. Held.
- **Card 12:** both new functions have a production caller (`PATTERN-test-only-code`). Held.
- **Card 13:** `goto_test.go` is tier0 only. Held.
- **Card 14:** `run_routing_test.go` is tier0 only; the `Uses` helpers exist in `testsupport_test.go`. Held.
- **Card 15:** no pattern or doc text names the two folded tests. The kept names that `PATTERN-run-fsm.md` cites stay. Held.
- **Card 16:** order after cards 14 and 15 held. D8 held.
- **Card 17:** the header rewrites are in the card. Held.
- **Card 18:** `steprules.go` imports only what the `shedverbs` allowlist admits (errors, `shedengine`), so that is held. `loop.go` stands at 985 lines against the 1000-line cap: **at risk** (finding 1). `shedverbs/doc.go:48` stays true. Held.
- **Card 19:** the doc of `unmarkedExitCause` changes with its new signature in the card. `shedverbs/doc.go:131` stays true. `loopwait.go` (857 lines) has room. Held.
- **Card 20:** `step_test.go` is tier0 only. Held.
- **Card 21:** `loopwait_test.go` is tier0 only. Held.
- **Card 22:** `loop_unix_integration_test.go` is tier1 only. The doc of `runHelperRole` (`loop_integration_test.go:49`) is updated in the card. Held.
- **Card 23:** the comment in `status.go` is named in the card. Held.
- **Card 24:** `fixture_test.go` holds no test, and `newScratchRepo` is called by tier1 tests only. Held.
- **Cards 25–27:** host files are tier0 only; each new function has a production caller. Held.
- **Card 28:** the deletion of `holdsForCommitOrRecord` leaves no other caller or doc mention. The tier0 tables have no named file (finding 3).
- **Card 29:** `discussionwrite_test.go`, `dependencyawait_test.go` and `raddlefile_test.go` are tier0 only. Held.
- **Card 30:** the files it writes to are tier1 only. `newScratchRepo` is in place by then through 28→24. Held.
- **Card 31:** order held.
- **Card 32:** `roundfiles_test.go` declares no test, so no tier applies. Held.
- **Cards 33 and 35:** `bouncer.go` is on the ratchet at 2272 lines and may only shrink: **at risk** (finding 2). Ratchet edits are ordered 33→35. Held.
- **Cards 34 and 36:** `bouncerdecision.go` (536 lines) has room. Held.
- **Card 37:** `bouncer_clear_test.go` and `multillm_test.go` are tier0 only. Held.
- **Cards 38 and 39:** order held.
- **Repo-wide:** names of deleted tests outside the six packages appear only under `docs/benchmarks` and `docs/research`, which the scope leaves as they are. Held.

**Findings**

1. **MEDIUM**, class design, at `_lym/plan/18-shedverbs-step-rules.md` (`internal/shedverbs#stepUntilStop`).
   - Card 18 turns `stepUntilStop` into an ask-and-act loop. `loop.go` is at 985 lines, against the 1000-line cap of `PATTERN-file-length`, and the card states no line budget for it.
   - The guard `cmd/lym/filelength_test.go` is outside card 18's card-gate scope, so a breach shows only at the batch or landing gate.
   - Evidence: `wc -l internal/shedverbs/loop.go` is 985; `pattern/PATTERN-file-length.md` ("holds at most 1000 lines"); `cmd/lym/filelength_test.go:72-90`.
   - Fix: the card states that `loop.go` ends at or under 1000 lines, and names what leaves the file to pay for the loop.

2. **MEDIUM**, class design, at cards 3, 33 and 35 (`cmd/lym#fileLengthRatchet`).
   - `drive.go` (1035) and `bouncer.go` (2272) are ratchet-listed and may not grow past their entries.
   - Card 3 replaces a three-line `else if` comparison (`drive.go`, in `facts` at about lines 778–784) with a `wakeFacts` literal and a call, and still says the file "shrinks". That is unlikely, and no line count backs it.
   - Card 35 stages `settledEntry`, five reads each with an error return, as an ask loop. It counts on moving about 8 doc lines to offset the loop.
   - A grown file fails `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` ("past its ratchet entry", `filelength_test.go:83`). A file that ends at the same length leaves the cards' "lowered" claim false.
   - Fix: each card names the lines it moves out of the ratchet-listed file to more than cover what the loop adds. When none can, the comparison stays inline, as D2 allows for a rule that cannot be staged.

3. **LOW**, class consistency, at `_lym/plan/28-loomshed-redfirst-rules.md` (`TestDecideRedFirstExempt`, `TestDecideRedFirstRun`).
   - The two tier0 tables name no host file. The red-first tests' own file, `redfirstgate_test.go`, is tier1 only (Require at lines 19, 311 and 350), and card 30 keeps a tier1 test there.
   - `PATTERN-test-speed.md:29` says "The functions of one test file name one tier".
   - Fix: name a tier0 file for both tables, such as a new `internal/loomshed/redfirstrules_test.go`.

**Tool calls**
1. Grep of the six `doc.go` files, `pattern/`, `PATTERN*.md`, `cmd/lym` and `docs` for the moved symbols and deleted test names: the manifest held no doc-text search.
2. Grep of the whole repository for references to the deleted tests, plus the package line of each host file: needed for outside references and host packages.
3. The lines naming deleted tests, and the `doc.go` mentions of the moved rules: needed to judge whether a card covers each one.
4. The tier-file rule in `PATTERN-test-speed`, plus where each `Uses` helper is defined: the manifest lacked both.
5. The count of tier requirements in each host test file: the manifest lacked the files' tiers.
6. The head of `shedrecipe/coverage_guard_test.go`: to see whether it requires per-entry tests.

No throwaway repository was created.
