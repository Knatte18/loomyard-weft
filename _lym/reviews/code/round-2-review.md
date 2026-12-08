---
verdict: APPROVED
prior:
  - id: F1
    status: resolved
    answer: "The net diff no longer touches internal/landingshed, internal/shedrun or internal/lymdirs: no keepDescription, KeepDescription or kept description path is left. battencli fills RunView.ChangeDescription from loomengine.LandingDirRel() and summaryparser.FileName, landNoticeLine names it with lym report landed --slug <slug> --extract <dir>, and the TestLandNotices rows expect that line. Commit 851c9e29 carries a Root-Cause trailer naming the real defect."
  - id: F2
    status: resolved
    answer: "orch-role.md's After landing section now excepts the Sketch line and the empty landing's line from the beam.land_notice sentence, and adds a bullet telling the orch to read the description through the named command and file what it reports on the board."
  - id: F3
    status: open
  - id: F4
    status: resolved
    answer: "ClassHandBack and ClassLanding in hubevents/event.go, LandNoticeState.Class in landnotice.go, the dobbyengine package doc and docs/overview.md all name the empty landing's line as a hand-back."
findings:
  - id: F1
    carries: F3
    severity: MEDIUM
    class: consistency
    location: internal/runprofile/template.yaml:97
    summary: "The arbiter's ruling on F3 accepts the gap but requires the change description's Design decisions bullet on darn.report_dir to be corrected, and _lym/landing/summary.md still has the old bullet. It says study runs that set darn.report_dir already get a passage and that this change covers the case where a run still ends empty. It does not say that the docs profile (internal/runprofile/template.yaml:96-98, writer only, no report_dir) sets no report_dir, so the passage never reached the reported docs-profile run. It also does not say that landing a study run's report as a file is left to a follow-up."
    fix: "Leave internal/runprofile/template.yaml unchanged, as the ruling accepts the gap. In _lym/landing/summary.md under ## Design decisions, replace the third bullet ('Study runs that set `darn.report_dir` already have a prompt passage...') with a bullet that says three things. First, the docs profile sets no `darn.report_dir`, so the existing prompt passage that tells a writer to commit its report as a file does not reach a docs-profile run like the reported one. Second, this change only makes such a run's empty landing reported, with its description findable. Third, making a bench or study run's report land as a file is left to a follow-up."
---

### [MEDIUM] The change description's darn.report_dir bullet still lacks the correction the ruling asks for

**Location:** `internal/runprofile/template.yaml:97`, with the fix in `_lym/landing/summary.md` under `## Design decisions`

**Issue:** The arbiter ruling recorded in the decision record accepts that this run does not make a study run's report land as a file.
It also says the fixer must correct the Design decisions bullet so it states that the docs profile sets no `report_dir`, that the existing passage therefore does not reach the reported docs-profile case, and that landing a study run's report as a file is left to a follow-up.
The bullet in `_lym/landing/summary.md` is the same as in round 1.
It still presents the `darn.report_dir` passage as covering study runs, says nothing of the docs profile, and names no follow-up.
`internal/runprofile/template.yaml` confirms that the `docs` profile's darn row is `{writer: "sonnet[medium]"}` with no `report_dir`.

## Rejected

- Focus 1, kept copy: the review range's net diff touches none of `internal/landingshed`, `internal/shedrun`, `internal/lymdirs` or `TestFinalize_RecordsWhetherTheLandedDiffIsEmpty`.
  A grep for `keepDescription`, `KeepDescription` and `kept/description` under `internal`, `cmd` and `pattern` finds nothing, so neither `PATTERN-run-records.md` nor `keptRecordPaths` needs an entry.
- Focus 2, notice line and imports: `landNoticeLine` appends the description's path and `lym report landed --slug <slug> --extract <dir>` when `ChangeDescription` is set.
  `dobbyreads.go` sets it to `_lym/landing/summary.md` from `loomengine.LandingDirRel()` and `summaryparser.FileName` on an empty landing.
  Both new `TestLandNotices` rows expect `emptyLandingKeptLine`.
  `reportcli/landed.go`'s help says `--extract` writes the run's landing among its records.
  `internal/battencli` already imports `loomengine` and `summaryparser` in `wire.go`, `dobbynotice.go` and other files, so the added imports create no cycle.
  `go build ./internal/battencli ./internal/dobbyengine` and `go vet ./internal/dobbyengine` pass.
- Focus 3, Root-Cause trailers: the trailer on `387bc0ba` and the one on `851c9e29` name the real defect.
  The trailer on `eff0c482` names a lost description, a defect that does not exist, and its copy was reverted.
  `851c9e29` restates the root cause correctly, and fixing `eff0c482` would mean rewriting a pushed commit, which the run forbids.
  This round can also raise a new finding only at BLOCKING, so it is not raised.
- Focus 4, orch role: the edited sentence names both lines that go whatever `beam.land_notice` reads, "Any other landing line asks for nothing" leaves room for the new bullet, and the bullet says what to do.
  Nothing contradicts it.
- Focus 5, the description's other claims: the claims that the writer row commits `_lym/landing/summary.md` and that the archive tag carries it match the extract verb's help and round 1's finding.
  No remaining sentence says the description was lost.
  The `two-way` door with blast radius `dobby` fits a change to notice text and classing that changes no record format another binary reads, since `RunView` is in-memory only.
