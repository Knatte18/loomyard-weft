---
dispositions:
  - id: F16
    disposition: fixed
  - id: F17
    disposition: fixed-differently
    reason: "Besides the proposed changes, D4 drops `--continue-on-collection-errors` instead of keeping it with a new reason: red-first passes only node ids, and the node-id path raises `UsageError` whether or not the flag is given (pytest 9.1.1 `_pytest/main.py:852-862`), so the flag changes nothing. The judge's channel is the kept-JUnit-file option of the two the fix offers."
  - id: F18
    disposition: fixed
  - id: F19
    disposition: fixed-differently
    reason: "The Open risks bullet is narrowed, not dropped. uv's docs pin the `uv python dir` location, a venv's reference to its Python's install, the flat find-links directory and `uv venv --relocatable` (now in Constraints and used by `gate.build`). No uv page states that a uv-managed CPython runs from another directory (the nearest sentence is \"self-contained, highly-portable\"). So that one fact stays an open risk for the operator to settle, as the review's fix asks for a fact no document states."
---

# Round 2 fixer-report

## Changes

All changes are in `_lym/discussion/decision-record.md`, and `_lym/discussion/support-log.md` gets a Round 2 section and updated ledger lines.

- **F16 (fixed).**
  - D3 now carries the farm's JUnit path in `--junit-xml="$LYM_JUNIT_FILE"`, a `farmwire` constant. The run request asks for the file, and the farm sets the variable in `gaterun.FinalEnv.Set` to a file in the run's temp directory. Each code fact is cited.
  - Only `{args}` carries the word, never the build command.
  - `farmBar` keeps a multi-invocation `results: junit` tier on this machine.
  - The tier0 D3 acceptance row now says "sent back in results-chunk frames ahead of the run's result", and gains the variable and two-invocation cases.
- **F17 (fixed-differently).**
  - Constraints replace the exit-2 fact with pytest 9.1.1's file-path and node-id paths, citing lines I checked in the on-disk 9.1.1 source.
  - D4 drops the exit-1 claim and `--continue-on-collection-errors`.
  - The judge now reads a JUnit file that red-first owns and the gate leaves in place. It counts red at any exit code and reads unjudged from a file with no test case, since D3 maps exit 5 to 0.
  - The failure bullet is narrowed as the review proposes.
  - A new bound covers other files' named tests that have no result after an import error.
  - The tier1 acceptance row says "counts red at exit 4, with the collection error in the XML".
- **F18 (fixed, option a).**
  - D6 states where the listener resolves and sends its toolchain, and the refusal and no-verdict path.
  - The anchor worktree must hold `gate.build`'s `.venv` (D8's farm bullet). The listener's state record carries the provisioned and held toolchains.
  - For every language, an attempt whose worktree toolchain is neither falls back to this machine before it sends the run.
  - The version's normalized form is `3.12.7+uv0.13.9`.
  - The D6 tier0 acceptance row gains both cases.
- **F19 (fixed-differently).**
  - Constraints quote the uv CLI, storage and environment sentences for `uv python dir`, a venv's reference to its Python's install, the top-level wheel directory for find-links, and `uv venv --relocatable`.
  - D5 and D7's `gate.build` use `uv venv --relocatable`.
  - Open risks keeps only the undocumented CPython-relocation fact.
- **Self-check fixes.**
  - D3 puts the gate's JUnit word in unquoted.
  - D4 uses one JUnit file per invocation, and counts only a `collection failure` error as red.
  - D6 adds the fallback's way forward, the empty-version case, the listener drain on a changed anchor toolchain, the refresh of the held list on each hello, and the corrected worktree sentence.
  - Scope gains the every-language D6 rule.
  - Open risks names the operator's step.

No test exists in these targets, so no red-check applies.

## Self-check

- fix-proposal, MEDIUM, `{args}` words are shell-quoted, so `"$LYM_JUNIT_FILE"` would not expand: fixed. D3 puts the gate's word in unquoted (`internal/gatecli/tiers.go:451`, `:542-551` read).
- fix-proposal, MEDIUM, any error test case counting red lets a fixture setup error count red: fixed. Red is only a failed named test or a `collection failure` error for its file, and any other error fails red-first.
- fix-proposal, LOW, the held-toolchain list may be stale after a reconnect: fixed. The record is rewritten on each hello.
- fix-claims, LOW, the "so runs on this machine" sentence overstated the rule: fixed. It now adds "and which the farm does not hold".
- fix-consistency, LOW, Scope did not name the every-language D6 change: fixed with a Scope bullet.
- fix-way-forward, MEDIUM, the toolchain-mismatch fallback named no way forward, and the listener never re-resolves: fixed.
  - The line names the way forward and the empty-version case.
  - The listener drains on a changed anchor toolchain beside its existing drains (`internal/gatecli/farm.go:130-138`).
  - No restart verb for the listener exists, so the drain is the reachable path.
- fix-way-forward, LOW, the open risk named no step: fixed. The operator sets `shuttle.deny_python: false` for one observation or accepts the risk.
- fix-way-forward, LOW, the per-tier JUnit file assumed one invocation: fixed. It is now one file per invocation of each tier.

Every fork returned a report.

## Disputed

None.

## Deferred

None. One fact stays open for the operator, as F19's entry says: whether a uv-managed CPython runs from the farm's toolchain directory. No uv document states it, and observing it needs a Python run, which `shuttle.deny_python` refuses in this session.

## Rulings

None.
