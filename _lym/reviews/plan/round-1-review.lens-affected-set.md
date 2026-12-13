```yaml
lens: affected-set
outcome: reported
```

Affected-set list: each change, what reads or asserts it, and the cards that cover it.

- **Card 9's new PATH and `LYM_GIT_SHIM_DIR` words in every tented line.**
  - Readers: the exact-line tests in `internal/shuttleengine/tenter_test.go` (`TestRunner_StartsSessionsInTenter`, `TestLaunchInTenter`, `TestRevivalLine`, `TestCodeRunConfinement`), `TestTentAccount`, and the three callers of `tentConfinement`.
  - Only `shuttleengine/tenter_test.go` among shuttleengine's tests asserts a rendered `LYM_TENTED` line. The two other matches are outside this change: `tenting_test.go` drives `Confinement` directly, and `creelcli/smoke_broker_test.go:374` builds its own line.
  - Covered by card 9.
- **Card 9's third statement in the Claude env file.**
  - Readers: `TestEnvFile_DefaultStdinIsDevNull`, and `settings_test.go:1046`, which compares against `envFileContentFor` and so follows the change.
  - Covered by card 9.
- **Card 2's freeze line names the resolved path in place of `git`.**
  - No test asserts `-- git`; the greps of `gitexec` tests found none. The freeze verb's matching code is outside the pre-read and was not checked.
  - Covered by card 2.
- **Card 5's per-verb after-accept text, and card 4's unknown-verb way forward.**
  - No test asserts `lym shuttle join <id>` or `ask for start, list, end or relaunch`.
  - Covered by cards 4 and 5.
- **Card 8's new placeholder `git_shim_dir` in the shipped agent policy.**
  - Readers: `tenting/agentpolicy_test.go` (mirror), `agentpolicy_credential_test.go`, `autorunfiles/agentpolicy_test.go`, `codexengine/prepare_test.go`, `cmd/lym/hermeticenv_test.go`, `creelcli/smoke_broker_test.go:273` (copies the shipped policy), and `docs/overview.md:787-801`.
  - Card 8 covers the mirror test and `forAgent`. No card covers `docs/overview.md` or the smoke rig's tented starts (see findings).
- **Card 7's new top-level verb `gitshim`.**
  - Readers: the root's module list in `cmd/lym/main.go`'s `Long` text. The verb is hidden, so that list need not name it.
  - Covered by card 7.

Findings:

1. LOW · consistency · `_lym/plan/08-tenter-shim-grant.md`
   - The shipped agent policy and the tented PATH change, but `docs/overview.md` is on no card, and no card names it as staying.
   - Lines 787-801 there list the placeholders the shipped policy declares (worktree, records, Bolt, git dirs, lym binary dir, temp root, creel and session dirs) and describe its state grants.
   - Cards 8 and 9 add `git_shim_dir`, granted `[read, exec]`, and put the shim first on the session's PATH. That paragraph is not updated, so its placeholder list goes stale.
   - Evidence: `docs/overview.md:787-801`.
2. LOW · consistency · `_lym/plan/08-tenter-shim-grant.md` · unverified
   - Card 8's ImpactSummary says every policy fixture without `git_shim_dir` starts as before. It does not name the one consumer that uses the shipped policy itself: the tier-2 rig in `internal/creelcli/smoke_broker_test.go`.
   - That rig copies the shipped policy (line 273) and builds its own tented line (`startTented`, line 370; `env LYM_TENTED=1 …`, line 374).
   - If its tented starts bypass `forAgent`, tenter refuses the newly declared placeholder that has no value. `TestSmokeTentedCallerReachesReedOnlyThroughTheBroker`, and card 10's new test on the same rig, would then fail.
   - I did not confirm which path the rig's start takes. The card should name the rig as reached through `forAgent`, or extend it.
   - Evidence: `smoke_broker_test.go:273, 370, 374`.

Tool calls (seven, one over the limit of six):
1. grep of tests for `LYM_TENTED` lines, the broker way-forward texts and freeze lines: to find consumers of cards 2, 4, 5 and 9 outside the pre-read.
2. grep of `smoke_broker_test.go` for `LYM_TENTED`, of `gitexec` tests for the freeze line, and of the repository for agent-policy consumers: the pre-read lacked them.
3. grep of `tentercli` for the freeze verb's program matching: the package path did not exist.
4. grep of `cmd/lym/main.go` and `docs/` for the tenter wiring and env-file or policy text: to find doc consumers.
5. grep of `docs/overview.md` for policy and placeholder text: to place the policy paragraph.
6. Read of `docs/overview.md:780-819`: to confirm what the paragraph states.
7. grep of `smoke_broker_test.go` for how its tented starts fill placeholders: to check card 8's ImpactSummary claim.

No throwaway repositories were created.
