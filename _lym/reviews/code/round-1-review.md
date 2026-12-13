---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/release.go:234
    summary: The autonomy module still offers a draft labelled feature for release under the release-draft row's orch verdict; Go never asks the feature-note row, and only stencil prose holds the draft, against PATTERN-autonomy-table.
    fix: "In offerDrafts, make the offered closure (release.go:234-236) also ask the feature-note row: return false when bySlug[slug].Labels contains boardengine.LabelFeature and stopclass.Decide(stopclass.ActionFeatureNote, m.deps.Level(slug)) is not stopclass.VerdictOrch; keep the existing ActionReleaseDraft check otherwise. bySlug and boardengine are already in scope in that function. Extend the existing planOffers or offerDrafts test in internal/autonomyengine/release_test.go with one row: a draft labelled feature at full is not offered. Then either drop the now-redundant sentence in contracts/stencils/autonomy/autonomy-kind-draft-offer.md:11 or keep it as the orch's own rule; nothing else depends on it. Unverified: whether a project unit whose member carries the feature label should hold the whole project; planOffers asks offered per member, so a held member holds its project as allQualify does today."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/stopclass/actions.go:417
    summary: The orch-choice row text names lym tender approve, which does not exist; the operator-hands command the answer key names is lym tenter approve.
    fix: "In internal/stopclass/actions.go, in the ActionOrchChoice row text, replace `lym tender approve` with `lym tenter approve`. Make the same change in the orch-choice row of docs/overview.md:2546, which TestOverviewAutonomyTable_MatchesTheRenderer keeps equal to the renderer."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/triage.go#sweepCandidates
    summary: At full the sweep hands a research note at once to the triage agent, which makes it a darn or motif draft, so the research-note row's orch path (promote with profile research and release) never gets the note, and the follow-up note never renders.
    fix: "Add an exported LabelResearch = \"research\" beside LabelFeature in internal/boardengine/labels.go and use it for researchType in render.go. In internal/dobbyengine/triage.go add a NoteView method beside operatorKeepsFeature reporting whether the note carries LabelResearch and stopclass.Decide(stopclass.ActionResearchNote, stopclass.Reading{Level: note.Level, Read: true}) is stopclass.VerdictOrch, and skip such a note in sweepCandidates' first case. In the sweep case of internal/dobbyengine/triageagent_test.go (around line 395), give the positive note another uncovered label in place of research and add a research note to the notes that stay out. Update the sweep skip lists in docs/overview.md:2416-2417 and internal/dobbyengine/doc.go:933-934. In internal/heddleengine/board-policy.md's research bullet, say the orch finds such notes on its own reads of the board, since no triage line lists them. Unverified: whether NoteView carries depends_on; the skip need not test it, since the orch applies the row's depends_on condition."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: contracts/stencils/darn/darn-fragment-report.md:14
    summary: The follow-up-note instruction lives in the passage reportPassage renders only when darn.report_dir is set, so a research-labelled task on another profile or recipe files no note; the overview and darnengine doc claim every landed research task files one.
    fix: "Narrow the claims to what runs: in docs/overview.md:2360-2361, say a darn run whose profile sets darn.report_dir, such as profile research, files the note for a task labelled research and makes it wait on the task until it lands; make internal/darnengine/doc.go:33 say the same. Keep the stencil passage where it is. The research-note path in internal/heddleengine/board-policy.md already promotes with profile research, which sets report_dir (internal/runprofile/template.yaml:102-104)."
  - id: F5
    severity: MEDIUM
    class: design
    origin: handler
    location: contracts/orchrole/orch-role.md:99
    summary: The new bullet gives the orch-choice row every choice the orch would put to the operator, which on a literal read covers an option that is itself a step whose own row reads operator, such as feature-note, end-review or profile-or-project, so at full the orch may take a step its row keeps for the operator.
    fix: "In contracts/orchrole/orch-role.md, after the orch-choice bullet (line 99-101), add a bullet that an option which is itself a step another row covers takes that row's cell, so an option whose row reads operator stays the operator's whatever the orch-choice cell reads. In internal/stopclass/actions.go's ActionOrchChoice row text, after the task to file for it, add that an option another row covers keeps that row's cell, and carry the same text into the orch-choice row of docs/overview.md:2546."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/beamcli/doc.go:27
    summary: The beamcli package doc still says a bug, enhancement or feature note is covered at full whatever the key names, which the diff's triage change makes false.
    fix: "In internal/beamcli/doc.go:27, replace the sentence with: At `full`, a bug or enhancement note is covered whatever the key names, and a feature note is not covered while the feature-note row keeps it for the operator."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: contracts/orchrole/orch-role.md:296
    summary: The working rule that a question is never a go-ahead names only the release-draft and task-from-note rows, not the new feature-note row, which also leaves making and releasing a task to the operator.
    fix: "In contracts/orchrole/orch-role.md:296, add the feature-note row to the list, so the line names the `release-draft`, `task-from-note` or `feature-note` row."
---

### [BLOCKING] Feature drafts are offered for release with no Go check of the feature-note row

**Location:** `internal/autonomyengine/release.go:234`
**Issue:** `offered` asks only `ActionReleaseDraft`. That row's text now excludes drafts labelled `feature`, and `feature-note` reads `operator` at every level, closed to overrides. At `full`, the module still mails a feature draft to the orch as releasable, and only one sentence in `autonomy-kind-draft-offer.md:11` holds it back. PATTERN-autonomy-table says a site that acts on an action asks `Decide` and maps the verdict to its behaviour. The triage path is held in code (`operatorKeepsFeature`), but the release path is not. The code-affected-set lens raised the same defect.

### [MEDIUM] orch-choice names a command that does not exist

**Location:** `internal/stopclass/actions.go:417`
**Issue:** `lym tender` has `pause`, `resume`, `revive`, `status` and `reap` (`internal/tendercli/cli.go`), and no `approve`. The record's `## Idea` names `lym tenter approve`, as do `README.md:173`, `docs/tenter-network.md:109`, `docs/overview.md:784` and `internal/shuttleengine/doc.go:69`. All three lenses raised this.

### [MEDIUM] The research-note row cannot act: the sweep takes research notes first

**Location:** `internal/dobbyengine/triage.go#sweepCandidates`
**Issue:** At `full`, a note that triage does not cover is taken at once by the sweep. The diff's own sweep test keeps `research-note` in the listing, with recipe `motif` (`triageagent_test.go:413-419`). The triage agent therefore drafts it before the orch can promote it with profile `research`, as `board-policy.md` asks. A task made that way also carries no `report_dir`, so it files no follow-up note. The code-scope lens raised the same gap as scope.

### [MEDIUM] The follow-up note reaches only darn runs with a report directory

**Location:** `contracts/stencils/darn/darn-fragment-report.md:14`
**Issue:** `reportPassage` returns "" for an empty `darn.report_dir` (`internal/darnengine/spec.go:245-247`). The overview line "A landed task labelled `research` files one follow-up note" and the darnengine doc state it unconditionally. Also, the writer files the note during the run, not after landing. This merges the correctness lens's finding 4 and the affected-set lens's F5.

### [MEDIUM] A choice can swallow a step whose own row reads operator

**Location:** `contracts/orchrole/orch-role.md:99`
**Issue:** The bullet "A choice among the options you would put to the operator … are the `orch-choice` row's" matches exactly the steps an `operator` cell makes the orch put to the operator. The record means a row to look up first, with `orch-choice` for choices and for uncovered steps. Nothing says that an option which is itself a covered step keeps its own row. Read literally, at `full` the orch could take a feature-note or end-review step by framing it as a choice.

### [MEDIUM] beamcli package doc still lists feature notes as covered at full

**Location:** `internal/beamcli/doc.go:27`
**Issue:** The diff changed `triage.go` and the other descriptions of it, but left this one, which now contradicts the code.

### [LOW] The orch's go-ahead rule omits the feature-note row

**Location:** `contracts/orchrole/orch-role.md:296`
**Issue:** The list of rows whose operator cell needs an explicit go-ahead names `release-draft` and `task-from-note` only. `board-policy.md` carries the feature rule, so the gap is in the role's own list.

## Rejected

- The scope lens's partial-build finding on `orch-choice` (G2) is the same defect as F2, the command name, and is merged there.
- Blast radius `orch` against the dobby triage change: the triage change only narrows what lym's own triage takes, and no record format changes, so neither `two-way` nor the blast radius is shown wrong.

## Focus departures

None. Each focus entry was driven:
the tender/tenter question is F2;
the triage-coverage statements are F6, every other copy having been checked by the affected-set lens;
the feature paths are triage and sweep (held by code), draft release (prose only, F1) and orch by hand (prose, board-policy and role-triage);
the research-note reachability is F3;
the follow-up passage's reach is F4, the writer's board writes being permitted, since darn-template-write already has it set depends_on, and a rerun rewrites the same slug;
the orch-role wording is F5, with the unread and off/halts cases coming out as operator through the row's cells.
