```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each changed symbol, message, file shape and behaviour, I traced its affected set and checked whether the diff leaves any member wrong.

**Per change: the affected set, and whether it is covered**

- **`createCirclingDecision`: temp file plus `os.Link` publish.** Covered.
  - The callers (`RecordCirclingDecision`, `recordAutoAccept`, `recordAutoContinue`) keep their `ErrCirclingDecided` contract: `circling.go:180-190` and `circling.go:198-218`.
  - The temp name `.round-N-circling-decision.md.*.tmp` matches none of the run-directory scans: `parseRoundFileName` needs the `round-` prefix (`round.go:145`), `ParseRoundReviewName` needs the review prefix and suffix (`burler.go:55`), and `SegmentRan` only stats fixed names (`archive.go:112-135`).
  - Rule `pattern/PATTERN-lym-files.md:145-161` (no `os.Link` outside `fslink`) is met through the allowlist it describes. The new entry in `internal/fslink/linkcalls_enforcement_test.go:26` admits only `circling.go:os.Link`, and its reason names the obstacle (fslink makes only symlinks and junctions).
  - The background lists only `tools/deploy` by name and is not an exhaustive list, so no doc edit is forced.
- **`settleCirclingAccept` → `fsx.AtomicWriteBytes`.** Covered. The temp name `.tmp-*` matches no parser above.
- **`writeRecordJSON` → `fsx.AtomicWriteBytes`, with the explicit `MkdirAll` dropped.** Covered.
  - `AtomicWriteBytes` creates the directory itself (`fsx.go:53`).
  - The `sheddriver` import allowlist is updated (`seam_enforcement_test.go:22`).
  - Temp files are regular files, and `ListTacklerAttempts` reads only directories (`tacklerrecords.go:106`).
- **`ListTacklerAttempts` now skips a directory with no `attempt.json`.** Covered.
  - Callers are `tackler.go:129` `Settle`, `NewestTacklerAttempt` (`tacklerrecords.go:127`), `loomcli/drivewiring.go:478` and `battencli/drive.go:359`. None of them depends on the error for an attempt-less directory.
  - The doc is updated (`tacklerrecords.go:91-95`), and the test is reworked (`tacklerrecords_test.go:89-99`).
  - `ReadTacklerAttempt` still errors on a missing file, which is a separate contract and consistent with the change.
  - The search turned up `loomengine/arbiter.go:128`, which carries the same "no readable attempt.json is an error" wording. It belongs to the arbiter's own lister, which the diff does not touch, so it is not part of the affected set.
- **`ReadMergeRecord` message and the `ErrMergeRecordUndecodable` sentinel.** Covered.
  - No caller or test string-matches the old "decode merge record" text (search over `*.go` and `*.md`).
  - The callers listed below treat any error alike, so their behaviour is unchanged:
    - `parentalign.go:47`
    - `parentmerge.go:192`, `parentmerge.go:213`
    - `finalize.go:1328`, `finalize.go:1371`
    - `finalize_preverify.go:146`
    - `gatecli/failurereport.go:233`
    - `loomcli/subjects.go:123`
    - `entries_dependencyawait.go:135`
  - `mergerecord_test.go:69` asserts only that an error is returned.
- **The dependency-await `AlignTip` seam and its doc (`entries_dependencyawait.go:36`).** Covered. No spec or stencil quotes the old "none is readable" wording; the one hit, `landingshed/parentalign.go:29`, is unrelated.
- **`ConsumeAttempt` doc and mark rollback.** Covered.
  - Its callers, `battencli/drive.go:671` and `loomcli/arbiterconsume.go:22`, only pass the error on.
  - The `Admitted` wrapper keeps `base.Admitted`.
- **`shedengine` docs (`doc.go`, `run.go` `Run`).** Covered.
  - Related docs elsewhere: `shedengine/producer.go:22` says "It persists nothing: no history entry, no status write and no activity". That still holds for the Yield outcome itself, since the resume write comes before the call and is a separate write.
  - The `loomshed/doc.go:162` and `battenshed/innerrun.go` "persists nothing" lines concern their own records and are not contradicted.
  - `runfsm/state.go:141` maps states and is unaffected.
  - Cancelled is written only by `shedrun/intents.go:60`, outside `shedengine`, which bears out "Shed itself never writes cancelled".
- **`stepRecorder.begin` / `write` → `writeFileAtomically`.** Covered.
  - Readers match suffixes: `.inflight.json` at `steprecord.go:109` and `:158`, and `.json` by an exact `Stat` at `steprecord.go:113`, `:192`, `loop.go:628` and `loopwait.go:732`.
  - Temp names end in `.tmp`, so no reader picks one up.
- **New kit `internal/testkit/fsizekit`.** Covered.
  - The `testkit` enforcement scan rules (no `*cli` imports, no spawning imports) are met: the kit imports stdlib only.
  - Its importers are all `_linux_test.go` files, so a non-Linux build never needs the package.
- **Declared PATTERN changes.** None are declared in the directive, so nothing is checked.
- **Commit messages.**
  - The `Root-Cause:` trailers name the defects the diff removes.
  - The skip of an attempt-less directory is stated in commit `0a5027e`'s body and in `1bc0e01`'s `Loosened-Check:` trailer.
  - No `Pattern-Departure:` trailer is needed: the `os.Link` admission goes through the rule's own allowlist mechanism.

**Findings:** none within this lens.

**Outside this lens**, a note for the scope lens or the handler: `internal/sheddriver/tacklerconsume.go:21-22`, `ConsumeTacklerAttempt`, has the same pattern the arbiter fix removes. It writes the applied mark in `Admit`, and its doc says "The mark and the move therefore land under one hold of the status lock." The goal names only the arbiter, and the diff leaves this one unchanged.

**Tool calls**
1. A grep across `*.md`, `*.go`, `*.yaml` and `*.tmpl` for the old and new wording (merge-record message, tackler-listing doc, yield and persisted-state docs, `os.Link` rule mentions, mode expectations). My context lacked these repository-wide doc and test hits.
2. The run-directory name parsers (`parseRoundFileName`, `ParseRoundReviewName`, `ArchivedRunDirSegment`) and `tacklerconsume.go` lines 15-30, to confirm the temp names match no parser. The manifest held only the parsers' call sites.

I created no throwaway repositories.
