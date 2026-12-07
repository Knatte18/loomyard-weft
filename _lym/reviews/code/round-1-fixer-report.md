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
  - id: F6
    disposition: fixed
  - id: F7
    disposition: fixed
---

# Code review round 1: fixes

## Changes

- **F1** (`d21cf46e5` and `_lym/landing/summary.md`).
  The raw trace is not on disk here, so I read the committed `outside-needs.tsv` tables of both walks.
  - Inside the area, lym looked up 5966 absent area files in walk 1 and 4914 in walk 2, against 3.28 and 2.70 million cgroup opens: about 550 opens per absent file.
  - The absent files belong to directories (ancestors of the rig's hub, worktrees, bare origins), not to recorded hubs.
  - The rig's own area file is found, so `AreaOn` answers true for the own hub inside the area.
  - So the walk's loop is the ancestor walk in `findAreaHub`, which the change under review already cuts. No further code change was needed.
  - The description's title and Cause section, the survey's outcome line and the research index now say so, and the "many stale entries" claim is gone.
  - The new commit carries the corrected `Root-Cause:` trailer. `79e758294` keeps its old one, since it is not amended.
  - The tables name a reader only by executable, so the creel daemon's walks are tied to this loop by the code (`lymcwd.ResolveWorktree` in delivery), not by the trace.
- **F2** (`5f859edfd`). `areaStanding` and `SlackGeometryOf` take an `AreaJudge`; `liveHubGeometries` shares one across its loop.
  The relay's callers of `liveHubs` are `keeper.go`, `holder.go` and `bridgein.go`; how often they run was not measured.
- **F3** (`7f363d10c`). Added the row `EachReadOrWriteJudgesEveryHubByOneCheck` to `TestAreaHubsInLiveLookupAndFind`.
  Red check: with `Live`, `Record` and `RecordArea` each asking for a check per hub, the row failed with 3, 2 and 2 checks where 1 is wanted.
- **F4** (description only). Took the fix key's second choice: the Design decisions section states that the bound is one scan per walk or records pass, not per daemon operation.
  Sharing a reading across an operation would need the engine's hub directory seam to mark operation boundaries.
- **F6** (description only). Blast radius is `machine`.
- **F7** (`e84b910d9`). Dropped the stale clause from the `file.go` header.

`lym gate test` on `areaengine`, `hubregistry`, `hubgeom`, `slackcli` and `areacli` passed in tier0 after the last edit.
`lym loom validate-description` passes.

## Self-check

- fix-code-correctness: no findings.
- fix-proposal: no findings.
- fix-consistency, LOW, `Proc.IsAreaHub` had no production caller left: fixed (`7b93224f4`). The method is gone, its guard sentences are on `AreaJudge.IsAreaHub`, and its test rows call a judge.
- fix-affected-set, MEDIUM, `lym creel hubs` and `machinecli` still scan per hub: fixed-differently. The description now names both loops; their code is unchanged, as neither is a caller this round's findings name.
- fix-affected-set, MEDIUM, no test pins one reading per ancestor walk: fixed-differently. The description's Tests section states the gap for the walk and the relay list; no test seam was added.

## Disputed

None.

## Deferred

None.

## Rulings

None.
