---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:105
    summary: "D3 rests on a false creel fact: a question a program holds is never chased, never listed by OpenQuestions and never counted by AwaitsReply, so a rerouted question loses its chase, its knock-off and the asker's reply hold"
    fix: "In D3, replace the three sentences from \"Creel's chase of a question starts once its holder reads it\" to \"so it still sees the question\" with a Decision that states how a rerouted question keeps (a) the asker's turn-end reply hold (`shuttleengine` replyhold via `creelcli.AwaitsReplyProbe`), (b) creel's chase and (c) the dobby's knock-off by the asker's slug. One way that holds without new facts: creel counts a question whose holder is an autonomy-module program, and that module's forward of it, as the asker's open question in `isOpenQuestion`, `isChaseable` and `AwaitsReply`, with the chase going to the orch that holds the forward. Unverified: whether creel's `forward` verb (which moves an unread message the caller holds to another receiver, `internal/creelengine/doc.go:140`) could serve instead, since the module reads the message before it forwards. Rewrite the Constraints line \"Fact, from `internal/creelengine/chase.go`\" to state the observed rule: the chase and the open-question count run only on a message a strand holds (`isChaseable`, `isOpenQuestion` in `chase.go`; `AwaitsReply` in `verbs.go`). Add to the tier1 `internal/autonomyengine` D4 acceptance bullet: a rerouted `--expect-reply` question holds the asker's turn end until the relayed reply, and an orch that never answers the forward leads to the knock-off."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:110
    summary: D3's bound covers only a dead dobby; a live but stuck module, or a dead dobby nothing restarts, strands every rerouted post with no chase, sweep or notice to the operator
    fix: "Extend D3's Bound with a stated limit for a module that is live but stuck: the reroute applies only while the module's own tick record (written each tick under its `.lym` directory through `lymdirs`) is younger than a named interval, and a post the module program has held past that interval without forwarding goes to the orch under the `operator` instruction by a path that does not run in the stuck module (for example creel returning it, or the orch-side `lym` verb that resolves the orch). Replace \"Posts already in a dead dobby's mailbox wait until `dobbyengine.EnsureLive` starts the dobby again, which reads them first\" with the same rule, since `EnsureLive`'s only production caller is the orch's start (`internal/orchcli/start.go:401`) and nothing restarts a dobby that died. Add a row to the tier1 `internal/orchroute` acceptance table: a dobby whose tick record is stale resolves to the orch."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:285
    summary: D11 relays a cold agent's free-text answer signed as the autonomy module, which every agent acts on as lym's own, so the answerer's text gains lym's authority against D4's bound, and its read-only limit lives only in its stencil
    fix: "In D11, state what the relayed answer may grant and what enforces it. Either relay the answerer's answer to the asker as quoted data under a module instruction that names it as the answerer's reading of the run's records, granting nothing the entry or record does not already state, or have the module relay only answers whose verdict file names the record or entry line each grant rests on, and hand on every other answer to the orch through D4. State the enforcement of \"read-only\": the answerer's launch carries the deny rules or shell-guard rows that refuse board, config, run and git writes, not stencil text alone (`PiecerSpec` in `internal/dobbyengine/piecer.go` carries none today). Rewrite D4's Bound sentence \"so an agent's text never gains the module's authority\" so it holds for both the orch's and the answerer's relayed text. Extend the D11 review criterion to check the answerer's launch carries those denies."
  - id: F4
    severity: BLOCKING
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:402
    summary: The added PATTERN-autonomy-module says only the autonomy module acts on an item at a level other than off, which the record's own Scope Out and every staying `stopclass.Decide` site (arbiter, Drift judge, landing re-run, piecer, knock-off) contradict, and no acceptance criterion names the test its `(test)` mark promises
    fix: "Rewrite the `PATTERN-autonomy-module` bullet so it is true of the design, for example: \"Bringing an item autonomy covers to the orch at a level other than off: only the autonomy module, by the table's verdict, mails it; the orch's prompt is the same at every level. (test)\" Keep the rule text under the PATTERN rule-text cap. Add an acceptance bullet naming the test that holds it, its intent and tier: for example a tier0 enforcement test in `internal/autonomyengine` (new) that fails on a production Go file outside the module and creel that posts to an orch strand at a level other than off, or drop the `(test)` mark."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:93
    summary: "D3's condition \"the post carries the run's task slug\" names no source, and `NotifyAsker` and `NotifyFrom` post with empty `PostTags` signed by a program, so a run's hold notices and absent-pair notices still reach the orch bare"
    fix: "In D3, name where the slug is read: the sender's task slug for a strand sender, else `PostTags.Run`. Add to D3 that every orchcli notice path for a run sets `PostTags.Run` (today `NotifyAsker` at `internal/orchcli/notify.go:117` and `NotifyFrom` at `:62` set none), or list those paths as reaching the orch bare and why that is safe. Add a row to the tier1 `internal/orchroute` acceptance table for a hold notice and an absent-pair halt notice."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:269
    summary: "D10's \"Its hold notice is signed as the module, so D3 sends it to the orch\" is false: the hold notice is posted by the run's runner notifier through `orchcli.NotifyAsker`, signed as the loom, burler, webster or reed program"
    fix: "Replace D10's sentence \"Its hold notice is signed as the module, so D3 sends it to the orch.\" with the observed path (`internal/loomcli/wiring.go:718-720`, `orchcli.NotifyAsker` signed `loomProgram`) and the disposition the module gives a hold notice for a run it held itself, consistent with F5's slug rule: either D3 does not reroute it, or the module takes it as an item for information."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:136
    summary: D4's reply relay states no rule for an asker whose run ended, was torn down or moved to another machine between forward and reply, and no pruning of the forward-to-original record
    fix: "In D4, add: when the original message's asker is gone (creel settled it `asker-gone`) or its run is no longer under this dobby, the module drops the reply with one log line and a `lym-settle` event, and removes the record entry. State that an entry is removed once its reply is relayed or the original is settled, so the record does not grow without bound."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:123
    summary: D4's forward does not say whether it carries the original's `Topic` and `Run` tags, which creel's supersede and teardown's `DropRun` read, so stale and torn-down run notices would linger in the orch's mail
    fix: "In D4, add that the module's mail to the orch carries the original's `PostTags` (topic and run), so a newer notice of the same topic supersedes an unread older forward and a pair's teardown drops the forwards of its run."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:129
    summary: "The quoted original still carries the `; autonomy: <level>` stamp and `settle:` verdict, so the orch still reads a level in every forward, against D5's level-free orch"
    fix: "In D4, state what happens to the level stamp `orchcli.StampAutonomy` appends and the `settle:` field of halt lines: either the module quotes the message without them, or the orch-role rule in D5 says the orch ignores a level or settle field inside quoted data and acts only on the module's instruction. Add the chosen wording to the `orch-role.md` review criterion."
  - id: F10
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:54
    summary: D1's in-process hand-off changes the Orch seam's `ErrNoOrchStrand` contract that the knock-off and the piecer read to decide a stall was chased
    fix: "In D1, state what the Orch and `RunNotices.Post` seams return once they hand a line to the module: they still return `ErrNoOrchStrand` when the orch the module would mail has no recorded strand, so `internal/dobbyengine/knockoff.go:605` and the piecer's hand-on read the same outcome as today."
  - id: F11
    severity: MEDIUM
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:207
    summary: D8 flips `darn-from-note` and `motif-from-note` to `lym`, whose text is make and release, while its own bound has the module make nothing, and the sweep step asks no row
    fix: "In D8, name the row each step asks: the sweep (bundling) asks a row whose text is handing notes to the triage agent (for example `darn-from-note` and `motif-from-note` with their text changed to that), the triage agent's making asks `triage-agent-darn`, and the release asks `release-draft`. Change the flipped rows' text so no row reads \"make and release\" for an actor that only releases, and update the stopclass acceptance bullet."
  - id: F12
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:401
    summary: "The changed PATTERN-autonomy-table says the autonomy module's mail renders the table, but D4 renders each instruction from a stencil per item kind and verdict and names no table rendering"
    fix: "Either add to D4 that each instruction's verdict text is rendered from the table (`stopclass.RenderActionsAt` or the row's own text) and drop hand-written verdict wording, or change the `PATTERN-autonomy-table` bullet to \"Go asks it, and the overview renders it\"."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:85
    summary: "D3 gives `autonomy-route` an unread column of `full` without saying how that meets stopclass's rule that the unread column is a row's most restrictive"
    fix: "In D3, add one sentence: routing to the module at an unread level grants nothing, since the module reads each item's own row with its unread column, so `full` is the most restrictive column for this row."
  - id: F14
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:228
    summary: D8 drops only a candidate that directly waits on the task, while the board refuses any transitive cycle and D8 gives no rule for that refusal
    fix: "In D8, replace \"It drops a candidate that already waits on the task\" with \"It drops a candidate that waits on the task directly or through other tasks\", and cite the board's cycle check (`internal/boardengine/layer.go`)."
  - id: F15
    severity: LOW
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:183
    summary: "D6's \"once task `<slug>` has landed\" names no source, and the board's `done` status also covers an entry closed by hand"
    fix: "In D6, name what reads as landed: the run's landing record (or index row), not the board status alone."
  - id: F16
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:356
    summary: The Open risks line asks the parent a question the Auto-mode assumption above it already settles from the entry's own words, the same orch at every level
    fix: "Drop the Open risks line \"Scope widened to `halts` (D3)\" and its question, keeping the Auto-mode assumption; write `none` under Open risks if nothing else remains."
  - id: F17
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:363
    summary: The stopclass acceptance bullet names no tier for its test
    fix: "In the second acceptance bullet, write \"Test, tier0, `internal/stopclass`, existing table test\"."
---

### [BLOCKING] A rerouted question loses its reply hold, chase and knock-off

**Location:** `_lym/discussion/decision-record.md` D3, and the `chase.go` fact under Constraints.

**Issue:** creel runs the chase and counts an open question only while a strand holds it.
`isChaseable` and `isOpenQuestion` (`internal/creelengine/chase.go:46-58`) both need a strand holder, and `AwaitsReply` (`internal/creelengine/verbs.go:1052-1074`) says "A question a program holds is never chased, so it is not counted".
The module is a program, and its forward is signed by a program, which `isOpenQuestionOfThisHub` (`sweep.go:196-197`) excludes.
So the asker's turn end is not held (`internal/shuttleengine/replyhold.go`), nothing chases, and the dobby's `Questions` seam (`internal/beamcli/dobbydeps.go:1050-1059`) never lists the question.
All four lenses reached this independently.

### [BLOCKING] D3's bound has no limit for a live but stuck module

**Location:** `_lym/discussion/decision-record.md` D3 Bound.

**Issue:** the fallback depends only on the dobby's lock.
A dobby whose module fails each tick, or hangs, keeps its lock, and every rerouted post sits in the program's mailbox with no chase or sweep (`sweep.go:208-212` counts strand holders only).
A dead dobby's mail waits for `EnsureLive`, whose only production caller is the orch's start.

### [BLOCKING] The answerer's relayed text carries lym's authority

**Location:** `_lym/discussion/decision-record.md` D11, against D4's Bound.

**Issue:** D11 relays the answerer's answer as D4 does, signed `<shortname>:AUTONOMY`.
The parent directive every agent gets acts on a lym program's mail as lym's own.
A cold agent's free text so gains the module's authority, which D4's Bound says never happens, and its read-only limit has no enforcement beyond its stencil (`PiecerSpec` carries no deny rules).

### [BLOCKING] The added PATTERN-autonomy-module is false as written

**Location:** `_lym/discussion/decision-record.md` PATTERN changes.

**Issue:** "only the autonomy module" acts on an item at a level other than off.
The record keeps the piecer, triage agent, intake and knock-off in `internal/dobbyengine`, and `stopclass.Decide` sites in `internal/arbiterstop`, `internal/sheddriver`, `internal/driftengine` and `internal/loomcli` act on `lym` verdicts at `halts` and `full` and stay.
The entry is marked `(test)`, and no acceptance criterion names that test.

### [MEDIUM] D3's slug condition has no source, and two notice paths carry none

**Location:** `_lym/discussion/decision-record.md` D3.

**Issue:** `NotifyAsker` and `NotifyFrom` post with empty `PostTags` and a program sender (`internal/orchcli/notify.go:62-64,117-118`), so no slug is there to read.

### [MEDIUM] D10's hold notice is not signed as the module

**Location:** `_lym/discussion/decision-record.md` D10.

**Issue:** the hold notice comes from the runner's notifier, `orchcli.NotifyAsker(location, loomProgram, line)` (`internal/loomcli/wiring.go:718-720`).
D3's exclusion for a module sender does not apply to it.
The interactions lens rated this BLOCKING as a loop.
It is kept at MEDIUM, since the notice would come back to the module as an item for information, which neither loops nor widens a call.

### [MEDIUM] D4's relay has no rule for a gone or moved asker

**Location:** `_lym/discussion/decision-record.md` D4.

**Issue:** `ReplyWith` replies to `original.From`.
A torn-down or taken-over asker leaves that reply undeliverable here, and the forward record has no pruning rule.

### [MEDIUM] Forwards drop the topic and run tags

**Location:** `_lym/discussion/decision-record.md` D4.

**Issue:** creel's topic supersede (`verbs.go:275`) and teardown's `DropRun` (`internal/orchcli/runmail.go:29`) read tags the forward does not promise to carry.

### [MEDIUM] Quoted messages still carry the level

**Location:** `_lym/discussion/decision-record.md` D4.

**Issue:** `orchcli.StampAutonomy` appends `; autonomy: <level>` to run notices, and halt lines carry `settle:`.
D4 quotes the message as it stands, so the orch still reads a level.

### [MEDIUM] D1 changes the Orch seam's error contract silently

**Location:** `_lym/discussion/decision-record.md` D1.

**Issue:** `internal/dobbyengine/knockoff.go:605` marks a stall chased on `ErrNoOrchStrand` at `full`.
A seam that always succeeds once it hands the line to the module changes that.

### [MEDIUM] D8's flipped rows decide nothing

**Location:** `_lym/discussion/decision-record.md` D8.

**Issue:** `darn-from-note` and `motif-from-note` read "make and release" (`internal/stopclass/actions.go:205-207,231-233`).
D8's module makes nothing, and the sweep names no row.

### [MEDIUM] The changed PATTERN-autonomy-table claims the module's mail renders the table

**Location:** `_lym/discussion/decision-record.md` PATTERN changes.

**Issue:** D4's instructions come from stencils per kind and verdict, and no Decision renders the table into them.

### [LOW] autonomy-route's unread column needs its reason

**Location:** `_lym/discussion/decision-record.md` D3.

**Issue:** `internal/stopclass/actions.go:147` defines the unread column as the most restrictive, and D3 does not say why `full` qualifies.

### [LOW] D8's cycle check is direct only

**Location:** `_lym/discussion/decision-record.md` D8.

**Issue:** the board's cycle detection is transitive (`internal/boardengine/layer.go:72`).

### [LOW] D6's "landed" has no source

**Location:** `_lym/discussion/decision-record.md` D6.

**Issue:** the board's `done` status also covers an entry closed by hand.

### [LOW] The Open risk repeats a settled assumption

**Location:** `_lym/discussion/decision-record.md` Open risks.

**Issue:** the entry asks for the same orch at every level, which the Auto-mode assumption already applies to `halts`.
No question is left for the parent.

### [LOW] The stopclass acceptance bullet names no tier

**Location:** `_lym/discussion/decision-record.md` Acceptance criteria.

**Issue:** every other test bullet names its tier.

## Rejected

- existing-paths F5, that D10's own hold silences the knock-off of a `settle: operator` halt: `holdKnockOffs` keeps every post with no matching stall key, the halt posts, and `openPosts` keeps a halt post standing while the child is at that halt (`internal/dobbyengine/knockoff.go:406-442`), so D10's "the knock-off already stands" holds.
- interactions finding 1's BLOCKING severity: kept as F6 at MEDIUM, as its block says.
