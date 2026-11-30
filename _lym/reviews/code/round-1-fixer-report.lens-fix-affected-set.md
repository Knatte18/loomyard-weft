```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens, rerunning each set-premised finding's search to check the fix covers every member.

Findings left unchecked: none of the set-premised ones (F1, F2, F3, F4, F6). F5 has a single member and no set to search.

**1. LOW: `internal/loomcli/reviewstatus_test.go`, new `TestReviewWaitingFor_ParentLockWaitAheadOfPushLockWait` (F4)**
- The new link's place ahead of the verify is still unpinned.
- F4's issue names the order "parent lock, then push lock, then verify" as held by no test.
- The new test writes only the push and parent records, with no verify marker. It pins "push reachable" and "parent ahead of push", but not "push ahead of verify".
- If `reviewstatus.go:232-234` were rewired so the verify wraps `pushLock` (parent lock → verify → push lock → shuttle), both assertions would still pass.
- `reviewstatus_test.go` is the only test that calls `reviewWaitingFor` with a real location. `TestPushLockWaiting` uses a stub `next`.
- The review's proposed `fix` omits this member too.

**2. LOW: `_lym/landing/summary.md`, the rewritten design-decision bullet (F2), against `contracts/specs/loom-status-spec.md` around line 184**
- The summary now correctly says `lym loom status` reports a live driver's wait under `waiting`, which happens while the run is failed (`arm.go:737-763`).
- The spec's `## The waiting key` section says "The key is absent when none of the waits applies, or when the run is in any state other than `running`".
- A grep of the spec for the driver's network wait finds no mention of this second source of `waiting`.
- The spec text predates this round and the fix did not touch it, so this is marginal under the rubric.

Other sets:
- **F1:** all three record cases (live driver, gone driver, unreadable record) have rows.
- **F3:** no other tracked file or the summary still quotes the four-and-a-half-minute figure. Commit message 002b333a6 is left as the review directed.
- **F6:** `loom-status-spec.md:188` is the only list of the note's sources that omitted the push lock record. The `reviewstatus.go` header and doc comment already name it.

Tool calls (4 of 6):
- `git grep` for the old duration figure: my context showed only the summary and the changed files, not the rest of the repository.
- `git grep` for note-source lists naming the parent lock wait record: sibling lists outside the files read were unknown.
- `git grep` for drive-wait readers and "checklist only" claims: needed to find twins of the F2 statement.
- `grep` of the status spec for driver/network text, and of `internal/loomcli` for `reviewWaitingFor(` callers: only a slice of the spec was in context, and the test callers had not been listed.
