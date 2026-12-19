```yaml
lens: existing-paths
outcome: reported
```

Lens: existing-paths. I traced the code each decision's changes run into, to see whether the record survives it.

**Findings**

1. **MEDIUM — D6, D3 and D5 against Constraints' "No PATTERN entry changes": PATTERN background files name the very tests the cut deletes, renames or merges as their holders, and the record never mentions them.**
   - `pattern/PATTERN-agent-addressing.md` says its rule is "Held by `TestDaemon_TentedSenderMail`, `TestStore_TentedSenderMail`, `TestDaemon_CrossHubTentedMail` and `TestStore_TentedMachineMail` in `internal/creelengine/tenting_test.go`". These are the `Tented*` tests the explore called "the likeliest duplicates". D3 moves their rule into a pure function, and D6 deletes the cases.
   - `pattern/PATTERN-tent-exits.md` names `TestStore_TentedSlackBudget` (tenting, also a D3 family). It also names `TestIntakeImport_UnclosedIssueReportsShortResultAndClosePayload` in `internal/boardcli/intake_test.go`, which D5 folds into "one table-driven verb flow".
   - `pattern/PATTERN-strand-broker.md` names `TestDaemon_Lifecycle` in `internal/creelengine/server_test.go`.
   - No guard checks these citations. My grep of `cmd/lym` tests for "Held by" found none, so a deleted holder leaves the background claiming a test that no longer exists, and no gate notices.
   - Fix: add a decision that a test a PATTERN background names as a holder either keeps its name, or has its background line repointed to the row or flow that now holds the rule, in the same change. Background files are not PATTERN entry lines, so this needs no `## PATTERN changes` bullet.

2. **MEDIUM — D5 and D6 on `TestSmokeTentedCallerReachesTheHostOnlyThroughTheBroker`: "keeps one call per broker step" can drop behaviours two PATTERN backgrounds say this test holds.**
   - `pattern/PATTERN-strand-broker.md` says the test "holds the whole split". That covers the tented caller's start, join, list, end and relaunch through the broker, another strand's pane and records staying out of reach, a tented `post --parent` reading no reed, and sandbox board and records reads, including "a direct read of that hub from the tent fails".
   - `pattern/PATTERN-tent-git-writes.md` names its step functions, `checkGatedKindsRunOnTheHost` and `checkGitReachesTheHostThroughTheShim`, as holding the two gated kinds and a tented session's git.
   - Cutting each step to one call can remove the refusal halves, such as an out-of-reach pane or a failed direct read. Those are security bounds of the tent, and the backgrounds would still say they are held.
   - Fix: D5 should say the cut keeps every behaviour these two backgrounds list for the test and keeps the step function names, or updates the backgrounds to match.

3. **LOW — D5 on `TestCreelCLI` "over one hub the test builds once": the record says nothing about the daemon and journal state that the subtests' rigs keep apart today.**
   - Today `internal/creelcli/cli_test.go` calls `newRig(t)` 40 times. Each subtest gets its own daemon, socket and journal, not just its own hub, and several subtests set a strand or tent environment with `t.Setenv`.
   - Some assertions are position-sensitive, such as `wantHeader` with `#%d` from `first`. If the whole rig is shared, a step reads ids and journal lines that earlier steps left behind.
   - Fix: state that only the hub copy is shared, and each step keeps its own daemon, socket and journal dir. Or state that steps run in order, without `t.Parallel`, over one daemon, with assertions that do not depend on earlier steps.

4. **LOW — D7 and the `boardtest` scope: `scankit.RequireFixtureBuilderCap` scans the package directory shallowly (`Shallow: true`), so the `internal/boardengine` cap does not count `internal/boardengine/boardtest`.**
   - The record puts `boardtest` under `internal/boardengine` and merges `boardtest`'s `TestSync` into the engine flow.
   - The cap still leaves `boardtest` free to grow hub steps again. The bound is accepted only because `boardtest` keeps no git test after the merge.
   - Fix: say so in D7, or cap `boardtest` too.

**Paths traced**

- **D1/D2, exported API unchanged:** `internal/slackcli` and the other importers use only exported members, and `export_test.go` is package-local. Survives.
- **D2, moved refusals keep their words:** no other path rewrites them. Survives.
- **D4, rigs using standing fakes:** `creelfake` and the other kits stay unchanged per Scope, and orchcli and dobbyengine users are unaffected. Survives.
- **D5/D6, creelengine `Tented*` tests:** cited in PATTERN-agent-addressing and PATTERN-tent-exits backgrounds. Breaks (finding 1).
- **D5, boardcli intake fold:** `TestIntakeImport_Unclosed…` is cited in PATTERN-tent-exits. Breaks (finding 1).
- **D5, broker smoke cut:** PATTERN-strand-broker and PATTERN-tent-git-writes backgrounds list what it holds. Breaks unless every listed behaviour is kept (finding 2).
- **D5, `TestCreelCLI` shared hub:** today every subtest gets a fresh rig and its own `t.Setenv`. Survives only if the daemon and journal stay per step (finding 3).
- **D6, `TestScheduler_HookWake` and `TestSync`:** named in `docs/benchmarks/gate-test-xdr.md` and `docs/benchmarks/test-suite-timing.md`. These are measurement reports, so they survive under the record's own assumption.
- **D6, `TestReconcileOrigin_*` and `TestPush_BoardReplay`:** named in `docs/research/test-git-call-sources.md`, a dated study. Survives.
- **D7, cap scan scope:** shallow, so `boardtest` is not counted (finding 4).
- **D8, figures from `lym gate report` `package_costs`:** this reads the newest record per tier, which the run's own gate runs refresh. Survives.

**Tool calls**

1. Grep of `pattern/`, `docs/` and `cmd/` for the test names the cut targets: my context did not have where those tests are cited.
2. Read of the PATTERN-tent-git-writes and PATTERN-strand-broker "End to end" sections, and of the scankit walk options: I needed what the broker test is said to hold and the cap's scan depth.
3. Grep of `pattern/`, `contracts/` and `doc.go` files for backticked test names in the five packages: to find every background citing a holder test.
4. Grep for a "Held by" guard, plus a read of the PATTERN-agent-addressing holder lines: to learn whether any guard checks the citations and which tests are named.
5. Grep of `internal/creelcli/cli_test.go` for `newRig`, `Setenv` and config writes: to see what state each subtest's rig keeps apart today.
