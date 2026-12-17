```yaml
lens: interactions
outcome: reported
```

Task: the interactions lens, meaning every pair of the record's decisions that act on the same state.

**Pairs checked**

1. D1 × D7 (changes bounded to named files vs the moved choices): **broken**, finding 1.
2. D1 × D6 (same bound vs the approve and seed row tables): **broken**, finding 1.
3. D1 × D5 (same bound vs the moved wiring rules): **at risk**, finding 1. D5 has no clause for users of a moved function.
4. D1 table × the arbiter's F11 entry × the parent's entry on D, E and F: **broken**, finding 2.
5. D1 × D2 (file ownership vs shared registrations): **broken**, finding 3.
6. D1 × D5/D6 over `cmd/lym/filelength_test.go`: held. E runs after D, and F, B and C list no ratcheted file.
7. D1 × D3/D4 over shared fixtures: held. B uses C's `parentFixture`, `atFinalize` and `primeHead`, and C uses B's `githubOrigin`. Dropping a helper that still has users fails the dropping task's own build.
8. D3/D4 × D5 over `landingdeps.go`: held. B and C both leave it to D, and C's `landingparentpush.go` only calls into it.
9. D5 × D7 over the ahead await: held. F owns the real-merge step, and `aheadCheckGotoGuard` and `codeBranchHoldsOwnCommit` stay put.
10. D5 × D7 over `pauseCovered`, `runReconciler`, `newPrePushCheck` and `guardedCommit`: held. These are seams that cross files, not rules either task is told to move.
11. D2 cleanup × D10 tier1 sleep of 0: held. A timer in a select goes uncounted (`internal/testkit/costkit/costkit.go:13-14`), and the only sleep in the cleanup is `smoke_helpers_test.go:448`.
12. D2 cleanup × D7's unchanged tier2 steps: held. The cleanup is registered at the copy, so it runs after the later-registered tmux kill and `reed.Down`. A second registration in `registerHubServerTeardown` does no harm.
13. D2 cleanup × F's pattern over `fixtureprocesses_integration_linux_test.go`: held. D1 states the exception.
14. D2 template fold × D10 baselines: held. A's package count must not rise, and its landing sets the first tier1 baseline.
15. D3 to D7 bars × D10 package target: held. The bars plus the other tests and lint sum to about 11,700, and G closes the gap.
16. D10 tier1 × D10 tier2: held. 10,000 + 2,643 is under 12,700, and 10,000 + 2,681 is under 12,750.
17. D7 × D9: held. A kept step that enters lower today, such as `rescueRunTips` in `pusherfamily_integration_test.go`, has to be re-entered through `pusherVerbDeps`, and the D9 criterion says so.
18. D4 × D9 (`pusherDeps` as the entry): held.
19. D5 × D9 (wiring members): held.
20. D8 × D5/D7: held. No read changes its client.
21. D3/D5 guards × D11 and the PATTERN line: held. D11's background text carries the exception.
22. D10 × `gate-package-rat-followup-6a6f0c`: held. The counters are pinned to the record's base.

**Findings**

1. **BLOCKING, design, `_lym/discussion/decision-record.md#D7`** (also D6, D5 and D1)
   - Summary: D1 says each task B to F "changes only the files D3 to D7 name for it". D6 and D7 order moves that cannot be made inside those files.
   - D7:
     - It moves the skip verdict of `prepush.go`, but that verdict's tier0 rows call `skipsCheck` in `internal/loomcli/prepush_test.go:472`, which no task names.
     - It moves the strand and park choices of `start.go` and `resume.go`. Their users include `start_driver_test.go:51` (`mustUseLLMDriverArm`), `parkwait_test.go:276` and `:398`, `tented.go:143` and `:218`, and `brokerrun.go:386-390`. D7 names none of these files.
   - D6:
     - It moves "the approve and seed row tables" out of "the files they sit in" without naming those files.
     - The verbs' code sits in `discussionrecord.go:38` and `:59`, `sharedbootstrap.go`, `autorunapprove.go:96` and `raddleverbs.go:173`. E's Files list none of them.
   - D6 has a clause admitting users of a moved function "for that use alone". D5 and D7 have none.
   - Effect: a task either breaks D1's bound or leaves the old rule and its rows beside the new core rows. The claim that parallel tasks share no file is also unproven for these files.
   - Fix:
     - Put D6's "for that use alone" clause into D1 for every task.
     - Name `prepush_test.go`, `start_driver_test.go`, `parkwait_test.go`, `resume_test.go`, `gotoresume_test.go`, `tented.go` and `brokerrun.go` in D7.
     - Name the files that hold the approve and seed tables in D6, or drop that move.
     - State that no such file falls to two parallel tasks.

2. **MEDIUM, consistency, `_lym/discussion/decision-record.md#D1`**
   - Summary: three statements of the dependency order disagree.
     - The table gives A `depends_on` "none".
     - The arbiter's entry makes A depend on `autonomy-two-levels` and says "Tasks B to G follow through A and get no further edge".
     - The parent's later entry says D, E and F depend on both autonomy tasks and that "D1's depends_on column says so". It does not.
   - Applying only the parent's entry lets A edit `wiringfamily_autonomy_test.go` (copy call at `:70`) while `autonomy-two-levels` changes the same tests.
   - The second Open risks bullet still asks the parent the question these entries answer. Q7 of the ledger is still open.
   - Fix: apply both entries.
     - A's `depends_on` becomes `autonomy-two-levels`.
     - D, E and F also list `run-machinery-core` and `autonomy-two-levels`.
     - Add the rationale sentence, delete the risk bullet and mark Q7 answered.
   - This is the unfinished part of prior finding F11.

3. **LOW, design, `_lym/discussion/decision-record.md#D2`**
   - Summary: D2 lets "a family that needs an extra pair or record" add it "to the shared shape's registration". After A, the registrations every family shares sit in A's helper files, such as `runshub_helper_test.go:28` and `smoke_helpers_test.go:159`. D1 bars B to F from changing those, and B, C, D and F run in parallel. Two families using this permission would edit one file at once.
   - Fix: say that only A, and G at the end, changes a shared registration, and that B to F add to their copy alone.

**Tool calls (2)**

- A grep for the approve and seed functions in `internal/loomcli`. My context showed no location for the tables D6 moves.
- A grep for callers of the choices D7 moves, plus `start.go`'s function list. The manifest's symbol map did not show the call lines.

I created no throwaway repository.
