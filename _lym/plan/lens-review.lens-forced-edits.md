```yaml
lens: forced-edits
outcome: reported
```

Scope: the forced-edits lens over the 20-card plan. I checked callers, docs, registrations, package clauses and glyphs. Every glyph I resolved was found, and each `Create` handle's package matches the target file's package clause.

**Findings**

1. **MEDIUM**, card 13 (D5 claudeengine `tier1` table). The card moves `requireProcessGone` and `pluginHookDeadline` into `hookcmd_integration_test.go`, but that file has no `//go:build !windows` line, so a Windows build of the test package fails.
   - `requireProcessGone` calls `syscall.Kill` and uses `syscall.ESRCH`, and neither exists on Windows. The file it comes from is `!windows` only.
   - Skipping those rows on Windows, as the card plans, fixes the test run but not the compile.
   - Fix: put the two helpers and the plugin-hook rows' builder in a `!windows` or `_unix_test.go` support file, or keep that part of the table in a `!windows` file.
   - Evidence: `internal/shuttleengine/claudeengine/pluginhook_integration_test.go:1` (`//go:build !windows`), `:14` (`"syscall"`), `:93-104` (`requireProcessGone` with `syscall.Kill(pid, 0)`); `internal/shuttleengine/claudeengine/hookcmd_integration_test.go:6` (package clause, no build line above it).

2. **LOW**, cards 1 and 15 against cards 9 and 20 (D8). Moving the fakes and helpers makes the inventory's file citations wrong, but the cut cards only update text that names a *removed* test, helper or fixture. So a type that is moved and kept stays cited at its old file.
   - Card 1 moves fakes into `fakes_test.go`. Rows of `docs/research/no-fake-other-modules/shuttle-reed.md` cite their old homes: `:73` (`skillReed`, `relaunchReed`, `reactingReed`, `swallowingReed`, `stopReed`, cited with `startup_test.go`, `run_test.go`, `attach_test.go`) and `:74` (`switchFakeEngine`, `dispatchEngine`, `limitWaitEngine`, `waitingEngine` and others, with files at `:75`).
   - Card 15 moves `fakeUserSetupSource` from `usersetup_test.go` into `fixture_test.go`, and row `:110` cites it under `usersetup_test.go`.
   - Fix: widen step 6 of cards 9 and 20 to "a removed or moved test, helper, fake type or fixture", or list `shuttle-reed.md` under Edit on cards 1 and 15.

3. **LOW**, card 4 (D2 usage-limit, no change of behaviour). `limitAsksSwitch` requires that no pause covers the run, but `Run.switchAtLoadLimit` does not read `run.covered` today. If the load-turn caller fills `covered` from `run.covered`, a covered load turn stops reaching the switch.
   - The card says each caller fills the facts "in the order it reads them today" without saying the load-turn caller leaves `covered` false.
   - Fix: state that `switchAtLoadLimit` fills `covered` as false, or give it a fact set without that field.
   - Evidence: `internal/shuttleengine/accountrelaunch.go:57-76` (no `covered` check) against `:156` (`!ok || run.covered || !run.usageLimited(held)`).

4. **LOW**, card 3 (ratchet). The card asserts `wait.go` shrinks and its ratchet entry is lowered, but swapping `expiredTurnEnd`'s branches for a switch on a returned choice may not shorten the file. The ratchet fails on a listed file that grows, and fails too on an entry left above a file that shrank.
   - The two cases each need a different edit, and the card names only the lowering.
   - Fix: say that the extraction must not grow `wait.go`, and that the entry is lowered only if the file shrinks.
   - Evidence: `internal/shuttleengine/wait.go:1267-1297`; `cmd/lym#fileLengthRatchet` (`"internal/shuttleengine/wait.go": 2153`).

5. **LOW**, card 1 (Edit list). The card lists `internal/shuttleengine#newFixture`, `#fakeReed` and `#fakeEngine` under Edit, but its Intent changes none of them. It only moves other types beside them and defers folding fields to card 9.
   - Fix: move those three to Uses on card 1, or have card 9 list them under Edit, since card 9 is where the fields change.

**Tool calls**
- `lym quarry resolve` on the card glyphs my context had not resolved (flow entry points, rig helpers, codex helpers), to confirm each spelling.
- A second resolve pass printed per glyph, plus the head and build lines of the claudeengine hook test files, `requireProcessGone`'s body, and a repo search for references to the deleted hook test files. The first pass's output was unreadable, and the build tags and outside references were not in my context.
- A grep of the three `doc.go` files for the moved rules and deleted files, of `//lym:seam` markers, and of `completionsignal_enforcement_test.go`'s audited entries, to find doc or registration edits the cards force.
- A grep of root `doc.go` for file indexes and gate wording, to check whether a new production file needs a doc entry.
- A repo search for the test names cards 13 and 19 delete, outside the reports D8 exempts. It found none.
- A check of the package clauses and build lines of the files cards 12, 13 and 19 write into, and a search for a Windows cross-compile, to confirm finding 1.
