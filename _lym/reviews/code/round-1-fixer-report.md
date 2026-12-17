---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Added tenting.StripGitShimEnv as proposed, but verifytree and cardverify leave a lone `lym gate test --wait` call's environment whole: inside a tent that call reaches the host through LYM_WORKTREE and LYM_CODE_STORE, and it strips what it runs itself. Also covered sites the fix did not name: cardverify lines, sourceformat tools and the farm's session comparison."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "As proposed, except that a runner that requires a lym binary and finds none also holds the restart instead of skipping the check, since that relaunch would fail after the stop."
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
---

## Changes

- **F1:** `tenting.StripGitShimEnv` is applied in `gateEnv`, the drift step runner, `deployDevBin`, `verifytree`, `cardverify`, `sourceformat.Tool` and the rename checks.
  `gateEnv` and `withBuildServerOff` moved to `internal/gatecli/gateenv.go`, since `run.go` passed the file-length cap.
  `request.sessionEnv` is stripped too, so a farm tier is not sent this machine's PATH (self-check).
  Unverified facts read: `verifytree` is no leaf package and imports `tenting`;
  the gate's build takes its environment from `gateEnv`; the rename checks inherited `os.Environ()` and are covered.
- **F2:** the prime dobby starts creel's daemon at `shim` too; docs, the broker's refusal text and the tick test follow.
  No test asserted the old refusal text.
- **F3:** a restart from `on` to `shim`, and `Runner.TentingChanged`, check the shim start before anything stops.
- **F4:** every spelling yaml decodes into a bool loads again.
  The test row that refused `on` now expects on, and a `tent` row holds the refusal.
  The commit carries a `Loosened-Check` line.
- **F5, F6, F8:** rule documents, the overview, the GUI spec and the Go comments corrected.
- **F5, after the report's first writing:** a gate found the edited `PATTERN.md` entry had grown the file past its headroom line.
  The entry now reads `git shim: agent git and hooks`, and `pattern/PATTERN-gitrepo-client-boundary.md` holds where the hooks run.
  The file is 15560 bytes, under the 15564-byte line, and `lym gate test --guards` passes.
- **F7:** the change description's Door and Blast radius, and its statements and test list for F1 to F4.
  `lym loom validate-description` passes.
- **Outside the findings:** the gate failed on tmux recordings that predate the branch's `shim` button.
  They are re-recorded from real tmux, in a commit of their own.

Red-checks, each run with the covered code broken and then restored:

- `TestGateEnv_DropsTheSessionsIdentityAndLaysTheHubsVariablesBeforeTheBuildServerSwitches`, tier0: failed, the shim directory and variables stayed in the environment.
- `TestWait_UsageLimitSwitchRelaunchesInTheRun`, new `shim` row, tier0: failed, the run ended `died` with the strand removed.
- `TestLoadConfig_TentingOnlyFromTheHubDefault`, tier0: the `on` row failed on the refusal, and the `tent` row failed with a nil error.
- `TestHubDobbyDeps_PrimeTickEnsuresRelay`, tier1: failed, the tick at `shim` returned nil.
- Not red-checked: the stripped `request.sessionEnv`, which no test reaches.

## Self-check

- fix-code-correctness, BLOCKING, the farm is sent this machine's PATH: fixed.
- fix-proposal, BLOCKING, the same defect: fixed, merged with the above.
- fix-proposal, LOW, the restart header comment claims every refusal: fixed.
- fix-code-consistency, LOW, `gitshimcli` package doc ties the script to a tented session: fixed.
- fix-code-consistency, LOW, the rule document omits the gate-call exception: fixed.

Noted by the forks as unchecked or outside the findings, and left as they are:

- A relaunch for a usage limit or a failed login still stops the process before the host git check.
  With the switch at `shim` and no approved host git policy, such a relaunch of a tented session ends the run.
- `lym batten` land and row commands run with no confinement and inherit the caller's environment.

## Disputed

## Deferred

## Rulings
