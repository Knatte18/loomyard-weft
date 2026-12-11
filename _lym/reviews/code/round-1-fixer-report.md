---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "The outcome names the five faults and says the others stay open, as proposed, and adds that a file write failing after the save still returns an error, since board-write-error-after-save is not wholly fixed (internal/boardengine/board.go, the RenderToDisk call after store.Save)."
  - id: F2
    disposition: fixed-differently
    reason: "The project rule runs in changeEntry as proposed, but a change that takes a project to another kind now applies after the other entry changes. At its place in commit order it would refuse a commit that moves the members out in the same write."
  - id: F4
    disposition: fixed-differently
    reason: "Judging the project without the members the commit removes would remove the project even when a member's removal is later lost or refused, leaving that member naming no project. Removals and project kind changes instead run again while one of them lands, and ahead_of and order are stripped once all are settled."
  - id: F5
    disposition: fixed-differently
    reason: "The proposed text says an entry with a body or a project renders outside the board directory, which holds only for a slug with a \"..\" path segment (fsx.PathGuard). The sentence on decision records also moved up, so its subject stays clear."
  - id: F6
    disposition: fixed-differently
    reason: "The new sentence follows the \"Only then\" sentence instead of preceding it, where \"Only then\" would have pointed at the wrong event."
---

# Fixer report, code round 1

## Changes

- `27becd6c4` (F2, F4, F5), `internal/boardengine/replay.go`:
  - `changeEntry` runs `checkRemovedProject` when origin's project takes another kind.
  - Removals and project kind changes go through the new `settle`, which retries the refused ones while one lands.
  - `dropReferences` strips removed slugs after all removals settle.
    Stripping during each removal made a project whose `order` named a removed member compare as changed on origin, so its own removal was reported lost.
  - The retry also covers a `depends_on` between two removed entries listed in either order.
  - `doc.go` states the slug-rule and replay behaviour.
- `3bb76c9c4` (F1): `docs/research/bug-hunt-fabric.md` and its index entry in `docs/research/README.md`.
- `554e57685` (F6): the `Run` doc and its inline comment in `internal/boardserve/run.go`, and the Lifecycle paragraph in `internal/boardserve/doc.go`.
- `c861de271` (self-check): F6 sentence order, the F5 sentence on which slugs render outside, a stale replayer sentence in the discussed-Sketch section of `internal/boardengine/doc.go`, and the `lym board serve` help in `internal/boardcli/serveopen.go`.

Tests added to `TestFabricReplay`, each red-checked in tier0:

- `KindChangeOfAProjectWithAnOpenMemberIsRefused` failed with the project check disabled: no refusal, and `p` became a task.
- `KindChangeOfAProjectBesideItsMemberLeavingItLands` failed with the deferral and the retry disabled: refused "open members", and `p` stayed a project.
- `RemovalOfAProjectTogetherWithItsMemberLands` failed with the retry disabled: refused "open members", and `p` stayed on the board.

The last gate run, over `internal/boardengine`, `internal/boardserve`, `internal/boardcli` and `cmd/lym` in tier0, passed with no failures.

## Self-check

- fix-code-correctness: no findings.
- fix-code-consistency, MEDIUM, "Only then" placement in the F6 docs: fixed.
- fix-code-consistency, LOW, stale replayer sentence in `internal/boardengine/doc.go`: fixed.
- fix-code-consistency, LOW, `lym board serve` help omits the shutdown bound: fixed.
  The help states the bound and leaves the handler that outlives the release to the package docs.
- fix-proposal, MEDIUM, "Only then" placement: fixed (same as above).
- fix-proposal, MEDIUM, F5 claims every body or project renders outside the directory: fixed.

## Disputed

None.

## Deferred

None.

## Rulings

None.
