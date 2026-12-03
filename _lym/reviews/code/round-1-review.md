---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/creelengine/slackpost.go#openingSlug
    summary: "openingSlug returns the slug with its trailing colon for the lines lym and the orch send (`[operator] held <slug>:`, `split ready <slug>:`, `merge ready <slug>:`, keyless `severe halt <slug>:`), so the slack-post event names an entry that does not exist, in a record a revert cannot clean"
    fix: "In internal/creelengine/slackpost.go openingSlug, return strings.TrimSuffix(rest[len(phrase)], \":\") instead of rest[len(phrase)], and return \"\" when the trimmed word is empty. In internal/creelengine/slackpost_test.go TestOpeningSlug, change the Held, MergeReady and SplitReady rows to the real colon form (\"[operator] held fix-login: waits for you\", \"[operator] merge ready fix-login: https://example/pr/1\", \"[operator] split ready fix-login: attach\") and add a row \"[operator] severe halt fix-login: scope change\" all expecting \"fix-login\"; keep the keyed severe-halt row as it is. Unverified: that each new row fails against the current code, which it should since strings.Fields keeps the colon."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/hubreconcile/events.go#snapshotAnchors
    summary: "The walk and the carries snapshot only `_lym/config` (snapshotConfig), while local override files live under the anchor's `.lym/config` (configengine.LocalFile), so configChangeDrafts skips every local-layer rewrite the walk applies, contrary to hubreconcile/doc.go's Events section"
    fix: "In internal/hubreconcile/events.go add a helper snapshotLocalFiles(anchor string, prior map[string][]byte) that, for each name in configModuleNames(), calls snapshotFile(prior, configengine.LocalFile(anchor, name)) (snapshotFile in walk.go records an absent file as nil). Call it on the prior map in snapshotAnchors after snapshotConfig succeeds, and in walk.go reconcileWorktree on a separate map localPrior taken right after prior is snapshotted; then pass a merged copy (prior plus localPrior) to each recordConfigChanges call in reconcileWorktree. Keep localPrior out of failRestoringConfig so the restore behaviour is unchanged. Unverified: whether configChangeDrafts treats a local file absent on both sides (nil and a not-exist read) as equal, which bytes.Equal(nil, nil) does."
  - id: F3
    severity: LOW
    class: decision
    origin: lens:code-scope
    location: internal/creelengine/peer_linux.go#readPeer
    summary: "Commit be35e1b89 makes a pidfd EINVAL read as a reaped peer; no goal point or added entry asks for it, and the commit carries no Root-Cause or Pattern-Departure trailer"
    fix: "Two choices for the parent: accept the out-of-scope fix on this branch (it reads correct, and TestDaemon_PeerGone's reaped-peer row depends on it on kernels that answer EINVAL), or revert the peer_linux.go hunk of be35e1b89 here and carry the EINVAL handling in its own task. Unverified: whether the gate's creelengine tier fails on this machine without the hunk."
  - id: F4
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/hubevents/doc.go
    summary: "The new doc sentence says every program that rewrites config records its change, but config writers outside the Goal's list (hardencli's loom set, gatecli pair's machine set, the claude account migration, loom pawl's beam unset, `lym config reconcile --apply`) still rewrite layer files with no event"
    fix: "In internal/hubevents/doc.go replace the line \"// so every program that rewrites config records its change the same way.\" with \"// so each program that records a config rewrite words it the same way.\" Leave pattern/PATTERN-hub-events.md as it is: its bullet says who writes an event when one is written, not that every writer does."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/dobbyengine/severe.go#chaseStall
    summary: "Under full autonomy a chase that sendOrch refuses with ErrNoOrchStrand is still recorded as a chase event carrying the chase line, though no chase reached anyone"
    fix: "In internal/dobbyengine/severe.go chaseStall, keep stall.ChasedAt = now under the existing condition, but call d.recordEvent(hubevents.KindChase, slug, eventText(line)) only when err == nil."
---

### [BLOCKING] The Slack post event names its entry with a trailing colon

**Location:** `internal/creelengine/slackpost.go:56-62`

**Issue:** D9 asks for the entry read from the opening `[operator] <kind> <slug>` words.
The lines the orch sends are `[operator] held <slug>:`, `[operator] split ready <slug>:` and `[operator] merge ready <slug>:` (`contracts/orchrole/role-autonomy.md:183,209,220`), and a keyless severe relay opens `[operator] severe halt <slug>:` (`role-autonomy.md:68`).
`strings.Fields` keeps the colon on the slug word, so four of the five line forms record entry `fix-login:`.
The test rows use slugs with no colon, so `TestOpeningSlug` passes over the break.
The event record is pushed to origin and the summary calls the door one-way, so the wrong entries stay in the record.
The code-tests lens raised the same defect from the test side, and it is merged here.

### [MEDIUM] The walk records no event for the local override files it rewrites

**Location:** `internal/hubreconcile/events.go#snapshotAnchors`, `internal/hubreconcile/walk.go#reconcileWorktree`

**Issue:** `configsync.ReconcileAll` applies local-layer results (`internal/configsync/configsync.go:268`) at `configengine.LocalFile`, which sits under `ScratchDir(anchor)` (`internal/configengine/layers.go:160-161`).
`snapshotConfig` (`walk.go:670`) reads only `ConfigDir(anchor)`, and `configChangeDrafts` skips any file the snapshot lacks.
So no local-layer rewrite by the walk or a carry is ever recorded, although `hubreconcile/doc.go` says the local override files are recorded in the local layer.

### [LOW] An unrequested pidfd change rides on this branch

**Location:** `internal/creelengine/peer_linux.go:16-19,47-50,62-65`

**Issue:** Commit `be35e1b89` traces to no goal point or added entry, and no traced change forces it.
The change itself reads correct: the peer's pid is a thread-group id, and EINVAL from SO_PEERPIDFD then means it was reaped.
Keeping or dropping it is the parent's call.

### [LOW] The record's doc says every config writer records

**Location:** `internal/hubevents/doc.go`

**Issue:** The Goal limits config events to `lym config`'s set, unset and editor save, the hubreconcile walk and the dobby's reinterpretations, and the diff delivers exactly those.
The new doc sentence claims more: `internal/hardencli/cli.go:293`, `internal/gatecli/pair.go:380`, `internal/shuttleengine/claudeengine/accountmigrate.go:77`, `internal/loomcli/pawlwiring.go:232` and `lym config reconcile` rewrite layer files without an event.
The code-affected-set lens filed this as a missing-coverage `design` finding; since the Goal's list closes the scope, it is kept as a doc correction.

### [LOW] A chase nobody received is recorded as a chase

**Location:** `internal/dobbyengine/severe.go:587-592`

**Issue:** Under `full`, `ErrNoOrchStrand` counts as chased so the stall can move on to its Slack post.
The event, though, says the chase line went out, which no orch received.
The severe post that follows records its own event, so dropping this one loses nothing.

## Rejected

- hubreconcile's bare `hubreconcile` actor (code-affected-set, LOW): PATTERN-agent-addressing governs the names of agents and creel addresses; hubreconcile is neither, and D9 asks only that it name itself.
- `dobbyActor` returning an empty actor when the shortname does not read (code-affected-set, LOW): a hub whose shortname does not read already fails the dobby's own creel posts; the case is a broken hub, not a path to guard here.
- A `tender pause --hold` whose intent record fails after the hold entry is written records no event (code-correctness, LOW): the verb fails with a way forward to run the pause again, and the rerun takes the already-paused path, sets the hold and records the event.
- `KindTriage`'s comment calls it the orch's triage while the dobby records the triage line under it: the block is the shared one the added entry fixes byte for byte, so this diff may not change it.

## Focus verdicts

- Once-per-halt: `RunState.HaltEvent` survives the tick's other state writes, which each mutate only their own field under `UpdateState`; `recordOwed` deletes the run's entry only once the run leaves the list. Child halts, owner halts among them, are read through `runNotice` whatever the autonomy level; a batten run's own halt is read only by the severe pass under autonomy, which matches "a halt it reads". The event carries the settle stamp. Not a defect.
- Stop-settling verbs: the goto hook fires after the move is written, and loom's `gotoAdmitted` is armed in `PersistentPreRunE` before the `RunE` wrapper reads it; resume records on both successful wakes; batten cancel skips EndOnly; decision add and replace record only after the commit or a landed amendment. Not a defect, beyond F5's chase.
- Locks: the goto event is appended under the run lock and the creel post's event inline in the post path, each bounded by the recorder's five-second wait; no caller holds the board write lock when it appends, since configcli and hubreconcile record after their commit returns. Not a defect.
- Config values: machine and local layer values reach the pushed record, but the slack template states tokens and channels are never config; no secret key was found in the templates.
- Loosened checks: each widened assertion in configcli, hubreconcile and the new loomcli test has a `Loosened-Check:` trailer with an observed cause.
- Text criteria: D7 and D12 land as asked; heddle's shipped `board-policy.md` carries the Tasks exception, as the Goal's Takes line allows, since `plugins/ly/skills/board-policy` does not exist.
- Change description: its claims hold against the diff, apart from F2, which its hubreconcile bullet does not claim either way. One-way door and `board` blast radius are fair calls.
