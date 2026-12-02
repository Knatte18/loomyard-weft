```yaml
lens: code-scope
outcome: reported
```

Lens: code-scope — trace each change in the diff to a goal point of the decision record, and each goal point to the changes that build it.

**Decisions (goal points under `## Goal`; the record has no `Added after Discussion` entries)**
- G1: these read through the reader: pull, hub pull, bolt pull, push (classified, anchored, parent tips), commit of records, merge and its lifecycle, handover, replay, code-tip settle, anchor change and landing.
- G2: a field whose read fetches fetches at most once a phase, and again only on `Reread`. A by-SHA or by-ref tip fetch is a separate typed read.
- G3: a worktree's status is one `git status` per side and phase.
- G4: the exported reads no verb runs through `runRule`, the run listing's among them, use a reader built for the call.
- G5: a detached child reads its own snapshot under its own lock.
- G6: every per-verb read closure and every `*reads.go` reader is deleted.
- G7: D8 and D9 bound the change.

**Changes → decision**
- `anchorchange.go` reader → G1.
- `bolt.go` reader, with upstream, branch and head read through the reader → G1.
- `coalesce.go`: `recordsCeilingAt` takes a fresh reader → G5, and forced by the signature change.
- `codereads.go` deleted, its reads moved to `fabric.go` → G6 (see F3).
- `codetipsettle.go` reader → G1.
- `commit.go` reader and `readWarpHead` through the reader → G1.
- `dirtiness.go`: `untrackedMode` and `statusListing` split out → forced by G3 (the reader's `dirty`).
- `doc.go` reader paragraph → forced by G2–G6.
- `executor.go`: `fieldReader` and `snapshotRead` removed, `runRule` takes `*snapshotReader` → G6.
- `handover.go` reader, plus the `lastTransitionCodeTipOn` and `lastTransitionCommitOn` handle variants → G1, the helpers forced.
- `hubpull.go` reader → G1.
- `merge.go`, `mergeguards.go`, `mergelifecycle.go` reader, and the `*Through` wrappers → G1 and G3, the wrappers forced.
- `originreads.go` → `snapshotorigin.go` → G4 and G6.
- `pairbranch.go`: closure replaced by `pairBranchReader` → G6.
- `parenttips.go`: parent tips and fast-forward closures replaced by reader fields → G1 and G6.
- `pull.go` reader, `readWarpDirty` through `reader.dirty`, `weftEndedCandidates` taking `repoAt` → G1, G2 and G3, the signatures forced.
- `pushanchored.go` records-side landing reader, `unpushedUnderReader` → G1, the helper forced.
- `pushclassified.go` reader, with `j.repo` taken from the reader → G1 and G2.
- `pusherreads.go` → `snapshotpushowed.go` → G4 and G6.
- `recordsreads.go` → `snapshotrecords.go` → G4 and G6.
- `remoteteardown.go` and `remove.go` `heldCeiling` call sites → forced by `heldCeiling` becoming a reader method.
- `replay.go` reader → G1.
- `snapshotread.go` status cache, `dirty` and `upstream` → G2 and G3.
- Commit ccc108907, comment line breaks → forced (comment lint on touched lines).
- No change traces to nothing.

**Decision → changes**
- G1: built for every verb named except landing (F2).
- G2: `pushclassified` and the reader's phase bound.
- G3: `snapshotread` status cache, `merge`, `pull`.
- G4: built only partly (F1, F3).
- G5: `coalesce`, `doc.go`.
- G6: `executor`, every verb's reader, the `*reads.go` deletions.
- G7: no exported signature changed, and no file outside fabric.

**Findings**

**F1. MEDIUM, `scope`, `internal/fabricengine/snapshotorigin.go:212`**
Some of the run listing's exported reads do not use a reader built for the call:
- `OriginParentHoldsTaskWork` and `ParentHoldsTaskWork` both go through `parentHoldsTaskWorkAt`, which reads through the `Fabric` handle's `code` (`pair.code.CurrentSHA`, `pair.code.RefSHA`).
- `HeadContains` opens `gitrepo.New` itself.

G4 names the run listing's reads explicitly, and the diff leaves these three untouched.
Evidence:
- `internal/dobbyengine/listing.go`, `internal/battencli/dobbyreads.go` and `internal/pairteardown/runread.go` call `OriginParentHoldsTaskWork`, `ParentHoldsTaskWork` and `HeadContains`.
- `internal/fabricengine/replay.go:234-271`
- `internal/fabricengine/warpforward.go:85-86`

**F2. MEDIUM, `scope`, `internal/fabricengine/landingchain.go:115`**
G1 names landing, but the landing code move (`MoveCodeTo`) is not read through one reader:
- `detachedHeadReason` and `pairDirtyReason` each build a separate throwaway reader through their new wrappers (`mergeguards.go`).
- The head and ancestry probes go through `f.code`.

The diff never touches `landingchain.go`, and the summary's verb list leaves landing out.
Evidence: `internal/fabricengine/landingchain.go:119-145`, and the wrapper hunks at `internal/fabricengine/mergeguards.go:81-99,146-150` (diff piece 002).

**F3. LOW, `scope`, `internal/fabricengine/fabric.go:587`**
`CodeDirAt`, `ExportCodeTreeAt` and `CodeFileAt` are exported reads no verb runs.
They moved from `codereads.go` into `fabric.go` unchanged, still reading through `f.code` rather than a reader built for the call.
Deleting the `*reads.go` file meets G6 by its name only; G4 is not built for these reads.
Evidence: diff piece 001, lines 587-622.

**Tool calls**
1. Grep for leftover read closures, plus the `landingchain.go` body and a search for the run-listing packages: needed to judge G1 (landing), G4 and G6, which the manifest did not hold.
2. Grep of the `fabricengine` reads the run-listing packages call: needed to find which exported reads G4's "run listing" means.
3. Grep of `HeadContains`, `ParentHoldsTaskWork` and `parentHoldsTaskWorkAt` for reader use: their bodies were not in my context.
4. Read of `replay.go:228-280` and `warpforward.go:80-100`: to confirm those reads bypass a reader.

I created no throwaway repositories.
