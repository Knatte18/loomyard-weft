---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:78
    summary: "An action that waits on a member task of a beam starts once that task has landed into the beam, before its code is in the prime"
    fix: "In D3, add after the depends_on bullet: a write that adds to an action's depends_on an entry under an open beam is refused, and the refusal names the outermost open beam above it as the entry to wait on, since a done member has landed only into its beam. State the bound: an entry moved under a beam after the write counts as met once it lands there. Do not solve it by judging the wait at the start, since a Land row's prune removes the done member and strips it from depends_on while the beam is still open. Add the refusal as a row of the D3 Tier0 criterion."
    origin: lens:walkthrough
  - id: F2
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:107
    summary: "The start conditions of D3 are read once before an unlimited wait for two locks, so a front task or an adopt hold that arrives during the wait does not stop the script"
    fix: "In D4 step 5, let the runner also read, with both locks held, whether a front task is open in the prime and whether an adopt hold stands, and end as \"not started\" when either is so. Say there too that step 5 reads the script's command and settings from the config, and that a script gone by then ends as failed with the reason D3 gives. Widen the sentence on \"not started\" after the steps to name these two causes, and add a front task filed during the wait to the pause case of the D4 criterion."
    origin: lens:walkthrough
  - id: F3
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:146
    summary: "A stop can be overridden by an outcome the stop itself caused, up to a script that traps the signal, exits 0 and settles as done"
    fix: "In D4, let the runner read the stop mark right before step 7 and again in step 8 before it writes any outcome; when a mark stands it runs no script, or records the failure \"stopped by\" with the caller, never a success, an exit code or \"not started\". In D5, replace the rule that a recorded outcome wins over a stop mark with: an outcome recorded before the mark wins, which the runner's read before its write ensures. In D5, settle a mark with no outcome only once the runner is dead by D5's own rule. Add to the D5 criterion the row of a mark with a live runner, which settles nothing yet."
    origin: lens:walkthrough
  - id: F4
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:243
    summary: "D4, D5 and D10 rest on process ends that do not exist as described: runproc signals nothing on Windows, has no end for a group whose recorded leader is gone, and the shell is tied to the runner only on Linux"
    fix: "In D5, name proc.KillTree over the group recorded with its pid, group id and start time as what ends a dead runner's leftovers, as endStrayLine in internal/gatecli/detachfront.go does, in place of an unnamed end. In D4, say that on Linux the parent-death signal ends the shell, and that on Windows the runner holds a named kill-on-close job through proc.HoldNamedJob, as internal/shedverbs/loop.go does. In D10, say that on Windows the verb ends that job through proc.TerminateNamedJob, since every end of internal/runproc signals nothing there. Unverified: whether a process a script leaves running on purpose, such as a replaced farm listener, breaks away from that job; if it does not, say in D10 that on Windows it ends with the runner. Name internal/runproc/end.go, internal/verifyrun/tie_linux.go and tie_other.go as the evidence."
    origin: lens:bound-breaker
  - id: F5
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:66
    summary: "The guard D2 names covers only --set and --unset, so the hub's orch passes on the editor path of the action module"
    fix: "In D2, replace the clause naming the existing guard with: the refusal reads the strand name as refuseAgentTrustedLoginsWrite in internal/configcli/hubwide.go does, but covers the whole module, in every layer, on --set, --unset and the editor. A write of the shipped template, such as a reconcile, sets no value of its caller's choosing and stays allowed. Add the editor path to the D2 criterion's refused writes, and correct the first bullet of Notes for the plan writer to say that the named function is called only for --set and --unset."
    origin: lens:bound-breaker
  - id: F6
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:183
    summary: "The script runs with no strand name, so the release check and the config guard take it for the operator, and neither D2 nor D6 states that"
    fix: "Add to the Bound of D6, and refer to it from the Bound of D2: an action's script runs with no strand name, as a landing.deploy command does, so a lym call it makes passes as the operator's. Tracked code that an agent landed and that a script without operator_release runs can therefore release another action or write the action config. What bounds it is that the operator alone names scripts in the config, so the docs tell them to give operator_release to every script whose tracked code agents change and that they do not trust with the operator's rights. Add that sentence to the overview's review criterion for D2, D4, D6 and D7."
    origin: lens:bound-breaker
  - id: F7
    severity: MEDIUM
    class: consistency
    location: _lym/discussion/decision-record.md:237
    summary: "D9 refuses any change of depends_on or holds on a running action, while D6 and D7 have the board rewrite both at a prune, a removal, a merge or a rename of another entry"
    fix: "Add to the D9 sentence: slugs that the board strips or rewrites by itself, as D6 lists them, go through on a running action. Add to the D9 criterion that the prune by the Land row of a task the action waited on succeeds while the action runs."
    origin: lens:interactions
  - id: F8
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:177
    summary: "An orch's edit of a done action within its 7 days makes it a draft again, so waits on it are unmet, its holds stand and a release runs the script twice"
    fix: "In D9, extend the refusal of a change of script, depends_on or holds to a done action, from every session, with the same exception for the board's own rewrites. In D6, say that the stamp rule therefore applies to draft, released and failed actions. Add the done action to the refusals of the D9 criterion."
    origin: lens:interactions
  - id: F9
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md:278
    summary: "Steps 3 and 4 of D4 do not prevent the dirty-tree refusal of tools/deploy, which also refuses untracked files"
    fix: "Rewrite the constraint: steps 3 and 4 of D4 prevent the refusal of a changed tracked file and of a HEAD that origin lacks; an untracked file that git does not ignore passes step 3, still fails tools/deploy (dirtyError in tools/deploy/main.go reads git status --porcelain), and the action then ends as failed with that output. Add to the overview's review criterion that the worked example says to keep the prime free of untracked files."
    origin: lens:bound-breaker
  - id: F10
    severity: LOW
    class: design
    location: _lym/discussion/decision-record.md:88
    summary: "An open front task that waits on an action, directly or through a task the action holds, blocks that action for good, and the cycle check does not see it"
    fix: "In D3, add to the edges of the cycle check: an action waits for every open front task of the prime, since one holds its start. A write that makes a front task wait on an action, directly or through a held task, is then refused. The edge serves that check alone. Add this case to the cycle row of the D3 criterion."
    origin: lens:interactions
  - id: F11
    severity: LOW
    class: design
    location: _lym/discussion/decision-record.md:174
    summary: "The operator's stamp can cover a release they did not give: it survives a later release by an orch, and a replay can join it with another machine's change of script"
    fix: "In D6, say that every release writes the stamp anew, so a release by any other session clears it, and that the stamp keeps the name of the script it was given for. The dobby starts an action with operator_release only when the stamp's script is the entry's script, and otherwise makes it a draft. The replay merges an entry field by field (internal/entrymerge), so clearing the stamp at the write does not cover two machines. Add both cases as rows of the D6 criterion's table."
    origin: lens:interactions
  - id: F12
    severity: LOW
    class: design
    location: _lym/discussion/decision-record.md:163
    summary: "The claim that the wait for the re-exec always ends covers only held runs; past the 4-minute hold the dobby waits without a limit for a moment with nothing in flight, and no line reports it"
    fix: "In D5, replace \"always ends\" with the fact: a held run keeps no pass in flight, the dobby holds new passes for 4 minutes (reexecHoldBound in internal/dobbyengine/reexechold.go), and after that it waits for a moment with nothing in flight. Give the wait a limit of 30 minutes from the recorded success, after which the dobby settles the success at once with the report that it needs a restart, as where it cannot re-exec. Add that row to the D5 settling criterion."
    origin: lens:bound-breaker
  - id: F13
    severity: LOW
    class: design
    location: _lym/discussion/decision-record.md:246
    summary: "The stop verb has no defined result on a machine other than the one that runs the script, where it would write a mark no dobby reads"
    fix: "In D10, add: the verb refuses when the machine on the entry is not this one, and names that machine as the place to run it."
    origin: lens:walkthrough
  - id: F14
    severity: LOW
    class: design
    location: _lym/discussion/decision-record.md:106
    summary: "The runner holds the parent lock that the pusher's reset of a dropped landing needs, so in that case the push wait can only run out"
    fix: "Add to the lock-order constraint: the pusher's parent reset (resetUnderParentLock in internal/runpusher/parentseams.go) makes one attempt at the parent lock and never waits, so it cannot deadlock with the runner. When the pusher owes such a reset, step 4 runs out after 10 minutes, the action fails with that step named, and the pusher makes the reset once the lock is free."
    origin: lens:existing-paths
  - id: F15
    severity: LOW
    class: design
    location: _lym/discussion/decision-record.md:272
    summary: "The no-deadlock claim does not cover the script, which holds up itself when it calls a lym verb that waits for the land lock or the parent lock"
    fix: "Add to the constraint: the claim covers lym's own steps; a script that calls a lym verb which waits for the prime's parent lock or the land lock waits for its own runner until timeout_min ends it as failed. Add to the overview's review criterion for D4 that the docs tell a script's author to call no such verb."
    origin: handler
  - id: F16
    severity: LOW
    class: design
    location: _lym/discussion/decision-record.md:100
    summary: "D4 does not say what the runner does where no scope starts, as on Windows, on a host with no user bus or after a refused start"
    fix: "In D4, add: where no scope starts, the runner goes on where it was started and logs the cause, as the dobby does in internal/dobbyengine/scope.go. On a host whose dobby did get a scope, the script then counts against the dobby's memory cap."
    origin: handler
  - id: F17
    severity: LOW
    class: design
    location: _lym/discussion/decision-record.md:318
    summary: "Three stated behaviors have no acceptance criterion: the 10-minute limits of D4, the hibernate and pause wait reason that names the action, and the tolerant read of a run record"
    fix: "Add to the list read by the reviewer, asking for no new test: \"Review: D4: the clean wait, the prime lock, the pull and the push wait each have a limit of 10 minutes, and a failure names the step that ran out.\" \"Review: Constraints: the wait reason of hibernate and of a hub pause names the action while its runner holds the land lock.\" \"Review: Constraints: the dobby and the runner ignore a field of the run record they do not know and take a missing one as unset.\""
    origin: handler
---

The design holds: an entry kind of its own, a detached runner under both landing locks, and a dobby that settles from a record.
No finding overturns a decision, and no declared `PATTERN` change contradicts its decision.
The findings are missing cases, wrong facts about existing code and unstated bounds, each fixed inside the record.

## Focus entries, with the verdict on each

1. **D4 lock order and self-waits.** No deadlock in lym's own steps.
   Only the `Land` row takes the land lock, and the pusher's parent reset tries the parent lock once.
   The claim leaves out that reset (F14) and the script's own calls (F15).
2. **Attack surface.** The strand-name bound is stated in D2 and D6, but the editor path (F5) and the script itself (F6) are not covered.
   The stamp has two gaps (F11).
   The hub view opens the board with no strand name, so its release counts as the operator's, as D6 intends.
3. **Hold coverage.** Not a defect.
   Queue, batch, pull request and the move under the lock are covered, `landMergedBeam` lands only beams, and front tasks are refused.
   Merges on GitHub and beams on another machine are stated bounds.
4. **State machine.** Four cases lack one outcome: a stop against an outcome (F3), an edit of a done action (F8), a rewrite of a running one (F7) and the open-ended re-exec wait (F12).
   A `replaces_lym` success that changed no binary settles at once, since the dobby already runs the installed one.
5. **Facts.** True for a moved HEAD and for the release key.
   Wrong for untracked files (F9) and for the process ends (F4), and silent on a scope that does not start (F16).
6. **Acceptance criteria.** The tests asked for fit the test-economy rule; three behaviors are left to infer (F17).

### [MEDIUM] An action can run before the code it waits for is in the prime

**Location:** `_lym/discussion/decision-record.md:78`
**Issue:** `metBelow` in `internal/boardengine/dependency.go` answers true for every done entry and never looks at its beam.
A member that landed into its beam is done, so the action runs at a prime tip without that code and settles as `done`.
The Goal promises a start once the entries "have landed".
The lens proposed judging the wait at the start, but `Store.Prune` strips the done member first, so the fix refuses the wait at the write.

### [MEDIUM] Start conditions are not read again after the lock wait

**Location:** `_lym/discussion/decision-record.md:107`
**Issue:** The runner can queue behind a landing for a long time.
If that landing breaks the prime and a front task is filed, step 5 still passes and the script deploys the broken tip, which D3's rationale rules out.
It is also not said when the command and settings are read.

### [MEDIUM] A stop loses to an outcome it caused

**Location:** `_lym/discussion/decision-record.md:146`
**Issue:** `internal/runproc` sends SIGTERM and waits 5 seconds before SIGKILL, and it signals the script's processes too.
In that time the runner can record an exit code, "not started" or a success, and D5 lets each win over the mark.
That breaks D10's own bound that the verb never marks anything done.

### [MEDIUM] The process ends the record relies on differ from the code

**Location:** `_lym/discussion/decision-record.md:243`
**Issue:** Every end in `internal/runproc/end.go` returns at once on Windows, so a stop there leaves the script running with both locks while the dobby settles it as failed.
`tieToParent` does nothing off Linux.
No `runproc` end takes a recorded group whose leader is gone; `proc.KillTree` does, and `internal/gatecli/detachfront.go` uses it for this case.

### [MEDIUM] The config guard misses the editor path

**Location:** `_lym/discussion/decision-record.md:66`
**Issue:** `refuseAgentTrustedLoginsWrite` has one call, on the keys of `--set` and `--unset` (`internal/configcli/configcli.go:563`).
The editor path runs `refuseHubWrite`, which lets the hub orch's slug-free name through; only the terminal check stands in the way.

### [MEDIUM] A script passes as the operator

**Location:** `_lym/discussion/decision-record.md:183`
**Issue:** D4 step 7 strips the strand name, and an empty strand name is how the board and the config guard recognise the operator.
D1's bound says only that a tracked script changes with a landing, not what that script may then do.

### [MEDIUM] The lock on a running action blocks the board's own rewrites

**Location:** `_lym/discussion/decision-record.md:237`
**Issue:** The normal path hits this.
The action starts when its last dependency is done, and that task's `Land` row then prunes the board, which strips the slug from the running action's `depends_on`.
D6 exempts such rewrites from the stamp rule only.

### [MEDIUM] A done action can be made a draft by an edit

**Location:** `_lym/discussion/decision-record.md:177`
**Issue:** D6 drafts every stamped entry whose fields another session changes, and D9 locks those fields only while the action is `running`.
D1 allows no such step back from `done` by a status write.

### [MEDIUM] An untracked file still fails the deploy

**Location:** `_lym/discussion/decision-record.md:278`
**Issue:** `dirtyError` in `tools/deploy/main.go` refuses any output of `git status --porcelain`, and step 3 waits for tracked files only.
One stray file fails the first use of this feature after landings have waited for it.

### [LOW] A front task and an action can wait on each other

**Location:** `_lym/discussion/decision-record.md:88`
**Issue:** `openFront` in `internal/dobbyengine/starts.go` counts a released front task as open whether or not its waits are met.
Its `depends_on` can name an action, and D7 refuses only the direct hold.

### [LOW] The operator's stamp can outlive what it covered

**Location:** `_lym/discussion/decision-record.md:174`
**Issue:** An operator's release that failed leaves its stamp, and an orch's later release does not clear it, so turning `operator_release` on afterwards finds a stamp.
Across machines, one side's change of `script` and the other side's stamped release merge field by field.

### [LOW] The re-exec wait has no upper limit

**Location:** `_lym/discussion/decision-record.md:163`
**Issue:** `reexecWhenIdle` needs a moment with no pass, teardown or other step in flight.
On a busy hub passes can overlap after the hold ends, and the action stays `running` with everything behind it blocked in silence.

### [LOW] Stop on another machine is undefined

**Location:** `_lym/discussion/decision-record.md:246`
**Issue:** The board is shared between machines, but the run directory and the process records are local to the one that runs the script.

### [LOW] The pusher's reset cannot run while the runner waits for it

**Location:** `_lym/discussion/decision-record.md:106`
**Issue:** `payOwedSteps` in `internal/runpusher/parent.go` resets the parent past a dropped landing, and `resetUnderParentLock` fails while the runner holds the lock.
The end is clean and the case is rare, so stating it is enough.

### [LOW] A script can wait for its own runner

**Location:** `_lym/discussion/decision-record.md:272`
**Issue:** The constraint concludes that the order "cannot deadlock".
A configured script may call any lym verb, and one that queues for the prime's parent lock waits until the timeout with all landings held.

### [LOW] No outcome when the scope does not start

**Location:** `_lym/discussion/decision-record.md:100`
**Issue:** The record states the move into a scope as a fact.
`internal/dobbyengine/scope.go` shows hosts where none starts, and the dobby itself goes on without one.

### [LOW] Three behaviors have no acceptance criterion

**Location:** `_lym/discussion/decision-record.md:318`
**Issue:** The rubric asks that no check is left for the reviewer to infer.
None of the three has failed before or guards a costly mistake, so a review line fits and a test does not.

## Rejected

- existing-paths 2, the fix of taking the parent lock only after the push wait: a landing could then move HEAD between the wait and the lock. The defect itself is kept as F14, at LOW.
- existing-paths 3, that `PATTERN-child-processes` bars any other end of the leftover group: `internal/gatecli/detachfront.go` already ends such a group through `proc.KillTree`. The rest is kept in F4.
- interactions F4, that the mark should win over every outcome but a success: the walkthrough case shows a success caused by the stop, so F3 has the runner read the mark before it writes.
- handler, an older lym drops `script` and `holds` when it writes the board: it keeps unknown keys per entry (`internal/boardengine/store.go`).
- handler, a paused landing that keeps the parent lock makes the runner block every `Land` row: a hub pause frees the runner, and D4 already states that `Land` rows wait from the moment it has the land lock.
