# Card 1 — kept-directory

**Create:**
- `plan:internal/lymdirs#KeptDirName` -> `const KeptDirName = "kept"`
- `plan:internal/lymdirs#KeptAsksDirName` -> `const KeptAsksDirName = "asks"`
- `plan:internal/lymdirs#KeptLandingFixerDirName` -> `const KeptLandingFixerDirName = "landing-fixer"`
- `plan:internal/shedrun#KeptDirRel` -> `func KeptDirRel() string`
- `plan:internal/shedrun#KeptDir` -> `func KeptDir(l *lymcwd.Location) string`

**Edit:**
- `internal/loomcli#statusCommitPathspec`
- `internal/loomcli#commitRunStatus`
- `internal/loomcli#landingDeps`
- `internal/loomcli#TestStatusCommitPathspec`
- `internal/loomengine#PathsOutsideRunRecords`
- `internal/loomengine#TestPathsOutsideRunRecords`
- `internal/fabricengine#seedWeftArtifactExcludes`
- `internal/fabricengine_test#TestCommitWeft_SeedsFabricArtifactsOnlyAndIsIdempotent`
- `internal/fabricengine_test#TestCommitWeft_MachineLocalArtifactsNeverEnterWeftTreeAtNestedAnchor`
- `internal/shedrun/doc.go`

**Extends:**
- `docs/overview.md`

**Uses:**
- `internal/shedrun#HoldsFile`
- `internal/shedrun#UsageDirRel`
- `internal/loomengine#LoomReviewsDirRel`
- `internal/lymdirs/doc.go`
- `internal/loomcli/doc.go`
- `internal/fabricengine/doc.go`

**Intent:** D1: one tracked directory under the run's `_lym/` holds every kept copy, outside the reviews root, inside the status commit and the run-records set, with its atomic writers' temp files excluded.

- `internal/lymdirs/dirs.go` declares `KeptDirName` (the directory under a worktree's `_lym` holding the run's kept records: the asks copies, the landing fixer reports, the landing record and the index row), and its two subdirectory names `KeptAsksDirName` and `KeptLandingFixerDirName`, each with a doc comment saying what it holds.
- `internal/shedrun` gets `KeptDirRel()`, the join of `lymdirs.LymDirName` and `lymdirs.KeptDirName` (shaped like `UsageDirRel`), and `KeptDir(l)`, `l.AnchorPath()` joined with it. They sit beside the usage accessors in `usage.go` or a new `kept.go` of the package. The package doc's list of the paths the package declares (`internal/shedrun/doc.go`) adds the kept directory beside the usage directory.
- `docs/overview.md` gains a `_lym/kept/` row in its artifacts table, saying it holds a run's kept records (the asks copies, the landing fixer reports, the landing record and the index row), and its exclude passage names the kept directory's `.tmp-*` exclude line beside the records repository's `.lym/` exclude.
- `statusCommitPathspec` appends `shedrun.KeptDirRel()` when `shedrun.HoldsFile(shedrun.KeptDir(location))`, after the usage directory entry, so every transition stages the directory whole. Its doc comment gains the kept directory in its list.
- `commitRunStatus`, the commit behind Finalize's `CommitStatus` seam and behind `LandLocally`'s `recordHeldLanding`, stages `shedrun.KeptDirRel()` beside the status file when `shedrun.HoldsFile(shedrun.KeptDir(l))`. So the records commit a landing holds back carries the landing record and the index row card 7 writes, and every transition's commit made through it carries the kept copies. Its doc comment, and the `CommitStatus` closure's comment in `landingDeps` that names the pathspec, say so.
- `PathsOutsideRunRecords` adds `shedrun.KeptDir(l)` to its records directories, and its doc comment names it, so a kept file never counts as a dirty path that stops a halted child's re-step.
- `seedWeftArtifactExcludes` seeds a third line, `**/` + `lymdirs.LymDirName` + `/` + `lymdirs.KeptDirName` + `/**/.tmp-*`: the `.tmp-*` names `fsx.AtomicWriteBytes` gives its temp files in the target's directory, under every anchor, since an exclude pattern resolves against the worktree root and `_lym` can sit below an anchor subdirectory. The line goes through `fabriccore.WithExcludeLines` as the other two do; its doc comment names it. It is seeded at junction wiring and in `ensureWeftLockDirAt`, which every records commit takes before staging, so wired and adopted pairs get it before any stage of the kept directory.

Tests:
- `TestStatusCommitPathspec` (tier 0) gains a `wantKept` flag and a row whose setup writes a file under `shedrun.KeptDir(loc)`, expecting `shedrun.KeptDirRel()` after `UsageDirRel`; a row with an empty kept directory omits it (the existing all-absent row covers that). Adds under 0.1 s to a tier0 run.
- `TestPathsOutsideRunRecords` (tier 0) adds two paths under `shedrun.KeptDir(l)` to its input, `asks/asks.json` and the temp name `asks/.tmp-1`, which the expected output leaves out: neither a kept file nor its temp file is a dirty path outside run records (D1's criteria). Adds under 0.01 s.
- `commitRunStatus`'s staging of the kept directory is reached by card 7's `TestFinalize_IndexRowOverRealParents`, whose rows read the index row from the records commit the landing holds.
- `TestCommitWeft_SeedsFabricArtifactsOnlyAndIsIdempotent` (tier 1) adds the new line to `wantLines`.
- `TestCommitWeft_MachineLocalArtifactsNeverEnterWeftTreeAtNestedAnchor` (tier 1) also writes `<anchor>/_lym/kept/asks/.tmp-123` and `<anchor>/_lym/kept/asks/asks.json`, and asserts `git ls-files` tracks the `asks.json` and no `.tmp-` entry, and that `git status --porcelain` shows no `.tmp-` entry: a temp file is neither staged by a commit of `_lym` nor reported as dirt, at a nested anchor (D1's two criteria).

**ImpactSummary:** Four existing functions in loomcli, loomengine and fabricengine each gain one entry, and one wiring comment follows; the one exclude-line assertion and two path tables change with them; shedrun's package doc and `docs/overview.md` name the kept directory; no caller's signature moves.

**Commit:** 1: Keep a tracked kept directory under _lym, staged by the status commit
