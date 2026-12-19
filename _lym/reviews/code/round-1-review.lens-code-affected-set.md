```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find every member of the affected set and check it is still right.

**Per change, the set found and whether it is covered**

1. **The hold becomes bounded** (`holdsPassesForReexec`, `reexecHoldBound`, the `tick` call at `internal/dobbyengine/loop.go:881`):
   - Readers of `passesHeld`: `spawn` (`passes.go:561-572`), `startReady` (`starts.go:158,164`) and `resumeParkedRuns` (`parked.go:117-118`). Their comments say "while a replaced binary holds the passes", which stays true under a bounded hold. Covered.
   - `heldExits` cleanup (`passes.go:304,334-336`) and `triggerFor` (`passes.go:540`): unchanged and still correct. Covered.
   - The `reexecFailed` writer (`loop.go:827`): still read, now inside `holdsPassesForReexec`. Covered.
   - Wiring: `BinaryReplaced` and `CheckBinary` at `internal/beamcli/dobbydeps.go:456-458` and `holdReexec` at `dobbydeps.go:982-991`. No signature changed. The `holdReexec` doc ("keeps a re-exec from cutting what holds guards") stays true. Covered.
   - `selfexec.Replaced` and `changedTwice`: unchanged. Covered.
   - Comments in the package that describe the hold: doc.go:49-50, `Deps.BinaryReplaced` at loop.go:96-98, the `tick` doc at loop.go:876 and the field comments at loop.go:679-681. All updated or still accurate. Covered.
   - The rest of the package's re-exec comments (archivetagexpiry.go:85, cachetrim.go:63, boltsquash.go:101, doc.go:681/698/714) speak only of the binary check waiting for work in flight. They are unaffected. Covered.
   - Docs: `docs/hub-view.md:33` and `pattern/PATTERN-daemon-wakeups.md:223` are about the hub view server, and `docs/overview.md:428` describes selfexec. None describes the dobby's pass hold. Nothing is stale.
2. **New log lines** (hold start, lift at the bound):
   - No test, doc or stencil asserts or quotes either line; a grep of the tests and docs found none. The start line's own wording is wrong under the new behaviour, which is finding 1 below.
3. **The `doc.go` reflow** to keep the file at the length cap:
   - `PATTERN-file-length` allows at most 1000 lines. `doc.go` is now exactly 1000 and `loop.go` 994. Covered.
   - The reflowed bullet (doc.go:501) keeps its meaning.
4. **New test case** (`passes_test.go:739-760`):
   - It uses the existing `newPassHarness`, whose `tick` advances the clock 10s. That makes the "4m10s" and "5m20s" in its messages correct. No fixture changed. Covered.
5. **Repository rules and commits:**
   - The directive declares no PATTERN changes, and the diff does not touch `PATTERN.md` or `pattern/`. Nothing is owed.
   - Neither commit (0d8934617, 3dfe57afa) has a trailer, so there is no `Pattern-Departure:` to judge. The first commit's message agrees with the code.

**Findings**

1. **LOW, consistency** — `internal/dobbyengine/reexechold.go:28`. The hold-start log line still reads "a replaced lym binary holds every pass until the re-exec". After this diff the hold lifts at `reexecHoldBound` without a re-exec. It is the one statement in the affected set that still describes the hold as lasting until the re-exec, and the log is what an operator reads to measure the hold.
   - Evidence: `reexechold.go:28` against the lift at `reexechold.go:30-33` and the updated wording at `loop.go:876` and `doc.go:49-50`.

No other member of the affected set is left wrong. I created no throwaway repositories.

Tool calls:
- A grep of `internal/dobbyengine`, `internal/beamcli`, `docs` and `pattern` for re-exec and hold wording. The manifest had only a narrow grep and lacked the full set of comments and docs that mention the hold.
- A grep of the `.md` and `.go` files across the repo for the hold's phrases, and of the tests for the new log strings. This checked for docs, stencils or tests that assert the hold or its log lines, which the manifest had not covered.
