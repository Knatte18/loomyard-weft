```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, I traced what reads, asserts or describes the changed thing, and checked whether the diff leaves any of it wrong.

**Per change: the set I found, and whether it is covered**

- **Close-Window row (recipe, `NameCloseWindow`)**
  - Covered:
    - recipe and coverage-guard tests;
    - `cancel.go` `childReachedParent`;
    - `pairteardown` `runread.go` and `runread_test.go`;
    - `overview_test` stage number "8. Land" and the `docs/overview.md` stage example;
    - `drive.go` arbiter recipe string;
    - the lifecycle integration test's Step and command-row stepping.
  - Already correct without an edit:
    - `overviewState` reads it as started and not landing, through `RowsBeforeRunShed`;
    - `commitstatus.go`;
    - `preGoto` (target is not Land or Teardown);
    - `battenHandBackNotice` (a Command row is always Done);
    - `reportengine/wakes.go` `EpisodeRows`;
    - `fabriccore/endedrun.go` landing rows;
    - `dobbyengine` `producerRunShed`;
    - `arbiterstop`;
    - `contracts/orchrole/orch-role.md` (names only Land and Teardown failures).
  - Not covered:
    - `docs/overview.md`'s batten paragraph at lines 2190–2197 (F1);
    - the `battenPreRun` doc at `arm.go:786` (F2).
- **Keys `batten.close_window` and `close_window_command`**
  - Covered: `ConfigSpec` categories, `template.yaml`, `config_test`, `configreg_test` local-denied list, `commandRowKeys`, `battenshed/doc.go`, `docs/overview.md:2061–2063`.
  - `configreg/runsettings_test.go` only pins `open_ide_command` as an example, so nothing there is forced.
- **Window reopen predicate (`window.go`)**
  - Covered: `reopen_window_test.go`, `battenshed/doc.go`, `docs/overview.md:2063`.
  - Not covered: `arm.go:786` (F2) and `docs/overview.md:2195–2196` (F1).
- **`FrictionHandOff` seam on `LandDeps`**
  - Covered:
    - every file that carries `//lym:seam internal/battenshed#LandDeps` also carries the `FrictionHandOff` marker (grep found none missing);
    - `loomcli` `intentionallyNil`;
    - `envkit` `FullEnv` and `nilLegal`.
  - `landEntry` does not require the seam, which is consistent with a nil `Copy` handing nothing on.
- **`acquirePolled` refactor (label in reasons)**
  - The land-lock reasons are unchanged: they still read "land lock failed…" and "the land lock".
  - `PauseHonouredPrefix` readers (`drive.go`, `arbiterstop`) still match the friction-lock pause, so a pause there sends no notice. Covered.
- **`runMarkerSuffixes` plus the `-friction-handed` mark**: `ClearRunMarkers` and its test iterate the slice. Covered.
- **`lymdirs` hub friction constants**: `lymdirs/doc.go` and the `PATTERN-lym-files` cache list are updated. Covered.
- **`friction.CopyNotes`**:
  - Covered: `friction/doc.go` and `PATTERN-run-records`' background sentence.
  - The record's Constraints asked to reword the rule to "deleted". It is not a measuring stick, my directive declares no PATTERN changes, and the summary names the choice. No finding.
- **`lym reed detach` and `DetachClients`**:
  - Covered: `reedcli/cli.go` pre-run skip list, `reedcli/doc.go`, `attach.go` file header, `probe.go` optional list.
  - `docs/overview.md:728`'s reed verb list is not exhaustive (it lacks `window` too), so no finding.
- **`termwindow` claim**: `docs/overview.md:2199`'s wording ("which includes an operator detach and an ended pair session") still agrees. Covered.
- **`lym batten run` help (`cli.go`)**: the Close-IDE reason is missing (F3).
- **Commit messages**: the range carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailers, and none is needed. No finding.
- **Declared PATTERN changes**: my directive declares none. No finding.

**Findings**

- **F1** — LOW, consistency, `docs/overview.md:2194-2197`.
  - The batten paragraph still says the Open-Window, Seed-IDE and Open-IDE rows own the terminal window, and that a run resumed past Open-Window reopens it whenever no client is attached.
  - After this diff, Close-Window closes the window, and no resume at Close-Window or a later row reopens it while `batten.close_window` is on.
  - The new sentence at line 2063 sits in another paragraph and leaves this one unqualified.
  - Evidence: `docs/overview.md:2194-2196` against `internal/battencli/window.go:35-38,99-103`.
- **F2** — NIT, consistency, `internal/battencli/arm.go:786-787`.
  - The `battenPreRun` doc still says `reopenWindow` reopens the window "when no client is attached, unless --no-reopen is set".
  - It omits the window-closed case that the diff added to `reopenWindow`.
  - Evidence: `arm.go:786-787` against `window.go:25,35-38`.
- **F3** — MEDIUM, design (wording criterion), `internal/battencli/cli.go:397-403`.
  - Acceptance criterion 4 asks `lym batten run`'s help to describe why no Close-IDE row exists.
  - The new help covers Close-Window and Land's hand-off, then defers to the package doc. It never mentions Close-IDE.
  - A grep for `Close-IDE` in `cli.go` found nothing; only `docs/overview.md:2064` carries it.
  - Evidence: the diff at `004-internal-battencli.diff:113-119`, plus the grep output in the manifest reading.

**Tool calls**

1. A grep of the seam-marker files for the missing `FrictionHandOff` marker, row mentions in md and yaml files, and files naming `open_ide_command`. My context lacked the full set of seam-marker files and the non-Go docs and stencils.
2. A grep of `runsettings_test`, the overview's key lines, stencils naming rows, `EpisodeRows` and `RowsBeforeRunShed` users, and the arbiter-recipe text. My context lacked these readers.
3. A read of `docs/overview.md` lines 2118–2145 and 2190–2200 and `orch-role.md` lines 105–112. My context did not hold those paragraphs' text.

I created no throwaway repository.
