---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Applied the proposed EAGAIN mapping, but at exit 125 it counts only tenter's refusal of the command's start ('start the command in the cgroup'). A failed cgroup mkdir can carry EAGAIN from a lasting hierarchy limit and stays a *FreezeRefusedError. The proposed match on every 125 would retry it and report it as a spawn refusal."
  - id: F2
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed-differently
    reason: "Added the cause in the three places, worded 'its line names the way forward' and not 'names the cleanup': tenter's still-locked line names no cleanup, only SIGCONT or running the command again."
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
---

# Fixer report, code round 1

## What changed

- **F1** (`internal/gitexec/freeze.go`, `gitexec.go`, `doc.go`): `freezeStartRefusedForEAGAIN` reads the verb's exit status and stderr for `syscall.EAGAIN`'s text, and `runAttempt` returns an error wrapping `syscall.EAGAIN`, which `runSpawning` retries.
  The unverified wording: Go's `syscall.EAGAIN.Error()` supplies the match text, and tenter prints the Go start error unchanged, as `cli/freeze_linux.go` at the pinned version shows.
- **F2** (`gitexec.go`, `freeze.go`, `doc.go`): under the verb, a remote attempt adds `GIT_TRACE=<file>`, and the stall timer is armed once that file is non-empty.
  The loop looks once a second, so the bound can run up to a second late.
  The unfrozen path behaves as before.
  The unverified premise: a temporary test showed that `ls-remote`, `fetch` and `push` had each written `trace: built-in: git <verb>` when an `ext::` remote was first run.
  The test was removed afterwards.
  The new ticker is declared in `cmd/lym/daemonwakeups_test.go` and `pattern/PATTERN-daemon-wakeups.md`, with a `Loosened-Check` trailer.
- **F4, F6** (`_lym/landing/summary.md`): blast radius `machine`, and the freeze-length sentence.
  The summary also gained a bullet on the retry and the stall bound.
  `lym loom validate-description` passes.
- **F5**: the orphaned, unsettled or still-locked refusal is in the `FreezeRefusedError` doc, `doc.go` and the summary.
- **F7**: `runAttempt`'s doc comment states the 128 plus signal status.
- **F8**: `doc.go` and the pattern background give the reason the exceptions hold.
- **F9**: the pattern's Rule line and background name the direct runs off Linux and in a go test binary.

No test was added or had its assertions changed, since no finding was a coverage gap, so no red check applies.
Neither the EAGAIN mapping nor the stall arming under the verb has a test.

`lym gate test --tier 1 ./internal/gitexec ./cmd/lym` passed (617 of 617) on the final code, and the comment lint passed.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, pattern background omits the direct runs: fixed.
- fix-code-consistency, LOW, summary omits the retry, the stall bound and the wakeup entry: fixed.
- fix-proposal, LOW, "names the cleanup" is false for a held registration lock: fixed.
- fix-proposal, LOW, a cgroup-creation EAGAIN would be retried as a start refusal: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
