---
dispositions:
  - id: F1
    disposition: fixed
  - id: F2
    disposition: fixed-differently
    reason: "Every listed site that a registered field read reaches now reads through the reader, except cleanup.go:324 and 346 (`readPrimaryWeftFacts`, `listWeftBranches`). Those two helpers are reached from the pre-rule read at cleanup.go:93 and 114 and from destroy.go:833, 852, 860 and 1167, where no reader is in scope, so no reader parameter was given them, as the fix's own caveat asks."
  - id: F3
    disposition: fixed-differently
    reason: "The proposed assertion that an unlanded branch is kept on both sides is false: DiscardTaskBranch archives and deletes the branch whether or not it is landed (taskbranchdiscard.go:17-22). The test asserts the archive tag on origin and both refs deleted instead. It is a new subtest of the Remove test, since each existing subtest builds its own hub and the discard needs a pair whose Remove kept its task branch."
  - id: F4
    disposition: fixed
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed
  - id: F7
    disposition: disputed
    ground: premise false
    rebuttal: "go-git's config decoder merges repeated blocks of one name while decoding, so cfg.Raw never holds two subsections of one name and the old lookup already read a key set in an earlier block. A row reading a key from the first of two appended `[branch \"split\"]` blocks, and one from the last, both pass against the old lookup and against a lookup that takes only the last block. The proposed walk was made and then reverted; the two rows stay as a pin of git's merge behaviour."
    evidence:
      - /home/knatte/go/pkg/mod/github.com/go-git/go-git/v5@v5.19.1/plumbing/format/config/decoder.go:29
      - /home/knatte/go/pkg/mod/github.com/go-git/go-git/v5@v5.19.1/plumbing/format/config/section.go:69
      - internal/gitrepo/remote_integration_test.go:156
  - id: F8
    disposition: fixed
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed
---

# Burler fix, code round 1

## Changes

- **F1, F2** (`2c80dc13b`, `5846ae2be` is F6's).
  `snapshotReader.branchExists` now has callers.
  The moved verbs' field reads take the reader and read through it:
  `add.go` (`readBranches`, `readStores`, `readHead`),
  `checkout.go` (`readTarget`, `readBranches`, `refuseTargetAnchorChange`, `targetWeftTip`),
  `remove.go` (`readCommitted`, `readRecordsTip`),
  `reconcile.go` (`readNextPair`, `reconcileWarpBinding`),
  `remoteteardown.go` (`localOrFetchedBranchTip`).
  A branch tip read is `reader.branchTip`, an existence read `reader.branchExists`, and any other handle `reader.repo`.
  `readBranchFrom` is `readBranch` over a handle the caller holds.
  `checkout.go` lost its `gitrepo` import.
  Runners, the pre-rule reads and the shared helpers `localBranchTip`, `localBranchExists`, `inspectPair`, `recordTrailerSHA`
  and `checkedOutBranch` are unchanged: each is reached from a runner or from a caller with no reader in scope.
- **F6** `readFields` appends the parts of a field's joined error one by one, through `errorParts`, which `onlyFieldReadErrors` also uses.
  No test: the defect is latent while every reader holds nil stores.
- **F3** `TestRemove_ArchivesTheRecordsTipAndTearsThePairDown` gains the subtest `DiscardsAnUnlandedTaskBranchUnderAnArchiveTag`.
  Red-checked: with the local tip read removed from `discardSteps.reader`, it failed on the missing archive tag, the surviving local branch and `LocalDeleted = false`.
- **F4** `SetTakeoverBeforePushHookForTest` in `export_test.go`, and the non-parallel `TestTakeOverRun_LandsTheEntryOnATipPushedWhileItsPushWasRejected`.
  It pushes a commit to both records branches before each of the first two landing pushes, and asserts the entry sits on the last pushed commit and `Retries = 3`.
  The prime's records branch is given an upstream, which its landing retries over.
  Red-checked: with `FieldTakeoverBranch` registered as a plain field, with `FieldTakeoverRetry` registered as a plain field, and with both, the test hangs and the gate's CPU watchdog kills it at two minutes, exit 1.
  It is a hang, not an assertion failure.
- **F5** `LocalConfig` returns `r.Config(key)` when the go-git read fails with `git.ErrUnknownExtension`; its doc says so, and that git also reads global and system config.
- **F10** `LocalConfig` refuses a key whose last part is empty.
  Red-checked: with the `dot == len(rest)-1` test removed, `TestLocalConfig/a_key_with_an_empty_last_part` failed with `error = <nil>; wantErr true`.
- **F8** `doc.go` names each lock a verb waits on, as the `broadlocks_test.go` header does.
- **F9** `_lym/landing/summary.md` carries the proposed sentence on `LocalConfig`'s callers; `lym loom validate-description` answers ok.
- Commits: `2c80dc13b` (F1, F2), `5846ae2be` (F6), `ec4c79ef0` (F3), `07fc653be`, `959081763` and `f94257751` (F4), `10ec4d93e` and `d8cb17372` (F5, F7, F10; F7 reverted),
  `c4f85fce4` (F8), and five self-check commits `ccc1809d4`, `0bb8f6bcc`, `765a2dc55`, `59af4efcf` and `e5f42f120`.
  The summary file under `_lym` is not committed.
- Gate repair: five comments added this round were re-broken at sentence boundaries, one sentence per line:
  `export_test.go` (file header and the hook setter's doc), `reconcile.go` (`readBranchFrom`), `remove.go` (`readRecordsTip`)
  and `remote.go` (`LocalConfig`).
  A second gate pass found the `export_test.go` header's list still wrapped across lines, so it is now three sentences.
  No code changed.
- The repeated-block rows of `TestLocalConfig` pass against the old lookup too, so they are not red-checked as covering new code.
- Gates after the last change: tier0 and tier1 over `internal/fabricengine`, `internal/gitrepo` and `cmd/lym` pass.
  The first run of the new tests was over the builder-call cap by one `gitkit` call; the takeover test now asserts through `refAt`.

## Self-check

Every fork returned a report; no fork is "no report".

- fix-code-correctness, LOW, `LocalConfig` doc contradicts its fallback: fixed, the doc names the global and system config the fallback reads.
- fix-code-correctness, LOW, `FieldTakeoverRetry` cursor not pinned: fixed by running the red-check for it alone; it hangs as the branch cursor does.
- fix-code-correctness, LOW, a missing local branch no longer errors in `readRecordsTip`: fixed, a missing branch is again an error there.
- fix-consistency, MEDIUM, `doc.go` names one test seam: fixed, it names the takeover landing's push hook too.
- fix-consistency, LOW, `export_test.go` header omits the new hook: fixed.
- fix-consistency, LOW, the change description says `LocalConfig` runs no git process: fixed, it names the fallback.
- fix-consistency, LOW, `doc.go:755-757` families and the non-parallel test: disputed, premise false; the fork's own text says both tests fit the families, and the paragraph makes no claim about parallelism.
- fix-proposal, LOW, F5 fallback widens what is read: fixed, merged with the correctness lens's doc finding.
- fix-proposal, LOW, F2 missing branch no longer errors: fixed, duplicate of the correctness lens's finding.
- fix-affected-set, MEDIUM, unlisted `clone.go:297`, `353`, `382` and `remove.go:880`, `902`: disputed, premise false.
  `clone.go:353` and `382` run in the runner at `cloneflow.go:409`; `remove.go:880` runs in `recordTrailerSHA`, called from the commit runner at `remove.go:798`;
  `remove.go:902` and `inspectPair` (`remove.go:643`) are shared with `pairbranch.go:164`, `175` and `originreconcileended.go:108`, which hold no reader;
  `clone.go:297` already falls back to git on a non-files ref storage at `clone.go:292`.
- fix-affected-set, LOW, `remoteteardown.go:285` and `336` open their own handle beside `317`: fixed, both use `r.reads.repo`.
- fix-affected-set, F1 and F6 searches: no finding.

## Disputed

- F7, premise false: go-git's decoder merges repeated blocks of one name, so the old lookup already read a key set in an earlier block.
  Evidence is in the frontmatter.

## Deferred

None.

## Rulings

None reached this round.
