```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the fix round's change set.

**Unchecked findings:**
- F7: I did not rerun the `Run`-call recount.
- F8: I did not rerun the dependency search across cards.

F1, F4/F5 and F9 to F11 needed no new search beyond what the fixer's own reads show, or are covered by the searches below.

**Findings:**

1. **MEDIUM**: `01-gatecli-rig.md`, the added Move lines and the "So do the seeders, config writers and rig methods the other farm files declare" paragraph. The set of seeders outside the rig is still incomplete.
   - `peerLink.writeHoldingFixture` (`farmpeerlink_integration_linux_test.go:191-224`) is a module seeder and a gate config writer. It writes `hold/hold_test.go` into the hub through `rig.write`, then declares `tier1` through `rig.declareTier`.
   - It is neither moved nor given a reason to stay, against D3's "no other test file declares a hub seeder, config writer or step runner". That file also keeps `peerLink.setPolicy` (line 246, writes the server policy) and `peerLink.approve` (line 82, writes the sender's record), with no stated reason either.
   - The paragraph's "So do the seeders, config writers and rig methods the other farm files declare" therefore claims more than the Move list holds.
   - `writeSenderRecord` (`farm_test.go:672`) and `writeFarmMachineRecord` (`farmthrottle_test.go:22`) write machine records, not hub or gate config. I don't count them.

**Sets I reran that are complete:**
- F2: of the files card 8 moves steps from, only `exitcode_integration_test.go` and `strayfiles_integration_test.go` carry `//go:build`.
- F11: `farmlink_integration_linux_test.go` declares only the three constants, `requireSubordinateIDs` and the deleted test, so card 10's Move group covers it.
- F11: `farmpeerlink_integration_linux_test.go` has five `t.Run` subtests, which matches "four of its five".
- D8: the only comments naming removed tests are each test's own doc comment and the `//testtiming:keep` line at `landings_test.go:576`, which card 13 updates.

No throwaway repositories created.

Tool calls (4 of 6):
1. Grep of helper declarations across `gatecli` test files: the context held only the helpers the review named.
2. Grep of `farmlink` declarations, peer-link `Run` calls and `//go:build` lines: the context showed only part of each file and only some files' constraints.
3. Grep for names of removed tests in `internal`, `pattern`, `cmd` and `PATTERN.md`: the fixer's search output did not show comment sites across these.
4. Read of `farmpeerlink_integration_linux_test.go:188-257`: the context stopped at line 135, and I needed to see what `writeHoldingFixture` does.
