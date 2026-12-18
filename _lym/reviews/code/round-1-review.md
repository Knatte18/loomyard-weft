---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: internal/beamcli/dobbytriage.go:106
    summary: A triage line's waits judge a started run by its recorded touches alone, never by its branch and plan paths, so a running task with no touches falls back to the label chain the board entry sets out to end.
    fix: "Move the reader `runPathsReader` (with `branchChangedPaths` and `planTargetDirs`) out of `internal/boardcli/touches.go` into a package that both `boardcli` and `beamcli` can import, such as `internal/hubboard`, which `boardcli` already uses for the board config. Unverified: that `hubboard` can import `fabricengine` and `planparser` without an import cycle; if it cannot, pick another shared package. In `triageNotes` (internal/beamcli/dobbytriage.go), build a reader from `prime` and take `other`'s paths from it when `boardengine.IsRunStatus(other.Status)` and it returns any, otherwise from `other.Touches`, as `Board.expectedPaths` does. Drop the doc clause \"and a started run's paths are not read for them\" (dobbytriage.go:11). In `_lym/landing/summary.md`, drop the design decision that triage note waits never read a run's paths because that read needs the board command's hub location: `triageNotes` holds `prime`, the hub's location."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/autonomyengine/release.go:350
    summary: The draft-offer line the orch reads still says a task "shares a module label with" its waits, though the waits are now chosen by path overlap and the stencil reads them as overlapping tasks.
    fix: "In `offerLine` (internal/autonomyengine/release.go:350), word a wait as `<slug> overlaps <waits>, which run or stand released`, and update its doc comment at release.go:339 to match. Update the assertion in internal/autonomyengine/release_test.go:300 to the new literal wording, and the `blocked shares a module label` check at release_test.go:296. Unverified: that the updated test still fails once `offerLine` drops the waits."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: handler
    location: contracts/specs/beam-triage-spec.md:62
    summary: The triage spec tells the agent to set the missing touches of a task it waits on, but most of those tasks lie outside its listing, and the triage guard refuses any write to them.
    fix: "In contracts/specs/beam-triage-spec.md, replace the two lines \"That is a prompt to fill `touches`, not a chain:\" and \"set the missing `touches`, then keep the wait only where the paths meet.\" with this rule. Set the missing `touches` of your own task. Where the other task records none, keep the wait, since you cannot write a task outside your listing. Name that task in your report so the orch fills its `touches`. The guard that refuses the write is `triageOutsideRefusal`, reached from `judgeTriageChange` (internal/boardengine/triageguard.go)."
  - id: F4
    severity: MEDIUM
    class: consistency
    origin: handler
    location: contracts/stencils/autonomy/autonomy-kind-draft-offer.md:26
    summary: The draft-offer stencil tells the orch to compare touches through `lym board get` and to read a name as label-only where either task records none, but a started run is judged by its branch and plan paths, which `lym board get` never shows.
    fix: "In contracts/stencils/autonomy/autonomy-kind-draft-offer.md, make the two lines \"Compare the `touches` of a task the line names with the draft's, with `lym board get`.\" and \"Where either records none, the name rests on a module label alone.\" exempt a task whose status is a run status. Such a task was named on its run's own paths, and the orch adds it without comparing touches. The rule stays for every other task."
  - id: F5
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: internal/boardcli/touches.go:306
    summary: "`planTargetDirs` reduces each plan card target to its directory, so a run whose card names one file overlaps every task that touches any file in that directory, wider than the record's targets its plan cards name."
    fix: "Add an exported function to `internal/planparser`, beside `CardTargetDirs` in targetdirs.go, that returns each card target's own slash-separated path: the file a path or glyph names, or the directory itself. It skips Uses and gives a Rename's New side, as `CardTargetDirs` does. Call it from `planTargetDirs` in place of `CardTargetDirs`, still leaving out `.`. Rename `planTargetDirs` to `planTargetPaths`, and correct the doc comments of `runPathsReader` and `planTargetDirs`, which say directories."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/autonomyengine/release.go:78
    summary: Several docs and help texts still define the waits as tasks sharing a module label, and the run-lock doc omits touches from its uncompared fields.
    fix: "Reword each of these to the chaining rule: tasks that overlap by paths, or by a shared module label where either has none. (1) The `Waits` doc comment at internal/autonomyengine/release.go:78. (2) The `lym board release-offers` help at internal/boardcli/releaseoffers.go:36. (3) The package doc at internal/dobbyengine/doc.go:917-918. (4) docs/overview.md:1162-1163 and 2728. Also add Touches to the list of fields `scopeChanged` never compares, in its doc comment at internal/boardengine/runlock.go:224-225."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/boardcli/touches.go:280
    summary: "`runPathsReader` and `branchChangedPaths` drop every read error without a log, including the `ReadOriginFor` error that names `lym fabric reconcile`, so a broken pair falls back to touches or labels and nothing shows why."
    fix: "In `runPathsReader` and `branchChangedPaths` (internal/boardcli/touches.go), log each error other than a missing worktree or a missing origin record with `logger.Warn`, naming the task slug and the cause, then return as now. A missing worktree is the `os.Stat` miss, and a missing origin record is `found` false. `boardcli` already reaches `internal/logger` through its imports. Unverified: whether `logger` is imported in this package today; add the import if not."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-correctness
    location: internal/boardengine/triageguard.go:242
    summary: A triage strand's touches change on a task that is no longer a draft is refused as a change to its depends_on.
    fix: "In `judgeTriageRelease` (internal/boardengine/triageguard.go:241-243), replace the literal `depends_on` in the refusal with the changed field. Format it with `field` (\"cannot change the %s of %q, which is no longer a draft\") so a touches change names touches."
  - id: F9
    severity: LOW
    class: consistency
    origin: handler
    location: internal/boardcli/cli.go:50
    summary: The upsert help says a notice asks to chain siblings, but a notice judged on labels alone asks for touches and says not to chain.
    fix: "In the upsert command's Long text (internal/boardcli/cli.go:50), change the words `asks to chain siblings` to `names siblings to chain, or to give touches`, keeping the rest of the line. The change adds a few bytes against the Long byte cap that commit 8c4edcd trimmed for. Unverified: the cap's exact limit; shorten other wording in that Long if the cap test fails."
---

### [MEDIUM] Triage line waits ignore a started run's paths

**Location:** internal/beamcli/dobbytriage.go:106

**Issue:** The record's Design says the board judges a task whose run has started by the paths its branch changed against its parent and its plan targets, over its recorded estimate.
The sibling notice, the release offers and the audit apply this through `Board.expectedPaths`.
`triageNotes` compares `other.Touches` alone, and its doc comment says a started run's paths are not read.
A running task that predates `touches` records none, so every note sharing its module label takes a label-only wait on it.
That is the chain the board entry's Seen section describes.
The change description says the reason is that the read needs the board command's hub location.
`triageNotes` holds `prime`, the hub's location, so that reason does not hold.

### [MEDIUM] Draft-offer line still words waits as a shared module label

**Location:** internal/autonomyengine/release.go:350

**Issue:** `offerLine` writes `<slug> shares a module label with <waits>`.
`planOffers` now picks those waits by path overlap and falls back to labels only where a task has no paths.
The changed stencil says the line names "the tasks that overlap it".
The orch therefore reads a path overlap as a label match, and the stencil's label-only rule then tells it to fill touches rather than chain.
release_test.go:300 pins the stale wording.

### [MEDIUM] Triage spec asks the agent to write tasks outside its listing

**Location:** contracts/specs/beam-triage-spec.md:62

**Issue:** The release rule's waits include each released task named on the line, and tasks released since the line was sent.
Those tasks are not notes of the agent's listing.
The spec tells the agent to "set the missing `touches`, then keep the wait only where the paths meet".
`judgeTriageChange` refuses any write to an entry outside the listing through `triageOutsideRefusal`.
So the agent cannot follow the instruction for the other side.
It is then left to drop the wait or keep it with no rule, and dropping it can lose a real overlap.

### [MEDIUM] Draft-offer stencil compares touches where the board compared run paths

**Location:** contracts/stencils/autonomy/autonomy-kind-draft-offer.md:26

**Issue:** The stencil's first paragraph says a started run is judged by its own changed paths and plan targets.
The release rule then tells the orch to compare `touches` with `lym board get`, and to read a name as label-only where either side records none.
`lym board get` shows touches, never run paths.
Take a running task with no touches whose branch paths drove the wait.
The orch reads that wait as label-only, sets touches that the board then ignores for that run, and may drop a real overlap.

### [LOW] Plan targets reduced to directories

**Location:** internal/boardcli/touches.go:306

**Issue:** `planparser.CardTargetDirs` maps a path target to its directory.
A card naming `internal/boardengine/siblings.go` adds `internal/boardengine`, so the started run overlaps every task touching any file there.
The record asks for the targets the plan cards name.

### [LOW] Stale label wording in docs and help

**Location:** internal/autonomyengine/release.go:78

**Issue:** The `Waits` doc, the `lym board release-offers` help, dobbyengine's package doc and docs/overview.md still say waits share a module label.
The `scopeChanged` doc lists the fields a run lock never compares, and touches, which it never compares, is missing from that list.

### [LOW] Run-path read errors swallowed silently

**Location:** internal/boardcli/touches.go:280

**Issue:** Each failed read returns nil with no log, so a pair whose weft lost its lock directory, or whose git read fails, quietly falls back to touches or labels.
Nothing tells the operator that the reconcile the `ReadOriginFor` error names is due.

### [LOW] Release refusal names depends_on for a touches change

**Location:** internal/boardengine/triageguard.go:242

**Issue:** `case "depends_on", TouchesKey:` shares a refusal that always says "cannot change the depends_on", so a touches change on a released task is misreported.

### [LOW] Upsert help says every notice asks for a chain

**Location:** internal/boardcli/cli.go:50

**Issue:** The trimmed Long text says a notice "asks to chain siblings".
A notice on labels alone asks for touches and says not to chain on the label, so the help contradicts the notice and the skill.

## Rejected

- Run records in a task branch's diff: `_lym` and `.lym` are not tracked in the code store (`git ls-files` lists none), so `ChangedPaths` holds no bookkeeping that every run shares.
- Git and plan reads under the board write lock: `report` reads run paths only for a candidate sibling that already shares an added dependency, and a running task rarely waits on an open entry.
  `PlanReleases` reads each started run once a call. No hot path found.
- The recur help line losing "a task filed each period" (commit 8c4edcd): a trim the added `touches` line forces under the Long byte cap; the period values still read.
- No test of `runPathsReader` against a live run: the test-economy rule raises a missing case only when it broke before or guards something critical, and the change description says it was not run.
