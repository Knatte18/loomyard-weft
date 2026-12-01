---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "The proposed example, the prime worktree as a third checkout pull's owed-tips read opens, is false: primeAheadByOwedTips opens gitrepo.New on the pull's own code location and reads only when that location is the prime (internal/fabricengine/pull.go:878-886). The bullet names a second handle on the code checkout instead."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
  - id: F16
    disposition: fixed
---

# Round 1 fixer-report — discussion

Every finding's premise held against the code read: `destroy.go`'s six split sites, `hook.go:59-63`, go-git v5.19.1's `Repository.Config` against `ConfigScoped`, `destroy.go:120-133`'s token types, `Mutations` in `mutation.go`, the destructive guard's banned tokens, `originreconcile.go:535`, `pull.go:665`'s reanchor, `gitrepoPinnedRunBoundMethods`, and the parser files' line counts.

## Changes

All changes are in `_lym/discussion/decision-record.md` unless named otherwise.

- F1: D4's first bullet now says no engine file parses git output, and only `destroy.go` and `housekeeping.go` run git through `gitexec`; each read either file parses today moves to a `gitrepo` typed read. The D4 criterion matches. The PATTERN line holds as written. The Constraints line no longer speaks of D4's exceptions.
- F2: D2 splits config reads from the ref reads. Only the repository-local `remote.*` and `branch.*` keys are read in-process, with the go-git v5.19.1 pin. The hooks path stays a git read through a new `gitrepo` typed read. D1's pull paragraph drops the hooks path, because pull reads none: only `add.go` and `cloneflow.go` call `InstallPostCheckoutHook`. The Constraint drops "existing". D7's add item gains a `core.hooksPath` case. After the self-check, that case sets the key in global config.
- F3: The Notes gain an estimate of 1k to 1.5k lines of client-package growth, sized from the parser files. `refscanner.go` is excluded because it scans command text. The engine target is 17,500 in the table, the criterion and ledger Q2, so 17,500 + 20,101 + 0.6k + 1.5k is about 39,700. The Open risk now covers both targets and says a short landing fails its criterion and the report states the gap.
- F4: D1's process row, its paragraph and the D1 and D2 criteria name the attribution: one trace2 directory per verb call, and a detached child's processes count toward the call that started it.
- F5: Actions no longer carry tokens. A new engine-private token store beside the mutation record is keyed by creation. D3's Rationale names the store.
- F6: Every destructive runner, a hard reset included, lives in `destroy.go`. D4 limits `ResetHard` on a `gitrepo` handle to `destroy.go`, and the criterion checks it whatever the receiver's name.
- F7: D7's lock bullet names the locks with an exported holder and orders each test through holder, lock-wait hook, write, release. Two new criteria cover the per-lock tests and the unsupplied-seam test.
- F8: The D8, D9 criterion allows the guard allowlist and pinned-method updates in `cmd/lym`. A new Constraint makes each spawning `gitrepo` read join `gitrepoPinnedRunBoundMethods`.
- F9: A read moved into `gitrepo` removes only a temporary directory it created itself through `internal/lymtemp`.
- F10: The reader also serves lock-callback handles and further handles a read opens on a checkout. This is fixed differently; the reason is in the frontmatter.
- F11: The Auto-mode reason and `support-log.md`'s rejected alternative now give the real reason, a margin below 40,442.
- F12: D10 reads "once a phase unless the rule asks it again", and the PATTERN-fabric-core line reads "once a phase unless reread". The PATTERN text uses the short form so the rule text stays within the 280-character cap, after the gate found the first wording at 301 characters. The line now reads "one runner per action kind, under the verb's locks, broad flow tests only", 273 characters in all.
- F13: The unpinned status rationale is dropped from D4, and `support-log.md`'s rejected alternative no longer claims a cost.
- F14: The ref-storage fallback Constraint covers every in-process ref read of D2's reader.
- F15: The Auto-mode bullet names D1, D4, D7, D8, D9 and D10 as Q1 to Q8's picks.
- F16: The reanchor commit moves to the records side, and the total stays 10.

No test was added or changed: the target is a decision record, so the red-check rule does not apply.

## Self-check

- fix-consistency, MEDIUM, lock tests now cover only locks with an exported holder while D7's Rationale, the support log's rejected alternative and ledger Q5 still say every lock: fixed. All three name locks with an exported holder, and D7 states that the other locks get flow tests only.
- fix-consistency, MEDIUM, the lock-wait hook contradicts "drives only the exported API": fixed. D7 and D1 name the hook as the one test seam, present on the before side.
- fix-consistency, LOW, Constraints still say "D4's exceptions": fixed.
- fix-consistency, LOW, D3's Rationale does not name the token store: fixed. The support log's round-history line about tokens stays, since it records the earlier round.
- fix-claims, MEDIUM, the prime-worktree example is false: fixed differently from F10, as the frontmatter says.
- fix-claims, fix-way-forward and fix-proposal (merged), MEDIUM, no lock-wait hook covers the pair push lock or the remote-refs lock: fixed. D7 says the hook fires today for the weft write lock and the board's push lock, and the card that adds D7's tests extends it to both missing locks before the before side is measured.
- fix-proposal, MEDIUM, per-call trace2 directories force serial tests against the 40 s `tier1` target: fixed. The count comes from a separate counting run that runs one test at a time, apart from the timed run.
- fix-proposal, MEDIUM, the Open risk names dead helpers as the source of the missing lines, but the estimate already counts them: fixed. The risk now states the 0.6k to 2.6k gap has no source named yet and that the plan names the cuts. The bar stays where F3 asked for it. A next round may raise keeping a bar the estimates do not reach as a `decision`.
- fix-proposal, LOW, a repository-local `core.hooksPath` case does not pin the global layer: fixed. The case sets the key in global config through `GIT_CONFIG_GLOBAL` in a non-parallel test.
- fix-way-forward, LOW, nothing says how a test knows a detached child exited: fixed. The counting run waits until every process in the call's trace2 directory has written its exit event.

## Disputed

None.

## Deferred

None.

## Rulings

None.
