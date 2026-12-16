```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens, covering what the diff forces outside the lines it touches.

**Affected set, per change**

1. **`Cleanup` with `--remote` lists and deletes origin-only weft branches**
   - Covered: `doc.go`'s Cleanup section, the verb's long help, `PATTERN-fabric-boundary`, the `Cleanup` doc comment and the stale comment in `battencli/lifecycle_integration_test.go`.
   - Still true with no edit: the tent rule (`fabriccli/doc.go:205`), `roleguard_test.go:287` and the warning in `battencli/readoptstop.go:276`.
   - Not covered: the `--remote` flag help (F2), `PATTERN-pair-remote`'s review-pair rule (F1) and the shed driver guide's repair line (F3).
2. **`CleanupBranchEntry` gains `origin_only` and `remote_pending`**
   - Covered: the help text, and the `Deleted` and `ArchiveTag` semantics.
   - Not covered: the `RemoteKeptReason` doc comment (F4).
3. **Envelope key `origin_only_skipped_reason`:** covered in the help, `doc.go` and the CLI scenario. My searches found no other reader.
4. **`TeardownJob.OriginOnlyTip`**
   - Covered: the job reader (`RunTeardownChild` decodes the same struct), the core rules and the result.
   - The pending record and the re-run way forward (`cleanup --apply --remote`) still fit, since the re-run now finds the branch.
5. **`LedgerRun.Running`**
   - Covered: `FabricReplay.Runs` and its test.
   - Unaffected: the other consumer (`landing.go:180`) and the `endedLedger` fixture read only `Ended`.
6. **`CleanupRemoteWarp` gains a lookup parameter, and the `cleanupRemoteWarp` hook is removed:** the one caller is updated and no hook user is left.
7. **`dirtyUnlandedRemoteTip` gains `mergedHead`**
   - Covered: both callers, and the docs of `Action`, `Dirtiness` and `checkUnlandedRemoteTip`.
   - The task-delete path in `teardownchild.go` passes none, so it is unchanged.
8. **`openPRList*` constants renamed to `prList*`:** no old name is left.
9. **`mergeChangesNothing` and the cleanup body moved:** callers and the file-length ratchet are updated.
10. **`Topology.SetRunOwnerReader`:** wired at the only production `Cleanup` call. It is per `Topology`, like `SetInFlightProbe`, so the engine doc's list of process-wide seams needs no entry.
11. **PATTERN changes and commits:** my directive declares none. Both fix commits carry a `Root-Cause:` trailer naming the defect removed, and no departure trailer is present or needed.

**Findings**

**F1. MEDIUM, design. `internal/fabriccore/cleanup.go:145` (`OriginOnlyBranches`)**
- **Summary:** the new sweep can delete the reviewed author's records branch on origin, which `PATTERN-pair-remote` says no verb does for a review pair.
- **How it happens:**
  1. A review pair's local records branch carries the author's branch name.
  2. One sweep sets it aside locally and leaves origin alone.
  3. On the next `cleanup --apply --remote`, the same name on origin has no local branch and no live pair, so it is listed as origin-only.
  4. It is then archived and deleted, unless the author's entry has a run status or another machine owns it.
- **Evidence:**
  - `pattern/PATTERN-pair-remote.md`, "A review pair is never pushed": "no verb archives or deletes a branch on origin for it".
  - `internal/fabricengine/cleanup.go:196` returns for an origin-only branch before the review check.
  - `broadflows_test.go:637` says "origin's refs stay, the author's records branch included". That test sweeps once and sets no owner reader, so it never reaches the new path.
- **Fix:** keep such a branch, for example when a local set-aside tag of its slug exists. Otherwise state the new limit in `PATTERN-pair-remote`.
- **Caveat:** the goal lists a leftover "of a pair removed after its review was done", so the parent may want some of these deleted.

**F2. LOW, consistency. `internal/fabriccli/fabric.go:409`**
- **Summary:** the `--remote` flag help is stale. It says the flag deletes "each deleted branch's copy on the weft remote too" and "requires --apply".
- The flag now also deletes weft branches with no local copy, and without `--apply` it lists them.
- **Evidence:** the long help at `fabric.go:383-388` in the same command says so.
- **Fix:** reword the flag help to match.

**F3. LOW, consistency. `contracts/stencils/shed/shed-template-driver-guide.md:26`**
- **Summary:** the guide's repair for a "Stranded remote records branch" is `lym fabric cleanup --apply [--force] --remote`. The new rule skips an origin-only branch whose entry still has a run status, and prints no entry or reason for it.
- A driver repairing a halted run is in that state, so the command reports success and does nothing.
- **Evidence:** `cleanup.go` `CleanupEntries` skips on `RunStands`; `cleanuporiginonly.go` sets it from `running[slug]`; `boardengine/replay_test.go` shows `halted · Webster` reads as running.
- Such a branch was not reached before the diff either, so this is no regression.
- **Fix:** name `lym fabric remove &lt;slug&gt; --remote` in the guide for that case.

**F4. NIT, consistency. `internal/fabriclayout/verbresults.go` (`RemoteKeptReason`)**
- **Summary:** the comment says the copy was left "because it moved after the archive read its tip". An origin-only branch is kept because it moved since the listing, with no archive made.
- **Evidence:** `teardownchild.go` `originOnlyMoved` and the reason text in `TeardownResult`.
- **Fix:** add the origin-only case to the comment, as the diff did for `ArchiveTag`.

**Tool calls (5)**
1. Repository-wide search for old constant names, "local branches only" wording and unlanded-check readers: the manifest had no search of docs and tests for these.
2. Package docs of the fabric and teardown packages, the sandbox suite's cleanup passages and the batten code near them: only single grep lines were in context.
3. Search of four pattern files and of tests outside the core for the new names: not searched before.
4. `fabriccli/doc.go` tent section, the engine's seam doc, the role guard rows and the setter callers: one hop beyond the manifest.
5. Search of plugins, specs, stencils and pattern files for cleanup mentions: to complete the document set.

I created no throwaway repository.
