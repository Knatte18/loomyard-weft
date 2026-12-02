## Goal

The engine's comments keep only contract and reason, doc.go documents the package, and PATTERN-fabric-core and PATTERN-gitrepo-client-boundary follow the design

Takes: the engine as fabric-runners-rest leaves it; PATTERN.md and `pattern/PATTERN-fabric-core.md` after tests-broad-not-every-corner and beam-pull-request-modes land
Delivers: D6: engine comments cut to a function's contract where name and signature leave it open and a non-obvious reason, rule detail that lives in the core removed, and `doc.go` documenting only the reader, the runner registry, the guard and lock placement and the seams. D10: PATTERN-fabric-core's line and background take D2, D3 and D7, drop "fabric's tests import no module above fabric" and the rule that a narrow engine test whose rule a core row covers is deleted, with the Tests section rewritten to D7; PATTERN-gitrepo-client-boundary's line and background state that fabric parses no git output, gitrepo and dotgit do
Exports: nothing

## Scope

The part changes these packages:

- internal/fabricengine (about 300 changed lines)
- PATTERN.md (about 4 changed lines)
- pattern (about 60 changed lines)

## Decisions

### D6 — The engine's comments say only what the code does not

Decision: The engine's comments are cut to what the code does not say: a function's contract where its name and signature leave it open, and a non-obvious reason.
`internal/fabricengine/doc.go` documents only the package: the reader, the runner registry, the guard and lock placement, and the seams.
Rule detail that now lives in the core leaves the engine's comments.

Rationale: 7,714 of the engine's 34,584 lines are comment lines, and `internal/fabricengine/doc.go` alone is 757 lines.
D1's line target is not reachable without this cut.

### D10 — PATTERN entries follow the design

Decision: PATTERN-fabric-core's entry line and its background take D2, D3 and D7:
the engine reads a field once a phase unless the rule asks it again, runs one runner per action kind and has broad flow tests only.
The line drops "fabric's tests import no module above fabric", which PATTERN-fabric-boundary already states and enforces.
The background's Tests section is rewritten to D7.
It drops "A test whose rule a core row covers is deleted from the engine" in favour of the operator's rule, under which a narrow engine test goes whether or not a core row covers it.
A review that asks to restore a narrow engine test then has no rule to cite.
PATTERN-gitrepo-client-boundary's entry line and its background take D4: fabric parses no git output, `gitrepo` and `dotgit` do.

Rationale: The entry's fifth idea point.
The current Tests rule is what led `fabric-rules-into-core`'s review to ask for the narrow engine tests back.

## Constraints

- PATTERN-fabric-core: the core runs no git and does no I/O, and the engine takes the verb's locks, guards destructive actions, keeps the mutation record and alone maps an error to its class.
  D3, D4 and D5 keep all of it.
- PATTERN-fabric-boundary: only `internal/fabricengine` runs git on the code and records sides, destruction only in `internal/fabricengine/destroy.go`, and housekeeping only in `internal/fabricengine/housekeeping.go`.
  D4 keeps both files' git calls where they are.
- PATTERN-gitrepo-client-boundary: go-git reads go through `readGoGit`, and fetch and push take the remote-refs lock.
  D2's in-process reads use `internal/gitrepo`'s go-git reads; its config-key read is new.
- PATTERN-leaf-packages: `internal/dotgit` imports only the standard library, and `internal/fabriccore` only the standard library and `internal/fabriclayout`.
- PATTERN-test-speed: every test opens with `tiergate.Require`, and D7's tests are tier1 because they spawn git.
- PATTERN-code-conventions: a package's `doc.go` documents only that package, which D6 holds for the engine.
- `internal/dotgit` refuses a repository whose ref storage is not `files`, and its callers then ask git.
  Every in-process ref read of D2's reader, through `internal/dotgit` or go-git, keeps that fallback:
  a repository whose `extensions.refStorage` is not `files` is read through git.
- Each new `internal/gitrepo` read that runs git joins `gitrepoPinnedRunBoundMethods` in `cmd/lym/gitrepoboundary_test.go`.
- `TestEngineTests_StayWithinTheBuilderCallCap` holds the engine's builder calls at 2,001, its cap, at `0e4f21e36`.
  A card that adds D7's tests removes narrow tests in the same card, so the cap holds at every card.

## Auto-mode assumptions

- The line target counts `internal/fabriccli` with the other three packages, since it was part of fabric before the restructure.
- Every decision Q1 to Q8 of the support log's question ledger settles is a self-made pick: D1, D4, D7, D8, D9 and D10.

## Open risks

## Acceptance criteria

- D6: Review: `internal/fabricengine/doc.go` documents only the package, and the engine's comments carry no rule detail that lives in the core.
- D10: Review: PATTERN.md's lines for PATTERN-fabric-core and PATTERN-gitrepo-client-boundary read as `## PATTERN changes` prescribes, and `pattern/PATTERN-fabric-core.md`'s Tests section states D7's rule with no rule that a narrow engine test stays.

## PATTERN changes

- `PATTERN-fabric-core` — changes: Deciding a fabric verb: rules only in `fabriccore`, snapshot to action list, no git or I/O, tested at tier0; `fabricengine` reads a field once a phase unless reread, one runner per action kind, under the verb's locks, broad flow tests only; seams speak fabric's vocabulary.
- `PATTERN-gitrepo-client-boundary` — changes: Running git or writing remote-tracking refs: through `gitexec` and `gitrepo`, raw only at pinned sites; fabric parses no git output, `gitrepo` and `dotgit` do; fetch, pull and push under the remote-refs lock.
