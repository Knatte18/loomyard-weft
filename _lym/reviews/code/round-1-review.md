---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/wait.go#batchHeldNotice
    summary: The module batches a held-turn notice without reading the run's autonomy level, so at off it keeps the item from the orch, against PATTERN-autonomy-module's rule that at off the module drains its mailbox with each item going to the orch.
    fix: "In `batchHeldNotice` (internal/autonomyengine/wait.go), after the `HeldNoticeAgent` check and before reading the relay record, read the run's level with `level, read := m.deps.Level(item.Slug)` and return `false, nil` unless `stopclass.Decide(stopclass.ActionAutonomyRoute, level, read) == stopclass.VerdictLym`, the same row `Hand` in module.go asks. Add the `github.com/Knatte18/loomyard/internal/stopclass` import to wait.go. An off or unread level then sends the notice to the orch as before. Name in the `batchHeldNotice` doc comment that a notice is batched only where the autonomy-route row gives lym the item at the run's level."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/autonomyengine/wait.go#startWait
    summary: The board entry's second Work bullet batches only for an agent whose last expected reply from its parent told it to wait. The diff starts a wait on every answer the module relays, including the answerer's, which is not the parent, and so keeps any answered agent's held turns from the orch for up to an hour.
    fix: "Leave the code in place and defer this finding to the run's parent. It must choose between two options. (a) Narrow the trigger to what the entry asks: start a wait only for an answer the orch relays through `relay`, not `relayAnswer`, and only where the answer tells the agent to wait. That needs a reading of the answer's words that the module does not have today, so the parent names how it is told. (b) Accept the broader condition that any relayed answer followed by silence counts as a wait, with `heldWaitBound` catching a stall, as the change description's design decisions argue."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/release.go#offer
    summary: The second board read in offer only decides the drop. A project offer whose member was released between the reads still goes out with the first read's line, naming the released member as a draft member (the entry's own symptom), and the first read's fingerprint is stored, so the project is offered again next tick.
    fix: "In `offer` (internal/autonomyengine/release.go), build `fresh := map[string]boardengine.Task` from the re-read `tasks`. Narrow a copy of `unit.Tasks` to the slugs where `isDraftTask(fresh[slug])` holds, and render the line with `offerLine(narrowed, fresh)`. Change `offer` to return the fingerprint it mailed, `offerFingerprint(narrowed, fresh)`, beside the mailed bool. In `offerDrafts`, store that returned fingerprint in `standing[unit.Slug]` in place of the one computed from the plan read whenever the offer was mailed. Update both doc comments to say the line and the fingerprint come from the re-read."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/dobbyengine/piecer_test.go#TestPiecer_TheDobbyNudgesTheAgentBeforeAPiecerTakesAnIdleStall
    summary: No test pins that at full a quiet notice still goes on (to a piecer, the batch or the orch) when the nudge will not take its idle stall. A break in nudgeTakesIdle's declared-wait or agent guard drops the run's only stall signal, and the existing quiet-notice rows run with the knock-off Level and Nudge seams nil, so nudgeTakesIdle returns false before any of those guards.
    fix: "Add one row to the table of `TestPiecer_TheDobbyNudgesTheAgentBeforeAPiecerTakesAnIdleStall` in internal/dobbyengine/piecer_test.go. Keep its full level and wired nudge seams, and put the run's current row in `KnockOff.AwaitRows`, so a declared wait holds the idle stall off. Assert that the quiet notice starts a piecer at the probe where the quiet condition holds. Unverified: that the table's fixture lets a row set `KnockOff.AwaitRows`; if it does not, add the field to the row struct. Unverified too: that the row fails once `nudgeTakesIdle`'s `declaredWait` check is removed. The fixer confirms both by running the row against a deliberately broken guard before keeping it."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/autonomyengine/wait.go#batchHeldNotice
    summary: A held notice handled at or after AnsweredAt plus heldWaitBound is mailed directly, and the same tick's releaseWaits then mails the older batched notice of that wait, so the orch gets two run posts for one agent, the first of them stale.
    fix: "In `batchHeldNotice` (internal/autonomyengine/wait.go), when the wait exists but `now.Sub(wait.AnsweredAt) >= heldWaitBound`, delete the wait from the relay record through `m.updateRecord` before returning `false, nil`, so the newer notice is mailed and the older batched one is dropped. Return any update error. Add a sentence to its doc comment saying a notice past the bound ends the wait and supersedes the notice batched."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/runnotice.go:282
    summary: A quiet notice left to the nudge records its episode key, so if the run's level is lowered to off within the episode, knockOffs chases nothing and the quiet notice never fires; the idle episode then reaches neither a piecer nor the orch.
    fix: "In `runNotice` (internal/dobbyengine/runnotice.go), in the `nudgeTakesIdle` branch, return without `kept = append(kept, key)`, so each probe tick asks `nudgeTakesIdle` again and the notice goes out on the tick it stops holding. Log the line only when `key` is not in `old`, to keep the dobby log to one line per episode. Change the doc sentence above `runNotice` to say the quiet notice is held back while the nudge takes the idle stall."
  - id: F7
    severity: NIT
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:2274
    summary: docs/overview.md:2274 and internal/dobbyengine/doc.go:253 still say that at full every run notice goes to a piecer, though the diff now exempts the quiet notice of an idle episode the nudge takes.
    fix: "Qualify the blanket sentence at docs/overview.md:2274 and the one at internal/dobbyengine/doc.go:253 to except the quiet notice of an idle episode the dobby's nudge takes, for example 'each run notice but a quiet one whose idle stall the nudge takes'."
---

### [BLOCKING] Held-turn notices are batched at any autonomy level

**Location:** `internal/autonomyengine/wait.go#batchHeldNotice`

**Issue:** `forwardPost` (mailbox.go) calls `batchHeldNotice` for every run post without reading the run's level.
`batchHeldNotice` checks only the signer, the notice shape and the wait's age.
PATTERN-autonomy-module says the module reads the level when it takes each item, and that at off it still drains its mailbox, each item going to the orch; `docs/overview.md` says the same.
A notice taken after the run's level dropped to off, or read as unread, is still batched and kept from the orch for up to an hour.
Every violation of a listed constraint is BLOCKING.

### [MEDIUM] Every relayed answer starts a wait, not only one telling the agent to wait

**Location:** `internal/autonomyengine/wait.go#startWait`

**Issue:** The board entry's second Work bullet covers "a held agent whose last expected reply from its parent told it to wait".
`relay` and `relayAnswer` both call `startWait` unconditionally.
The package doc says outright that the module does not read the answer's words.
So an answer such as "go ahead with option B", or an answerer's answer, which is not the parent's, silences that agent's held turns for up to an hour.
The change description records this as the writer's own design decision.
No ruling or added entry covers it, and the fixer cannot settle it without a call on how a "wait" answer is recognised.

### [MEDIUM] A project offer's line and fingerprint come from the stale board read

**Location:** `internal/autonomyengine/release.go#offer`

**Issue:** `offer` re-reads the board only to decide `namesDraft`.
The mailed line is `offerLine(unit, bySlug)` from the plan's read, and `offerDrafts` stores the plan read's fingerprint.
Take a project with two draft members, one of which the orch released between the two reads.
The offer goes out saying the project "can be released with its draft member tasks a, b", where `a` is no longer a draft.
That is the symptom the entry describes.
The next tick's fingerprint differs, so the project is offered again.

### [MEDIUM] No test pins that the quiet notice still goes when the nudge will not take the stall

**Location:** `internal/dobbyengine/piecer_test.go#TestPiecer_TheDobbyNudgesTheAgentBeforeAPiecerTakesAnIdleStall`

**Issue:** The cases where `nudgeTakesIdle` must answer false are a declared wait, no agent read, or a nudge seam nil.
In each of them no idle stall is nudged, so a wrongly held-back quiet notice leaves a stalled run with no signal.
The only full-level quiet-notice path under test is the one where the nudge takes the stall.
The quiet rows in `runnotice_test.go` leave the knock-off Level and Nudge seams nil, so the guard returns false before any of these checks.

### [LOW] A notice at the bound produces two run posts

**Location:** `internal/autonomyengine/wait.go#batchHeldNotice`

**Issue:** `Tick` reads the mailbox before `releaseWaits`.
A notice handled at or after the bound is not batched and goes out at once, while the wait and its older batched notice remain.
`releaseWaits` then mails that older notice too.

### [LOW] A quiet notice held back for the nudge never fires if the level then drops to off

**Location:** `internal/dobbyengine/runnotice.go:282`

**Issue:** The `nudgeTakesIdle` branch appends the episode key to `kept`, so the episode's quiet notice is spent.
If the level is then lowered to off, `knockOffs` builds an empty memory and chases nothing (knockoff.go:328-333).
The idle episode then reaches no one.

### [NIT] Blanket "every run notice goes to a piecer" sentences left unqualified

**Location:** `docs/overview.md:2274`

**Issue:** The new exception is stated at `docs/overview.md:2297` and `internal/dobbyengine/doc.go:245,283`.
The earlier blanket sentences at `docs/overview.md:2274` and `internal/dobbyengine/doc.go:253` still state the old rule without it.

## Rejected

- code-scope LOW, the batched notice is dropped rather than mailed when the agent posts again: the entry's "it reaches the orch ... when the agent posts again" is satisfied by the agent's own post reaching the orch, and mailing a superseded notice beside it would be the noise the task removes.
- code-correctness LOW, a second batched event when `markSent` fails after a batch: this rests on a failed relay-record write followed by a retried read. `forwardPost` already sends twice on the same failure for a mailed post, so the batch path adds no new failure mode.
