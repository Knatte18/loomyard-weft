---
verdict: APPROVED
prior:
  - id: F1
    status: open
    answer: "This round's gate account, rendered after the fixer's guard calls, still names TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet as a changed tier0 test that the latest passing verify call of the writer or of a fix round did not run, so the run the rebuttal cites is not one lym credits. The F3 fix also touches internal/battencli/wire.go and arm.go again, which the ratchet test checks. Kept open at LOW."
  - id: F2
    status: resolved
    answer: "pushOwnerCommit (internal/boardengine/ownerset.go) now starts the board pusher through SpawnSync when pushOwnerAttempt returns an error wrapping context.Canceled or context.DeadlineExceeded, logging a failed start at warn. commitBoardWriteAndPush reaches pushOwnerCommit at registrysetter.go:193, so the registration path is covered too."
  - id: F3
    status: open
    answer: "Ruled by arbiter on 2026-12-19, on finding F3: Narrow the move (option b). The ruling's premise holds: the board entry's Idea asks to set the pass's gate before claimStart for an in-process pass only. HEAD does not do what the ruling asks: arm.go:317 still calls gateNetworkCalls for every pass, and wire.go:954 still lacks the call. Carried as design."
  - id: F4
    status: resolved
    answer: "The change description's Merge danger section now reads **Blast radius:** runs."
  - id: F5
    status: resolved
    answer: "wire_seams_test.go now says the test asserts that a network call waits once gateNetworkCalls has run on the receiver of a pass in a process of its own."
findings:
  - id: F1
    carries: F1
    severity: LOW
    class: consistency
    location: _lym/landing/summary.md:45
    summary: The change description's account of what was not run still omits TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet, which the diff edits and which no passing verify call of the writer or a fix round ran
    fix: "In `## To check by hand` of `_lym/landing/summary.md`, after the `TestPassNetworkGate` bullet, add a bullet saying that `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` in `cmd/lym`, whose ratchet entry for `internal/battencli/wire.go` the diff changes, was not run by a passing verify call here, and that `lym gate test --tier 0 ./cmd/lym -- -run '^(TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet)$'` runs it. If the F3 fix changes the wire.go or arm.go ratchet entries again, name the final values."
  - id: F2
    carries: F3
    severity: LOW
    class: design
    location: internal/battencli/arm.go:317
    summary: "The arbiter's ruling on F3 is not applied: armAt still moves the process gate of a pass in a process of its own ahead of the start's refusals, and wire no longer calls gateNetworkCalls (fix site also internal/battencli/wire.go:954 and _lym/landing/summary.md:25,34)"
    fix: "Apply the ruling, quoted: \"Narrow the move (option b), since the board entry asks for the earlier gate only for an in-process pass. In armAt (internal/battencli/arm.go), call gateNetworkCalls ahead of the start only when c.inProcess != nil. Restore the gateNetworkCalls call at the top of wire (internal/battencli/wire.go) so a pass in a process of its own moves its process gate only once its start is past its refusals, as before the change. Keep both files at or under their file-length ratchet entries, and update the change description's line saying that a pass in a process of its own moves its gate at the earlier point.\" Concretely: (1) In internal/battencli/arm.go:316-317, wrap the call as `if c.inProcess != nil { c.gateNetworkCalls(location, runID) }` and reword the comment above it to say an in-process pass's gate is set ahead of the start's board pull and owner claim. This adds 2 lines; arm.go is 1107 against its ratchet entry of 1107 (cmd/lym/filelength_test.go:28). Verified candidates to give them back: merge the two `if` statements of refuseBattenOwnDriverLLM (arm.go:262-267) into `if driver != shedrun.DriverLLM || BootstrapVerb != \"\" { return nil }`, which saves 3 lines; and merge the two comment lines at arm.go:337-338 into one sentence, which saves 1. (2) In internal/battencli/wire.go, put back at the top of wire, before `c.wireCatchUpSeams(location, slug)` at line 955, the removed comment and call: `// Batten runs in the prime on behalf of one pair, so its network git and GitHub calls wait under that pair's pause entry.` and `c.gateNetworkCalls(location, slug)`. For an in-process pass this sets the same gate again over the same context, which changes nothing. This adds 2 lines; wire.go is 1689 against its ratchet entry of 1689 (cmd/lym/filelength_test.go:29). Verified candidates: rewrite wire's two-line doc comment (wire.go:952-953) as the one line `// wire stores the shedrecipe.Env and shedbuild.ShedPaths the run and status verbs need over the prime location and slug.`, which saves 1; and fold the three comment lines at wire.go:960-962 into two, which saves 1. (3) In _lym/landing/summary.md, change the battencli bullet at line 25 to say armAt sets an in-process pass's gate before the start's owner check while wire still moves a separate process's gate, and replace the Design decisions bullet at lines 34-35 with one saying a pass in a process of its own still moves the process's gate in wire, once its start is past its refusals. Unverified: that the passgate start-claim row (passgate_integration_test.go:254) still fails once the in-process branch is broken; I did not run it."
---

### [LOW] The change description still omits a changed test that no passing verify call ran

**Location:** `_lym/landing/summary.md:45`

**Issue:** The fixer disputed round 1's F1, saying the guard step of its `lym gate test --guards` calls ran the ratchet test.
This round's gate account still lists `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` as a changed tier0 test that the latest passing verify call did not run, so the change description should still name it among what was not run.
The F3 fix changes `wire.go` and `arm.go` again, and the ratchet test checks both files.

### [LOW] The arbiter's ruling on F3 is not applied

**Location:** `internal/battencli/arm.go:317`

**Issue:** The arbiter ruled option (b): the early gate in `armAt` only for an in-process pass, and the call restored at the top of `wire`.
At HEAD, `armAt` still calls `c.gateNetworkCalls(location, runID)` with no `c.inProcess` check, ahead of `refuseAtStart` and `claimStart`.
For a pass in a process of its own, `gateNetworkCalls` calls `pauserecord.SetGateSlug(slug)` (`internal/battencli/inprocess.go:151-153`), so a start refused at `refuseAtStart` or `claimStart` leaves the process gate on the refused slug.
`wire` (`internal/battencli/wire.go:954`) still lacks the call.
The change description's Design decisions bullet still says a pass in a process of its own moves the process's gate at the earlier point.
No round-1 fix commit touched either file for this, and the round's changes file lists neither.
The ruling's premise holds: the board entry's Idea asks to "set the pass's gate before `claimStart` for an in-process pass".
