---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The proposed narrowing of the no-failure sentence to a run that passed was not kept. A run that fails for another cause also prints a tool-skip line advising --host local (internal/gatecli/run.go:787-789), and the narrowed sentence left that line with no rule. The sentence now covers every such line and forbids another --host, with the only note being one a bullet asks for. The bullet change was made as proposed."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed
  - id: F4
    disposition: fixed
---

# Code review round 1 — fixer report

## Changes

- **F1** (`contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md`): the tool-skip line is "no failure of its own, whatever it advises";
  the agent never reruns with another `--host` and files no note for it but one a bullet asks for.
  The carried-program bullet now asks for "the line that says the run fails".
  The first commit holds the proposed wording; a second commit replaces its first sentence after the self-check.
- **F2** (`internal/farmserve/dotnet.go`, `internal/farmserve/golang.go`, `internal/farmlisten/language.go`): `farmwire.Language.Program` is the one source of the toolchain program names, and `dotnetProgram` is gone.
  The unverified fact held: `dotnet.go` did not import `farmwire`, so the import was added.
  `golang.go` repeated the `"go"` literal in `binaryIn` and `pathProgram` too, so it was changed as well.
- **F3** (`internal/gatecli/farmroute.go`): `farmPrograms` passes the hub language and the listed toolchains through one loop that drops an empty program name.
- **F4** (`internal/gatecli/farmroute_test.go`): the row is now "a not-found-on-PATH line names its program".
  Red check: with `found ` removed from the third pattern of `missingProgramPatterns`,
  `TestFailOnCarriedToolSkips` ran in tier0 and only this row failed (exit 0, want 1; empty line). The pattern was restored.

Gate: tier0 passed on `gatecli`, `farmserve`, `farmlisten`, `farmwire` and `dobbyengine`; tier1 passed on `farmserve` and `farmlisten`.
After the follow-up stencil commit, tier0 passed on `dobbyengine` again.

## Self-check

- fix-code-correctness: no findings.
- fix-consistency: no findings.
- fix-proposal, MEDIUM (F1 wording dropped the no-rerun, no-note rule for skip lines of failing runs): fixed.
- fix-affected-set: no findings.

## Disputed

## Deferred

## Rulings
