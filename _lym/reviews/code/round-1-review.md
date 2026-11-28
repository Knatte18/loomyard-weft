---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: internal/loomcli/decision.go:631
    summary: The new recordWriteEngine constant declares the RecordWrite engine name a second time in loomcli instead of once in the registry package, against PATTERN-code-conventions' named-constants rule and its debt clause
    fix: "In internal/shedrecipe/registry.go, beside LoomSeedEngine, add an exported `LoomRecordWriteEngine = \"RecordWrite\"` constant with a one-line doc comment saying it is the engine of a loom recipe's Record-Write row. Use it for the registry map key (registry.go:28), for the second element of LoomRecordEngines (registry.go:65) and for `const entry` in internal/shedrecipe/entries_recordwrite.go:16. In internal/loomcli/decision.go, delete the local `recordWriteEngine` constant and its comment (lines 631-632), and compare against `shedrecipe.LoomRecordWriteEngine` in entryRecordRow. decision.go already imports shedrecipe."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: internal/loomcli/sharedbootstrap.go:277
    summary: refuseMissingStoredRecord returns three new failures of lym loom start and lym loom step with no way forward clause, against PATTERN-refusal-way-forward. These are the raw status-file stat error, the board open failure and the stored-record read failure. A board parse failure is not a raw I/O failure the refusal spec exempts from a reaching test.
    fix: "In refuseMissingStoredRecord (internal/loomcli/sharedbootstrap.go:276-296), wrap each of the three errors with a trailing way forward that names the fix and the re-run. Wrap the os.Stat error (when it is not fs.ErrNotExist) and the two board errors at lines 286 and 290 in the same form, for example `fmt.Errorf(\"loom: read the entry's stored decision record: %w; way forward: fix the cause it names, then run the verb again\", err)`. The helper is shared by start and step, so the text names neither verb. Then add a reaching test for the board-read failure that asserts the message with its way forward. A tier-0 test cannot do it, because the helper needs a loomCLI over a real location. Add it as a subtest of TestLoomStart_JudgesAStoredRecordOnAFirstStartOnly in internal/loomcli/jacquardrecord_integration_test.go: a jacquard seed, a board.json in fabriclayout.BoardDir(loc.HubPath) that does not parse, and `lym loom start`. Unverified: that the verb's hub reconcile, which runs before the bootstrap, does not rewrite or refuse on a board.json that does not parse. If it does, make the record file unreadable instead, with permkit.Chmod per PATTERN-test-isolation, on an entry flagged discussed."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/loomcli/jacquardrecord_integration_test.go:598
    summary: The Record-Seed Stuck recoveries are not exercised end to end. The board entry's Delivers clause and acceptance criteria D4 ask that a tapestry run and a re-seeded jacquard run each run Discussion on resume. Both subtests stop at Discussion-Write before lym loom resume, and no test reaches the Stuck reason's batten-pair case.
    fix: "Two choices for the parent. (a) Build the missing coverage. Add a tier-2 test with a real tmux server and the providerless shuttle config the loomcli smoke fixtures use. For a tapestry run, and for a jacquard run re-seeded as tapestry, it follows `lym loom goto --to Discussion-Write`, `lym loom start` where the case needs it, and `lym loom resume`, then asserts that the status file shows Discussion-Write running. Unverified: that the providerless config lets Discussion-Write start without an LLM; read the loomcli tier-2 smoke tests first. (b) Accept the gap. Tier 1 cannot drive Discussion, because resume needs a tmux server. The current tests pin the run reaching Discussion-Write and the start committing the tapestry seed. The parent rules on which choice applies; the fixer leaves the code as it is until then."
  - id: F4
    severity: LOW
    class: scope
    origin: lens:code-tests
    location: internal/battencli/startguard_test.go#TestReadStoredRecordStartRefusal
    summary: No row covers an unflagged jacquard entry whose record file is on the board (a stale file), which D5's reading must refuse. Dropping the Discussed check in entryRecordStored fails no test.
    fix: "Add a row to TestReadStoredRecordStartRefusal: `{name: \"AnUnflaggedJacquardEntryWithAStaleRecordFileIsRefused\", board: entryOf(slug, shedrun.RecipeJacquard, false), recordFile: true, wantRefusal: true}`."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/sharedbootstrap.go:51
    summary: The stored-record refusal comes back at bootstrapStageSeed, so a first lym loom step reports it as kind unseeded. The bootstrapStageSeed doc still describes only a failure to write the seed or seed the status file.
    fix: "Extend the bootstrapStageSeed doc comment (internal/loomcli/sharedbootstrap.go:51-53) with one line: it also covers a first start refused because its recipe builds only from a stored decision record that the entry lacks, before the status file is seeded."
  - id: F6
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:62
    summary: The Merge danger blast radius names loom, but the diff also changes batten's start guard (internal/battencli/startguard.go). A broken check there refuses or admits every lym batten run and step, so the radius names less than the diff can break.
    fix: "In _lym/landing/summary.md, set the Blast radius line to name the start of every run, for example `**Blast radius:** batten`, or to whatever single word the final-summary spec allows that covers both lym batten run and lym loom start. Batten's guard runs for every recipe's fresh start, so it is the wider of the two."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-correctness
    location: internal/loomcli/sharedbootstrap.go:288
    summary: The two start sites read an absent board entry differently. loom start refuses a slug the board lacks, because DecisionRecord answers found=false, while batten's readStoredRecordStartRefusal passes it. Neither doc comment says so.
    fix: "Add one line to the doc comment of refuseMissingStoredRecord (internal/loomcli/sharedbootstrap.go:271-275) saying that an entry the board lacks holds no stored record and is refused."
  - id: F8
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: internal/loomcli/start.go:531
    summary: The lym loom start help lists the refusals start raises but leaves out the new first-start refusal of a jacquard entry with no stored record
    fix: "In the lym loom start long help (internal/loomcli/start.go, around lines 531-538), add one sentence in the same style: a first start of a recipe that builds only from a stored decision record refuses an entry that holds none, naming the re-run as tapestry."
  - id: F9
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/loomcli/sharedbootstrap.go:309
    summary: The way forward interpolates the seed path into rm unquoted, so a worktree path with a space does not paste as typed
    fix: "In noStoredRecordStartRefusal (internal/loomcli/sharedbootstrap.go:309), single-quote the path in the rm step, writing `\\\"rm '%s'\\\"`, and update the want literal of TestNoStoredRecordStartRefusal (internal/loomcli/sharedbootstrap_test.go) and the `\"rm ` + ... + `\"` entry of TestLoomStart_JudgesAStoredRecordOnAFirstStartOnly to match."
---

### [BLOCKING] The RecordWrite engine name is declared a second time in loomcli

**Location:** internal/loomcli/decision.go:631

**Issue:** `recordWriteEngine = "RecordWrite"` is a new declaration of a registry engine name.
shedrecipe already spells it as literals at registry.go:28, registry.go:65 and entries_recordwrite.go:16.
PATTERN-code-conventions requires one named constant, declared once and referenced everywhere.
Its debt clause says a change that touches an existing literal moves it, and never adds another.
The diff replaced the literal in `rowWritten` with a second, package-local declaration instead of one exported beside `shedrecipe.LoomSeedEngine`.

### [BLOCKING] The new loom start probe failures name no way forward

**Location:** internal/loomcli/sharedbootstrap.go:277

**Issue:** `refuseMissingStoredRecord` returns three new refusals of `lym loom start` and `lym loom step` that end without a `way forward:` clause:
the raw `os.Stat` error, "loom: open the board to read the entry's stored decision record: …" and "loom: read the entry's stored decision record: …".
PATTERN-refusal-way-forward binds `internal/loom*`, and every refusal reachable through its verbs names its way forward.
The refusal spec's transient class still requires the message to name the retry.
Its test exemption covers only a raw I/O failure, and a board.json that does not parse is not one.
Batten's equivalent probe failure goes through `probeRefusal`, which names the fix and the re-run (internal/battencli/startguard.go:413, 546-548).

### [MEDIUM] The Record-Seed Stuck recoveries stop short of the resume

**Location:** internal/loomcli/jacquardrecord_integration_test.go:598

**Issue:** The board entry's Delivers clause says the recoveries "work end to end".
Acceptance criteria D4 ask that a tapestry run, and a jacquard run re-seeded as tapestry, run Discussion on resume.
`TestRecordSeedStuck_RecoveriesMoveTheRunOntoDiscussion` stops at Discussion-Write after `goto`, and after `start` in the re-seeded case, and its doc says so.
The Stuck reason's batten-pair sequence is reached by no test.
Driving the resume needs a tmux server, which tier 1 does not have, so the gap is the parent's to rule on.

### [LOW] No row for an unflagged entry with a stale record file

**Location:** internal/battencli/startguard_test.go#TestReadStoredRecordStartRefusal

**Issue:** D5 refuses an entry that is not flagged discussed with its record file on the board.
Every row that writes the record file also sets `discussed=true`, so the stale-file case on an unflagged entry is untested.
Removing the `entry.Discussed` check from `entryRecordStored` would pass the suite.

### [LOW] The bootstrapStageSeed doc does not cover the new refusal

**Location:** internal/loomcli/sharedbootstrap.go:51

**Issue:** `lym loom step` maps `bootstrapStageSeed` to `KindUnseeded`.
The stage's doc describes only a failed seed write or status-file seed, so it no longer describes every failure that comes back at that stage.
The summary's claim that a first step reports `unseeded` holds in code, and the driver treats that kind like `KindBootstrap`.

### [LOW] The blast radius leaves out batten

**Location:** _lym/landing/summary.md:62

**Issue:** The Merge danger section names `loom`.
The diff also adds a check to batten's start guard, which every fresh `lym batten run` and `step` passes through, so a defect there breaks batten starts too.

### [NIT] The two start sites read an absent entry differently, and neither says so

**Location:** internal/loomcli/sharedbootstrap.go:288

**Issue:** `board.DecisionRecord` answers found=false for a slug the board lacks, so loom start refuses it, while batten's guard passes an absent entry.
The outcome at loom start is sound, because Record-Seed would go Stuck anyway, but the difference is undocumented.

### [NIT] The lym loom start help omits the new refusal

**Location:** internal/loomcli/start.go:531

**Issue:** The help lists the refusals start raises, and the first-start refusal of a jacquard entry with no stored record is not among them.

### [NIT] The rm step's path is unquoted

**Location:** internal/loomcli/sharedbootstrap.go:309

**Issue:** The seed path is pasted into `rm` without quotes, so a worktree path holding a space splits into two operands.
The slug, driver and parent are safe to paste.
`disagreeingSeedRefusal` has the same gap, and the diff copied it.

## Rejected

- code-tests F3 (no test drives a first `lym loom step` on a jacquard seed): the refusal sits in the helper that start and step share, and the start test reaches it. `step_test.go` pins the stage-to-kind mapping, so a step test would cover no new behavior. The doc gap the step path exposes is kept as F5.
- code-tests F4 (no reaching test for the board-probe failures): folded into F2, whose fix adds that test.
- code-correctness finding 1 (the probe failures name no retry, LOW): the same defect as F2, which keeps it at BLOCKING because it violates PATTERN-refusal-way-forward.
- code-tests F1: the same gap as code-scope F1, kept once as F3.
