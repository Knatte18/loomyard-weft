---
dispositions:
  - id: F1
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
---

# Round 1 fixer-report

F2 and F3 are `decision`-class and left to the parent; no ruling on either reached this round.

## Changes

- **F1** (commit `95b4c0acb`, then `577b22ac2` from the self-check).
  `tenting.Confinement.Argv` takes `env map[string]string`.
  For a non-zero Confinement and a non-empty env it returns `run -- env`, then `-u NAME` for each empty value, then `NAME=VALUE` for each other value, each in sorted name order, then program and args.
  Removals come before assignments because `env` reads its options before its assignments; the proposal's own literal row needs that order.
  A nil or empty env leaves `env` out, so the existing row is unchanged.
  `operatorLaunchInTenter` passes `launch.Env` and keeps it set on the launch.
  It also resolves `launch.Binary` with `exec.LookPath` on the host before wrapping, since `env` inside tenter searches only the PATH the policy keeps.
  The unverified fact: tenter looks the program up on its own PATH (tenter v0.2.0 README, Running a program, step 4), so it finds `env` as it finds `sh` for shuttle sessions.
  Whether a hub's policy lets the session execute `env` cannot be read from this repository, so `internal/claudecli/doc.go` names that requirement.
  Test: `TestConfinement_Argv` gains the row `SetsTheEnvironmentInsideTenter`, expecting `[run -- env -u X CLAUDE_CONFIG_DIR=/a /usr/bin/claude --continue]`; the zero row now passes an env too.
  Red-checked: with the `-u` dropped from the removal loop, the gate (tier 0, `./internal/tenting`, `-run TestConfinement_Argv`) ran the row and it failed with `["run" "--" "env" "X" "CLAUDE_CONFIG_DIR=/a" ...]`; restored, `git diff` empty.
- **F7** (commit `95b4c0acb`, docs in `a8bc16d79`).
  `tenting.Absence()` answers `tenter runs on Linux alone` off Linux and `no tenter is on PATH` otherwise.
  The gate, `lym claude` and shuttle warnings build their cause from it.
  The gate warning's way forward now reads `run the gate on Linux with tenter on PATH`.
- **F9** (commit `95b4c0acb`).
  `gateConfinement` and `warnUnconfined` take a verb; `runRedFirst` passes `redFirstVerb` and `runTest` passes `"gate test"`.
- **F4** (commit `dedba7724`).
  `internal/gatecli/doc.go` states that a shell inside tenter passes the per-shell entry on to nothing it starts, so neither the process cap nor that kill sees its processes, and that tenter ends its PID namespace when the shell ends.
- **F6** (commit `8a70ecc59`).
  The two `Runner` doc lines on the caller's path obligation are restored.
- **F5, F8** (`_lym/landing/summary.md`, not committed, as `_lym` belongs to the loop).
  The Open risks bullet names the `_tenter/grants.yaml` at the root of the session's worktree; Blast radius reads `hub`.
  The `lym claude` bullet now gives the `env` form, and the warning sentence names the off-Linux case.
  `lym loom validate-description` passes.

Gate: `lym gate test ./internal/tenting ./internal/gatecli ./internal/claudecli ./internal/shuttleengine` passed after the fixes and again after the self-check changes.
`lym loom lint-comments` passes from the merge base.

## Self-check

- fix-code-correctness, LOW, `claude` looked up inside the confinement after F1: fixed (`577b22ac2`, host `exec.LookPath` before `Argv`, and the `internal/claudecli/doc.go` line).
- fix-proposal, MEDIUM, same defect as the line above: merged with it, fixed by the same change.
- fix-code-consistency, LOW, the docs giving F7's cause as only no tenter on PATH (`internal/gatecli/doc.go`, `internal/shuttleengine/template.yaml`, `docs/overview.md`, the change description): fixed (`a8bc16d79` and the change description).

## Disputed

None.

## Deferred

None.

## Rulings

None.
