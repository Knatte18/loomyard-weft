---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed-differently
    reason: "The proposed KEY=value prefixes reach only the first command of a compound build, such as the documented `uv venv ... && uv export ... && uv pip install ...`, and a bare `cd <Dir>` is wrong when run from a nested anchor directory. The line is a subshell that changes directory relative to where the message sends the user and exports the quoted env before the command."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
---

# Fixer report, code round 1

All findings are fixed in one commit, since their changes share files, with a second commit repairing F4 after the verify gate.

## Changes

- **F1:** `uvPythonToolchain.wayForward` opens with `uv python install`, then makes the `.venv`.
  The unverified fact holds: `uv help venv` (uv 0.13.9) says uv prefers managed Pythons and uses system ones if none is installed.
  The expected strings in `internal/farmlisten/state_test.go` and `internal/gatecli/farmroute_test.go` follow.
- **F2:** `docs/gate-farm.md`, `docs/python-hub.md` and `farmBar`'s doc comment say the line prints on `auto` and `farm` calls.
  `placeRun`'s doc comment, which repeated the old claim, follows.
- **F3:** the pair line, the pair help text and `docs/gate-farm.md` limit the claim to a tier run whose toolchain the farm does not hold.
- **F4 (fixed differently):** `buildCommandLine` in `internal/gatecli/build.go` renders the line at the sites the finding names.
  `anchorToolchainLine` now takes the location, for its anchor directory.
  The verify gate refused the first form, which found the worktree root with a git flag `TestEnforcement` bans.
  `buildCommandLine` now takes the directory the user runs the line in and writes a relative `cd`:
  the worktree root for a gate call's line, the anchor directory for the pair and listener lines.
  The env values are shell-quoted, which settles the fix key's unverified point.
  The line is POSIX shell; a Windows hub's build step runs under `cmd`, and the line was not shaped for it.
  No test pins the directory and env forms.
- **F5:** `farmBar` treats a failed toolchain read as the bar only while the call's context is live.
- **F6:** the standalone test is now a `TestFarmBar` row, and every row asserts `printed`.

## Checks

- `lym gate test ./internal/farmlisten ./internal/gatecli`: tier0 passed.
- `TestFarmBar`, red-checked by inverting the context condition in `farmBar`: the unread-toolchain row failed.
- `TestUnreadToolchainCause` and `TestToolchainCause`, red-checked by removing the install step from the way forward:
  the Python rows failed.
- Both breaks are restored, and `git status` was clean afterwards.
- After the gate repair, `lym gate test ./internal/lymcwd ./internal/gatecli ./internal/farmlisten`: tier0 passed.

## Self-check

No fork returned a finding: fix-code-correctness, fix-consistency, fix-proposal and fix-affected-set.
The forks checked the first commit, not the gate repair.

## Disputed

None.

## Deferred

None.

## Rulings

None.
