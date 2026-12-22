---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Made as proposed, except step 5's replacement example for the session directory: the proposal asked for another example, and lym machine restore-bytes, the remaining SessionDir caller, waits on its process, so it is no example of a process that outlives its starter. The example is dropped and the sentence states the purpose alone."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
---

## Changes

Commit `2acd74d9c` (F1, F2):

- F1: deleted `emptyAccountDir`, `emptyAccountDirName`, `emptyLoginFile` and `declaredGitShimDir` from `internal/tenting`; `forAgent` fills the account placeholders from the resolved account and the shim placeholder from `EnsureGitShimDir`.
- F1: dropped the `sessionOwner` parameter from `ForAgent`, `ForAgentUnder`, `AgentConfinement`, `tentConfinement` and `reviveLine`, deleted `strandSessionOwner` and the `lymtemp.Dir()` call in `internal/claudecli/machine.go`, and cut the doc lines that described them.
- F1: removed `TestStrandSessionOwner` and the two inside-a-tent subtests of `TestForAgent_FillsTheGitShimDir`, each with a `Loosened-Check` trailer.
- F1: emptied `allowedBareTemp` in `cmd/lym/baretemp_test.go` and removed the stand-in login file exception from `pattern/PATTERN-lym-files.md`.
- F2: dropped the `stopped` parameter from `checkStart`, `primeRefusal`, `nodeConfigRefusal`, `refusedStart`, `checkGuardedLinks` and `tentCredentials.refusal`; each message uses `sessionStartRefused`.

Commit `97c9e4d8b` (F1): dropped the session-directory example in `pattern/PATTERN-lym-files.md`.

`_lym/landing/summary.md`, not committed by this round:

- F3: deleted the two sentences under `## Not run` that said no test had run and reported `go vet`.
- F1: named the removed stand-ins under `## What is gone`.
- `lym loom validate-description` passes.

The unverified facts of F1 and F2 hold: the bare temp scan passes with an empty allowlist, and `go vet` with the tags `integration smoke tmux llm` is clean on the changed Go packages.
No test was added and no assertion changed, so none was red-checked.
`lym gate test --guards` passed before each commit.
The tagged smoke test edited in `internal/creelcli` was compiled by `go vet` and not run.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM, the `restore-bytes` example in `PATTERN-lym-files`: fixed with my own change (the example is dropped).
- fix-proposal, MEDIUM, the same example: merged with the line above, fixed.

## Disputed

None.

## Deferred

None.

## Handed to the parent

None.

## Rulings

None.
