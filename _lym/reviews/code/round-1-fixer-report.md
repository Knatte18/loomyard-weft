---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

## Changes

- F1: `withoutCode` in `internal/gatecli/nocode.go` returns a card scope that names packages as it is.
  Its doc comment and `internal/gatecli/doc.go` say so.
  The no-code step of `TestGateTest_ScopeFlows` now runs `--gate card --card 1` and expects `./lib` and `./nested` in one call,
  which confirms the list the review left unverified.
- F2: `internal/gatecli/doc.go` declares the bounds for ignored files and submodules, for fixture and tool directories, and for a tier of another language.
- F3: `tierRun` has a `noCode` field, and `runListed` prints no empty-scope line for such a run.
  The no-code step of `TestGateTest_ScopeFlows` asserts that the line is absent.
- F4: `internal/gatecli/doc.go` and `docs/dotnet-hub.md` name the no-code exception for `carry: false` and `shared_build`.
  In `docs/dotnet-hub.md` this also covers the Finalize sentence that said such a tier "always runs whole".
- F5: `rowLiterals` reads `RunnerExtensions`, `internal/hubview/server.go` is exempt, and `PATTERN-language-table` lists the runner extension.
- F6: the comment in `lacksCode` names no other package's behaviour.
- F7: the doc comment of `reset` allows a step that sets `primeChanged` itself.

Red checks, each with the covered code broken and then restored:

- `TestGateTest_ScopeFlows` (tier1), card condition removed: failed with no tier invocation where `["./lib" "./nested"]` was expected.
- `TestGateTest_ScopeFlows` (tier1), `noCode` guard in `runListed` forced true: failed on the empty-scope line under both `go` and `python`.
- `TestLanguageLiterals_StayInTheTableAndItsAdapters` (tier0), `RunnerExtensions` line removed: failed on the stale `internal/hubview/server.go` exemption.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, LOW, `docs/overview.md` still said a `carry: false` tier runs whole: fixed.
- fix-code-consistency, LOW, the change description's list of tiers that still run omitted the card call: fixed.
  `lym loom validate-description` passes.
- fix-code-consistency, LOW, the `watch_paths` sentence on `carry: false` in `internal/gatecli/doc.go` lacked the exception: fixed.
- fix-proposal, LOW, a card scope under a scoper other than `go` names no package, so its call passes in a repository with no code: fixed differently.
  I added a bound in `internal/gatecli/doc.go` and changed no code.
  `importScope` puts its shares in the per-tier map and leaves the scope's `modules` empty, so F1's condition reaches `go` alone, as F1 was worded.

## Disputed

## Deferred

## Handed to the parent

## Rulings
