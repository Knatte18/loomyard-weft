---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:116
    summary: "D5 judges the outsider_text mark per issue the note names, from a read apart from the one that fetched the text, so outsider text reaches automatic triage unmarked: a verb-started strand over a mixed listing writes Y's text under trusted issue X, and an outsider comment deleted between the agent's read and its write leaves no trace at the write-time trust read."
    fix: "In D5, judge the mark per strand, not per named issue. The intake record keeps, per issue of its listing, whether any read during the strand's life saw an author other than the token's login: the start's listing, every `lym board intake list` from the strand, and every import. Every note the strand creates, folds into or relabels gets outsider_text when the record holds any such issue at write time, so a dobby start whose listing stays trusted is unaffected. `lym board intake import` from any caller judges trust from the same read that fetched the content it writes, never a second read. Rewrite D5's last rationale sentence to the per-strand rule, and add to the D5 acceptance bullet one case: a strand over a mixed listing writes a note naming the trusted issue and the note is marked."
  - id: F2
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:211
    summary: "D9 makes configengine.Set and configengine.Unset write config events through hubevents, but hubevents implements fabricengine.BoltReplayer and takes the board lock through fabricengine, and fabricengine imports configengine, so the decision is an import cycle and makes fabric reach above fabric, against PATTERN-fabric-boundary."
    fix: "In D9's config bullet, move the event writes off configengine: name `internal/configcli` as the site that writes one event per changed key for `lym config` set, unset and the editor's save, and have each program that rewrites config through configengine, such as the dobby's reinterpretation and hubreconcile's walk, write its own event at its call site with itself as actor. State that configengine imports no hubevents. Unverified: that the editor's save lives in `internal/configcli`; the grep read only that `internal/configcli/configcli.go` calls configengine.Set or Unset."
  - id: F3
    severity: BLOCKING
    class: design
    origin: handler
    location: _lym/discussion/decision-record.md:288
    summary: "The D2 acceptance criterion asks for a tier1 CLI test whose one check is the refusal of `lym board intake start` against a live record, a test of its own for one refusal that guards nothing critical, which PATTERN-refusal-way-forward forbids."
    fix: "Drop the D2 tier1 criterion and add the refusal as one step of the D9 tier1 CLI test: with an intake record naming a live strand, `lym board intake start` is refused naming the strand."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:140
    summary: "D6 fills the held set only when the dobby has no seen set, so bug notes filed while the prime sat below full are unseen when full returns and are listed new and due, turning that backlog into tasks against D6's own rationale."
    fix: "In D6, have the dobby, on the first tick on which the prime's resolved beam.autonomy is full after a tick on which it was not, put every unseen bug note into the held set, as it does on a first run; record the last level seen in the dobby's state record for that comparison."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:108
    summary: "D5 lets an intake strand add any label to any existing note, so an agent steered by an issue can label an operator's enhancement or research note bug and push it into automatic triage, and D5's bound does not name this."
    fix: "In D5's allowlist, narrow the label-only upsert to module labels: an intake strand's upsert that adds a type label such as bug to an existing note is refused, naming a new note as the way forward. Say so in D5's bound."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:158
    summary: "D7's rule acts on any [dobby triage] line, whatever its creel sender, and the orch's re-check cannot see the held set or the autonomy filter, so a line posted by another strand makes the orch bundle and release held or non-full notes."
    fix: "In D7's first bullet, add that the orch settles a [dobby triage] line only when creel stamps its sender as the hub's DOBBY program, and leaves any other such line unacted. Add it to the D7 bound."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:192
    summary: "D8 names a lock timeout as a failed append, but lock.AcquireWriteLock blocks with no timeout, and D5 puts GitHub reads inside the board's write section that holds the same lock, so every board write and every event append waits on GitHub with no bound and can hang its verb."
    fix: "In D5, make the trust read before the write section takes the lock and pass the verdict in, refusing the write when the read failed. In D8, have a caller that does not hold the lock take it with lock.AcquireWriteLockWithin (internal/lock/lock.go:62) under a stated wait, and a timeout there is the failed append that is logged and never fails the verb."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:209
    summary: "D9's event for a board change the replay reports lost or refused names no writer: replay runs in fabricengine, which only logs Lost and Refused and may not import hubevents, and the board replayer's Apply runs mid-replay under the pull's board lock, where an append would write the Bolt tree mid-replay or deadlock on the lock."
    fix: "site not found — in D9, either drop the replay-loss event or name the writer: a board caller above fabric that receives the replay outcome after the pull returns and its lock is released, appending under a fresh board lock. Unverified: that any board caller receives the outcome today; fabricengine/bolt.go logs it in logReplay, and the fixer states in D9 that fabric returns it to that caller."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:190
    summary: "D8 leaves an appended event line uncommitted until the pusher runs, and while the event file is dirty a pulled board write (the landing's done mark through SetStatusPushed, SetAheadOf, owner claims) meets origin's commit to that same file and is refused as a dirty Bolt; event appends from config, loom and dobby open that window far more often than board writes do today."
    fix: "In D8, have an append made outside the board's write section commit its line in the same lock hold, scoped to the event file, and state that a pulled board write never meets an uncommitted event line."
  - id: F10
    severity: MEDIUM
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:60
    summary: "D5's guard judges a write by the writing strand's name, which the board receives as Config.StrandName, but D2's intake record holds the strand GUID and no name, and D5 says the record names the strand as live without saying how the board reads liveness."
    fix: "In D2, add the strand's full agent name to the intake record, and in D5 state that the guard compares Config.StrandName with that name and counts the record as naming the strand while the record exists, the dobby clearing it at conclusion per D4."
  - id: F11
    severity: MEDIUM
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:112
    summary: "D5 refuses an intake strand's fold into a task and names leaving the change to the agent's parent through creel as the way forward, but D2 says the agent sends no message, so the refusal names a step the agent may not take and the issue is left unsettled."
    fix: "In D5, make the way forward of a refused fold a new note naming the issue, and in D2 add to the stencil's outcome rules that a fold the board refuses becomes a new note, as role-intake.md already does for a run-held entry."
  - id: F12
    severity: LOW
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:208
    summary: "D9 records status changes but no run row status write, without naming what tells them apart in the write section, and pulled board writes (SetStatusPushed, SetAheadOf, owner claims) commit outside the write section, so D9 neither events nor excludes them."
    fix: "In D9's first bullet, name the rule that tells a run's row status write from an evented status change, such as the writing strand being a run agent's, and either name the pulled board writes as evented with the site and lock holder that appends them or exclude them as row status writes are excluded."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:140
    summary: "D6's 'a dobby with no seen set' does not tell an absent seen set from an empty one, so a first run with no bug notes could read back as no seen set and hold every later bug note forever."
    fix: "In D6, key the first-run hold on a stamp the dobby records in its state record when it first runs triage, not on the seen set's presence."
  - id: F14
    severity: LOW
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:162
    summary: "D7's orch checks outsider_text only at its first lym board get, so a note marked between that read and the promote, by an import fold or a merge, is promoted and released."
    fix: "In D7, add that the orch reads the kept entry again after its merges and before it promotes, and leaves the bundle a note when it now carries outsider_text."
  - id: F15
    severity: NIT
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:296
    summary: "The D9 acceptance criterion reads one event each with actor, entry and why, including for a config set, but D10 says config events carry no entry."
    fix: "In the D9 acceptance bullet, read the config set's event with actor and why, and the entry only for the board upsert and the decision add."
  - id: F16
    severity: NIT
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:158
    summary: "D7 lets the orch file tasks under full, but role-autonomy.md's Severe halts list still says the orch files no task beyond a merge task, and D7 does not amend it."
    fix: "In D7, add that role-autonomy.md's severe class 2 sentence names the Full autonomy triage exception beside the merge task."
---

# Discussion review — round 1

The forks ran the interactions, existing-paths, bound-breaker and walkthrough lenses; their reports are saved beside this file.

Focus verdicts, in the directive's order:

- D7 and D12: the board's task guard admits the orch (`internal/boardengine/taskguard.go:35` refuses only run-agent sessions), so the record's claim is pinned. The board entry's Open section leaves drafts versus release to Discussion, so this is the writer's pick, not a parent question. D7's bound names the role text as its only hold. F6, F14 and F16 are the gaps.
- D5 and D3: F1, F5, F7, F10 and F11.
- D8 and D9: `commitDirty`'s lock and the claim rule are pinned by code citations. F2, F7, F8, F9 and F12 are the gaps.
- Acceptance criteria: the D1–D6, D5 and D8 bullets are one broad test each, with cases as assertions. The D2 tier1 refusal test is the one per-case ask (F3).
- D2 to D6 consistency: F4, F10, F11 and F13.

### [BLOCKING] The outsider mark is judged per named issue and from a separate read

**Location:** `_lym/discussion/decision-record.md:116`
**Issue:** `lym board intake start` lists every open issue, so the agent's context holds untrusted text. It can then upsert a note whose `issues` names only a trusted issue of the same listing, and the note lands unmarked. Separately, the text and the trust come from two reads, so an outsider comment deleted between them leaves the note unmarked. Either note then enters D6 and becomes a task under D7.

### [BLOCKING] Config events from configengine form an import cycle

**Location:** `_lym/discussion/decision-record.md:211`
**Issue:** `internal/fabricengine/config.go`, `junctionnames.go`, `pushclassified.go` and `warpexclude.go` import `configengine`. `hubevents` must import `fabricengine` for `BoltReplayer` and the board lock path, so `configengine` importing `hubevents` closes a cycle and pulls fabric above itself.

### [BLOCKING] A tier1 test of its own for one refusal

**Location:** `_lym/discussion/decision-record.md:288`
**Issue:** `pattern/PATTERN-refusal-way-forward.md:9-11` tests refusals broadly and never one test per refusal, unless the refusal broke before or guards something critical. The intake-start refusal is neither.

### [MEDIUM] The held set misses a backlog built while full was off

**Location:** `_lym/discussion/decision-record.md:140`
**Issue:** Triage, and the seen-set update with it, runs only under `full`. Notes filed while the prime sat at `true` are unseen when `full` returns. They are listed `new` and come `due` at once.

### [MEDIUM] A label-only upsert can add bug to any note

**Location:** `_lym/discussion/decision-record.md:108`
**Issue:** D6 defines a bug note by the `bug` label. D5 lets the intake strand add any label to an existing note, so outsider text can steer an operator's note into triage.

### [MEDIUM] The orch never checks who sent a triage line

**Location:** `_lym/discussion/decision-record.md:158`
**Issue:** The held set and the autonomy filter live only in the dobby. The orch's `lym board get` re-check cannot see them, so a line from any other strand makes held or non-full notes into tasks.

### [MEDIUM] The board lock never times out, and D5 calls GitHub under it

**Location:** `_lym/discussion/decision-record.md:192`
**Issue:** `internal/lock/lock.go:31-40` blocks until the lock is free. `internal/boardengine/board.go:112-120` holds the lock across the write section, where D5 puts `GET /user` and the issue and comment reads.

### [MEDIUM] No site writes the replay-loss event

**Location:** `_lym/discussion/decision-record.md:209`
**Issue:** `internal/fabricengine/bolt.go:505-519` only logs `Lost` and `Refused`. PATTERN-fabric-boundary keeps fabric from importing `hubevents`, and a replayer's `Apply` runs mid-replay under the pull's lock.

### [MEDIUM] An uncommitted event line blocks pulled board writes

**Location:** `_lym/discussion/decision-record.md:190`
**Issue:** The existing-paths fork traced `writePushed` through `PullThenCommitWritten` to a dirty skip when origin's commit touches a locally modified file. Under D8 the event file is that file on nearly every commit.

### [MEDIUM] The intake record holds no strand name for D5's guard

**Location:** `_lym/discussion/decision-record.md:60`
**Issue:** `internal/boardengine/config.go:60-62` hands the board a full agent name, while D2's record holds a GUID.

### [MEDIUM] A refused fold's way forward is a message the agent may not send

**Location:** `_lym/discussion/decision-record.md:112`
**Issue:** D2's agent sends no message, yet D5 tells it to leave the change to its parent through creel.

### [LOW] D9 does not say which status writes are events

**Location:** `_lym/discussion/decision-record.md:208`
**Issue:** A release, a driver's row write and a landing's done mark all reach the board as status writes, and the pulled ones commit outside the write section.

### [LOW] An empty seen set and no seen set are not told apart

**Location:** `_lym/discussion/decision-record.md:140`
**Issue:** If an empty set reads back as absent, a first run with no bug notes holds every later note forever.

### [LOW] A note marked after the orch's read is still promoted

**Location:** `_lym/discussion/decision-record.md:162`
**Issue:** The orch checks for the mark once, before its merges, and an import fold or a merge can set it in between.

### [NIT] The D9 criterion asks for an entry on a config event

**Location:** `_lym/discussion/decision-record.md:296`
**Issue:** D10 groups entry-less events such as config changes on their own, so a config event has no entry to read.

### [NIT] role-autonomy.md still says the orch files no task

**Location:** `_lym/discussion/decision-record.md:158`
**Issue:** `contracts/orchrole/role-autonomy.md:37` says "you file none beyond a merge task", which D7 makes untrue under `full`.

## Rejected

- Bound-breaker finding 8, a rolled-back board write leaving an event: D9 says "every committed board write", so an append before the commit point would be a plan error, not a record defect.
