---
verdict: BLOCKING
findings:
  - id: F7
    severity: BLOCKING
    class: consistency
    location: go.mod:8
    summary: "F1's fix (the tenter v0.6.0 bump and the dropped git-objects, git-refs and git-logs grants) left the change description _lym/landing/summary.md stating the opposite: its Design decisions bullet says the grant change and the bump are not in this change and the shipped policy keeps those grants, and its Tests section names none of the tests the change now adds"
    fix: "In _lym/landing/summary.md (the broken site; go.mod:8 and internal/tenting/agentpolicy/grants.yaml#git-common-dir are the changed lines that made it stale): replace the Design decisions bullet that opens **The agent policy's grant change and the tenter bump are not in this change yet.** with one stating that internal/tenting/agentpolicy/grants.yaml drops the git-objects, git-refs and git-logs grants, so the code store is read-only inside a linked worktree's tent while the worktree's own admin dir stays writable, that go.mod moves github.com/Knatte18/tenter from v0.5.1 to v0.6.0, whose cli/testdata/lym-agent/grants.yaml holds the same policy, and that a hub running tented sessions refuses every tented start until the operator copies the new policy into _tenter/ and runs lym tenter approve from a host shell. In ## What changes add a paragraph naming the grants change and the tenter bump. In ## Tests add TestAgentPolicy_GrantsNoWriteOnTheCodeStore in internal/tenting/agentpolicy_test.go, TestAgentPolicy_ATaskSessionWritesItsIndexAndNoRefOfTheCodeStore in internal/tenting/agentpolicy_hub_linux_test.go, TestConfinement_OutdatedAgentPolicyWayForward in internal/tenting/tenting_test.go, and the TestTentReach row ALaunchInThePrimeThatTenterRefusesNamesThePrime. Keep the ## Merge danger lines in the format lym loom validate-description checks (Door one-way or two-way alone, Blast radius one word alone)."
  - id: F8
    carries: F4
    severity: LOW
    class: consistency
    location: internal/shuttleengine/tenterreach_test.go#TestTentReach
    summary: The arbiter's ruling on F4 asks for the comment of the row ALaunchThatCanWriteTheCodeStoresRefsWithoutLandlockStarts to say it pins only the lift of D9's probes, not a start a real host without Landlock makes; the row still has no such comment
    fix: "In internal/shuttleengine/tenterreach_test.go, TestTentReach, put a comment on its own line above the row ALaunchThatCanWriteTheCodeStoresRefsWithoutLandlockStarts saying that its fake report lists only the code store's refs as writable, so the row pins only that D9's git-write probes stand down without landlock; a real host without Landlock reports lym's per-user state directory writable too, and that guard still refuses the start. Put the same comment, worded for the prime refusal, above the row AReplayInThePrimeWithoutLandlockStarts, whose fake report likewise lists nothing writable. No assertion changes."
prior:
  - id: F1
    status: resolved
    answer: "Main (7629bfb84) is merged in by 5cd756874, whose --remerge-diff is empty; go.mod and go.sum require tenter v0.6.0; grants.yaml drops git-objects, git-refs and git-logs, git-shim-dir is [read, exec], and the header and the comment above git-common-dir are rewritten. The shipped policy matches v0.6.0's cli/testdata/lym-agent/grants.yaml outside comments, and lym gate test ./internal/tenting ./internal/shuttleengine --tier 0,1 passed, the two Landlock-driven tests run locally."
  - id: F2
    status: resolved
    answer: The Held by line of The grants in pattern/PATTERN-tent-git-writes.md names TestAgentPolicy_GrantsNoWriteOnTheCodeStore, TestAgentPolicy_MatchesTenterLymAgentTestData and TestAgentPolicy_ATaskSessionWritesItsIndexAndNoRefOfTheCodeStore with their files.
  - id: F3
    status: resolved
    answer: checkStart now returns the prime refusal, wrapping tenter's error, whenever the check start fails for a guard with primeGitDir set, and the TestTentReach row ALaunchInThePrimeThatTenterRefusesNamesThePrime pins it with an ErrRefused check.
  - id: F4
    status: open
    answer: The arbiter ruled option (a); the code side needs no change, but the row comment the ruling asks for is not written. Carried as F8.
  - id: F5
    status: resolved
    answer: With an empty ConfigDir, OutdatedAgentPolicyWayForward names only the grants.yaml tenter finds from the start's worktree and the approval in that worktree; TestConfinement_OutdatedAgentPolicyWayForward has the row.
  - id: F6
    status: withdrawn
    answer: Rebuttal accepted. Both production callers of NewDetachedRunner (internal/burlercli/wiring.go:216, internal/webstercli/wiring.go:347) take WorktreeRoot from standalonegeom.ReedGeometry, whose target comes from RepositoryRootOf (internal/cliwire/standalone.go:201), which lifts a subdirectory to the repository root below any GIT_CEILING_DIRECTORIES entry.
---

### [BLOCKING] The change description says the grant change and the tenter bump are not in this change

**Location:** `go.mod:8` (broken site `_lym/landing/summary.md`, Design decisions and Tests)

**Issue:** Round 1's F1 fix landed D8: the merge of main, the bump to tenter v0.6.0 and the removal of the three code-store write grants.
The change description was not updated and still says, under Design decisions, that the agent policy's grant change and the tenter bump are not in this change yet, and that until then the shipped policy keeps those grants and the new probes refuse a tent under it in a linked worktree.
The diff contradicts each claim: the shipped policy no longer writes the code store, and a linked worktree under it passes the probes.
The description also leaves out what an operator of a tented hub has to do after the landing, copying the new policy into `_tenter/` and approving it, which is the change's main operational effect.
Its Tests section lists only `TestTentReach` rows and leaves out the tier-1 policy test, the tenter-driven ref-write test, the way-forward test and the new prime row.

### [LOW] The row comment the F4 ruling asks for is missing

**Location:** `internal/shuttleengine/tenterreach_test.go#TestTentReach`

**Issue:** Ruling `arbiter-r1-849c26` accepts option (a) for F4 and has the fixer reword the comment of the row `ALaunchThatCanWriteTheCodeStoresRefsWithoutLandlockStarts`.
The row has no comment.
The test's doc comment still reads as if a start without landlock goes on, though the fake report leaves out lym's per-user state directory, which a real host without Landlock reports writable and which still refuses the start.
`AReplayInThePrimeWithoutLandlockStarts` has the same gap.

## Checked against the focus

- `grants.yaml`: no grant writes at or under `${git_common_dir}/objects`, `refs` or `logs`, and the code store's common dir is not under `${bolt}` or any other write grant on this hub (`loomyard/.git` beside `_bolt`).
  `git-shim-dir` is `[read, exec]`.
  The header and the comment above `git-common-dir` describe the code store as read-only and the records store as writable, and the `read_only` comment on `packed-refs` now refers to the `git-dir` grant.
- go.mod/go.sum: tenter v0.6.0 sits on top of the merge `5cd756874`, whose `git show --remerge-diff` shows no conflict resolution.
  The shipped policy and v0.6.0's `cli/testdata/lym-agent/grants.yaml` are the same outside comments.
- The tier-1 tests exist, and lym gate test at tiers 0 and 1 passed them.
  The farm skipped the two Landlock tests, and they ran on this machine.
  The Held by line of The grants names them.
- With the shipped grants, the probes of a linked worktree (`objects`, `refs`, `logs` of its common dir, the shim root and the host git root) find nothing writable, so a tented launch, revival or code run there starts.
  The statements in `PATTERN-tent-git-writes`, `PATTERN-strand-broker`, `internal/shuttleengine/doc.go` and the outdated-policy refusal hold.
- `checkStart` in the prime: a failed check start of any kind now returns the prime refusal, with tenter's error wrapped.
- Without Landlock: a real report lists `userStateDir`, the shim root and the host git root.
  The latter two are lifted, and `userStateDir` refuses through the generic message, which the ruling accepts.
  The test comments are F8.
- `OutdatedAgentPolicyWayForward` with an empty ConfigDir names only the grants file tenter finds from the start's worktree and the approval there, both of which exist for that start.
- `tentGuards` and a worktree root below its checkout: not reachable, see F6's withdrawal.
