---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: contracts/stencils/gatefix/gatefix-body-card.md:26
    summary: The card fixer body restates the commit rules that gatefix-fragment-commit-rules owns (the fix subject rule and the word-for-word line about never committing a path under _lym) instead of including them, breaking PATTERN-one-job-text, and so the card fixer's new fix commits miss the fragment's Pattern-Departure trailer rule.
    fix: "Move the first two bullets of contracts/stencils/gatefix/gatefix-fragment-commit-rules.md (the `fix: <summary>` subject rule with its `Never commit a path under _lym` line, and the `Pattern-Departure:` trailer rule) into a new fragment, such as gatefix-fragment-commit-subject.md. Include that fragment with {{template \"gatefix-fragment-commit-subject\"}} at their old place in gatefix-fragment-commit-rules.md, and register it wherever the stencil registry and contracts/stencils/markers_test.go list the gatefix fragments (unverified: the exact registration sites in contracts/stencils/stencils.go were not read). In gatefix-body-card.md, delete the lines `Commit it as its own commit with a fix: <summary> subject.` and `Never commit a path under _lym.`, and include the new fragment after the bullet that says which edits the fixer commits. Keep the card's own rules in the body: commit only edits outside the fork's uncommitted diff, stage them by path, and leave edits inside that diff uncommitted. Do not include the whole commit-rules fragment, because its clean-worktree bullet contradicts the card's leave-uncommitted rule."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/detachfixer.go#settleLiveFixer
    summary: The uncommitted-outside-card-work check runs only in fixAndRerun. When a later call settles a live fixer that an earlier run left, settleLiveFixer marks it terminal and runs the gate with no comparison, so that fixer's uncommitted edits outside the card's work still pass a green gate and reach the card's commit.
    fix: "In settleLiveFixer, when on && waitErr == nil, read the earlier run's tree record from the directory of live.ReportPath, as readRunFile[treeRecord](filepath.Join(filepath.Dir(live.ReportPath), treeFile)). Compare it with seams.treeIdentity(kit.worktreeRoot) through uncommittedOutsideCardWork. When paths are left, append the same stderr line fixAndRerun writes and end the call with detachExit{Code: 1}, true. Extract that line into one helper both sites call. Add a row to TestRunWithFixer that seeds a live record whose ReportPath lies in a run directory holding a tree.json with Dirty [card.go], and assert exit 1 and the line. The abandoned exits of fixAndRerun stay unchecked: nobody reads an abandoned run's stderr (unverified: no reader of an abandoned run's stderr was searched for)."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: handler
    location: contracts/stencils/gatefix/gatefix-body-card.md:33
    summary: The goal asks that what the cold fixer leaves uncommitted be committed as a fix commit before the card's commit, or that the run refuse to go on while its edits are uncommitted. The diff leaves fixer edits to files the card already touches uncommitted and does not refuse, so those edits still go into the card's commit. The change description's design decision makes that call, and the board entry does not license it.
    fix: Leave the code in place and defer this finding to the run's parent. The parent rules either that fixer edits inside the card's own files may ride in the card's commit, which accepts the change description's design decision as it stands, or that they too must be committed apart or refused. The second choice is a new change to gatecli's dirty-path comparison and to the card fixer body.
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/gatecli/detachfixer.go#uncommittedOutsideCardWork
    summary: The check compares only one direction. A path dirty in the red run's tree and clean after the fixer passes unreported, whether the fixer committed the card's work into its fix commit (through git commit -a or a directory add, which the stencil forbids) or reverted a card file.
    fix: "In uncommittedOutsideCardWork's caller in fixAndRerun, also collect each path of before.Dirty that after.Dirty lacks, and when any is found append a second stderr line. The line names those paths and says the fixer committed or reverted the card's uncommitted work. Its way forward is to inspect the fixer's fix commits with git log and git show and restore the card's work. Raise the exit to at least 1, as the existing line does. Add a row to the new TestRunWithFixer table with cardWork [card.go, gone.go] so that the after identity, which holds only fixed.go, lacks gone.go; give that row the expected line."
  - id: F5
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:49
    summary: "The Merge danger section's blast radius, gatecli, names less than the diff can break. The diff also changes how a Weave row halts on a build skew, in weaverengine and shedadapters, and the halt that loomcli classes, as well as the card fixer's stencils."
    fix: "In _lym/landing/summary.md's `## Merge danger` section, change the line to `**Blast radius:** loom`."
---

### [BLOCKING] Card fixer body restates the commit-rules fragment's rules

**Location:** `contracts/stencils/gatefix/gatefix-body-card.md:26`

**Issue:** `PATTERN-one-job-text` requires a job's rules to live in one shipped text, and every other text includes it and restates none of it.
The rules for a gate fixer's commits live in `gatefix-fragment-commit-rules.md`: the `fix: <summary>` subject, `Never commit a path under `_lym`.`, and the `Pattern-Departure:` trailer.
The card body now carries its own copy of the subject rule, and the `_lym` line word for word (`gatefix-body-card.md:27,30` against `gatefix-fragment-commit-rules.md:6-7`).
Commit a7a6daf's subject says it removed that restatement.
It only reworded the subject line, which moved it off the phrase that `jobPhraseRows` owns, "says what the fix repairs".
The pattern's background names exactly that kind of retelling as one the scan misses and review has to hold.
As a side effect, the card fixer's new `fix:` commits never learn the trailer rule, so a fix that departs from a PATTERN entry lands with no `Pattern-Departure:` trailer.

### [MEDIUM] A live fixer settled by a later call skips the new check

**Location:** `internal/gatecli/detachfixer.go#settleLiveFixer`

**Issue:** Two code paths settle a cold fixer: `fixAndRerun`, and `settleLiveFixer` when a later call finds a live fixer an earlier run left behind.
Only `fixAndRerun` compares the trees (`detachfixer.go:259-277`).
`settleLiveFixer` marks the record terminal and lets the gate run (`detachfixer.go:188-193`).
This call's front captured its start tree while that fixer may still have been editing, and a green verdict passes the fixer's uncommitted out-of-card edits on into the card's commit.
That is the defect #487 reports.
Both the code-correctness lens and the code-scope lens raised this, and it is merged here.

### [MEDIUM] Fixer edits inside the card's files are neither committed apart nor refused

**Location:** `contracts/stencils/gatefix/gatefix-body-card.md:33`

**Issue:** The board entry gives two options: commit what the fixer left uncommitted as a fix commit before the card's own commit, or refuse to go on while its edits are uncommitted.
The diff does both, but only for files outside the card's uncommitted diff.
An edit the fixer makes to a file the card already touches stays uncommitted by design (`gatefix-body-card.md:33-34`).
The check counts that path as card work (`detachfixer.go` `uncommittedOutsideCardWork`), so the edit goes into the card's commit.
The change description defends this as a design decision ("An edit the fixer makes to a file the card already changed counts as the card's work").
The record carries no ruling or added entry that accepts it, so the parent has to make the call.

### [LOW] The tree check misses card work the fixer committed or reverted

**Location:** `internal/gatecli/detachfixer.go#uncommittedOutsideCardWork`

**Issue:** The comparison reports only paths that are dirty after the fixer and were clean before it.
Take a fixer that breaks the stencil's staging rule with `git commit -a` or a directory add, so the card's uncommitted work lands in its `fix:` commit.
`before.Dirty` holds `card.go` and `after.Dirty` lacks it, and nothing is reported.
The change description says the check stops "a fixer that ignores the rule", but that breach of the rule gets through it.

### [LOW] Blast radius names only gatecli

**Location:** `_lym/landing/summary.md:49`

**Issue:** The diff changes the result that `weaverengine.Run` and `WeaverProducer.Call` return on a build skew, which turns a Weave row's halt from `blocked` into `failed`.
It also changes two stencils that agents read.
A defect there breaks the loom run's Weave step, not only `gatecli`, so the one-word blast radius has to cover the run.
The `two-way` door holds: neither change alters a record format, a config meaning or anything pushed outward.

## Rejected

- Session usage records written into `_lym/usage` when the fixer ends would trip the new check: rejected, because the code worktree's `_lym` is a link to the weft and `.git/info/exclude` excludes it, so `git status` in the code worktree never lists those records.
- The commit subject `fix:` in place of the goal's `(fix)`: no finding. The goal accepts refusal as an alternative, and the refusal branch is built, as the code-scope lens noted.
- Skew sources inside a batch that the change might miss, such as the strand start or the verify fixer's prompt: none found. `shuttleengine.StartGated` reads no stencil, and every render or gate-config error reaches a `stopOn` site with its chain intact, as the code-scope lens traced.

## Focus departures

None.
The focus question whether the `cardfixer_test.go` case fails without the change has its answer from the code-correctness lens: the first row expects exit 1, while the pre-change code returns `detachExit{}`.
