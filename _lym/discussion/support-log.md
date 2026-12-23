# Support log: actions, a board entry that runs a named script

## Interview

The session ran autonomously, so each answer below is the writer's own pick after exploring the code.

**Turn 1 — what the code does today.**
Four lookups covered the board's kinds, the dobby's starts, the landing with its locks, and config with long-lived processes.
The facts that steered the design:

- `landing.deploy` runs in the prime in batten's `Land` row, after Finalize has freed the parent lock, and holds only the land lock. This hub leaves it empty.
- `tools/deploy` renames over the binary, restarts no dobby, and exits 0 without installing when HEAD moved during the release gate.
- The dobby re-execs only once no pass is in flight, so a script run as a pass would wait for itself.
- Nothing on the board or in Finalize can hold only a landing; a pause also stops the agents.
- The board prunes done entries at every landing.
- At full autonomy an orch may write any hub-wide key without a row of its own.

**Turn 2 — scope and shape.**
Who runs it, where, and under which parent: the prime's dobby, in the prime, always under the prime.
An action belongs to no project, so no beam can be its parent.

**Turn 3 — the two points the entry leaves to settle.**
Landings wait while a script runs, through the parent lock, for every script.
`landing.deploy` is kept.

**Turn 4 — edge cases.**
A deploy that replaces the driver, a killed runner, a takeover by another machine, a pause, a hold written late, a cycle between a hold and a wait, a full run cap, a forgotten draft and a commit by hand in the prime each got an outcome in D3 to D8.

**Turn 5 — security.**
The entry names a script and never a command.
The config module is the operator's alone, the release is stamped, and a later change by an agent takes the stamp off.

**Turn 6 — testing.**
One broad flow over a real hub carries the new package; the rest are rows in existing tables and flows.

**Turn 7 — lens review.**
All six forks returned a report. Findings that several lenses raised are merged.

- existing-paths, a runner that waits through a pause blocks it for good: fixed in D4, a pause in any wait frees both locks.
- existing-paths, a status set by hand can release a running action or fake `done`: fixed in D1.
- existing-paths, bound-breaker, walkthrough, interactions, checks of `script` and `holds` on every write can block the settling: fixed in D1 and D7, only a change is checked.
- existing-paths, bound-breaker, interactions, `holds` does not follow a pruned, removed or renamed task: fixed in D6 and D7.
- existing-paths, no release stamp for the start order: fixed in D3.
- existing-paths, hibernate would name a landing as the cause: fixed in Constraints.
- interactions, walkthrough, a run settled as dead before its runner registered: fixed in D4 and D5 with a claim, a minute's grace and a check of the run id before the script.
- interactions, walkthrough, nothing carries "stopped by", and a stop after the outcome is undefined: fixed in D5 and D10 with a stop mark.
- interactions, a held front task waits for itself: fixed in D7.
- interactions, bound-breaker, adopt's `landing.deploy` takes no land lock: fixed in D4 by narrowing the claim and stating the case. Taking the lock there was rejected, since the case needs the prime to leave and return during one script.
- interactions, the failure text names a release the orch is refused: fixed in D8.
- bound-breaker, the re-exec may wait for runs the action holds: rejected. A Batten pass yields after one check, as `internal/battenshed/innerrun.go` says and as interactions and walkthrough also found; D5 now states it.
- bound-breaker, walkthrough, the dobby's settling write can be refused as an agent's release: fixed in D5.
- bound-breaker, a script outlives a killed runner: fixed in D5, with the remaining bound stated.
- bound-breaker, drivers started before the install see no holds: fixed in Constraints.
- bound-breaker, leanness, the bound on blocked landings is too low: fixed in D4 with a limit on each step.
- bound-breaker, D1's rationale claims too much: fixed in D1.
- walkthrough, no time to count the 7 days from: fixed in D5.
- board-scope, leanness, the hold is a script setting in the entry: fixed, `holds_landings` is now in D2 and D7.
- leanness, a hold written while a batch gates: fixed in D7, which now names the check right before the move.
- leanness, who parks an action, and a parked action's holds: fixed in D1 and D7.
- leanness, repeats in Scope, Auto-mode assumptions, D12, Constraints and Notes: fixed by cutting or moving them.

## Rejected alternatives

- **A batten recipe with a script row.** Batten's subject is one task worktree, and a pass in flight blocks the re-exec the deploy needs.
- **A task with a `script` recipe.** It would carry a worktree, a branch and a landing that an action does not have.
- **The dobby runs the script as its own child.** Its memory cap would count the script, and a re-exec would lose the exit code.
- **The runner writes the board and mails the orch.** An old build would then write state after the new one is installed, and the relay is the only path for the dobby's lines.
- **Landings go on while a script runs, with the commit only recorded.** The prime's files would change under the script, and `tools/deploy` would install nothing and still succeed.
- **A setting per script for whether landings wait.** No script was named that needs the prime and can stand its files changing.
- **A temporary worktree at the commit in place of the prime.** The entry says the prime, and a deploy checks the prime's own state.
- **`landing.deploy` replaced by an action made after each landing.** It would fill the board with entries, and `lym adopt root` uses the key too.
- **A hold through `lym tender pause`.** It stops the run's agents as well as its landing.
- **A hold as a parked run.** Parking belongs to the dependency wait row before the work; at Finalize it would need a second way to stop and restart a run.
- **The hold list alone, with no `holds_landings` setting.** The entry names it as a script setting that most scripts leave off.
- **An automatic retry after a failure.** A script need not be safe to run twice.
- **The orch releases a deploy on the operator's word.** The entry says no agent does.
- **An own verb for the retry.** Releasing the entry again does the same.

## Review rounds

**Round 1 — approved, 17 findings, none blocking; no decision overturned.**

- F1, a wait on a beam's member is met before its code is in the prime: refused at the write (D3).
- F2, F3, F16, the runner reads its start conditions and the stop mark again, and goes on where no scope starts (D4, D5).
- F4, the process ends are named per platform, with Windows through a named job (D4, D5, D10).
- F5, F6, the config guard covers the editor, and the script's pass as the operator is a stated bound (D2, D6).
- F7, F8, the board's own rewrites go through on a running or a done action, and a done one refuses edits (D6, D9).
- F9, F14, F15, untracked files, the pusher's reset and a script's own lym calls are stated (Constraints).
- F10, a front task that waits on an action is a cycle (D3).
- F11, the stamp names its script and every release writes it anew (D6).
- F12, the wait for the re-exec ends after 30 minutes (D5).
- F13, the stop verb refuses on another machine (D10).
- F17, three behaviors got a review line (Acceptance criteria).

## Question ledger

- Do landings wait while a script runs? Resolved: yes, always (D4). Auto-pick: the named commit is then true, and the timeout bounds the wait.
- What becomes of `landing.deploy`? Resolved: kept (D11). Auto-pick: a different need, and `lym adopt root` relies on it.
- Which dobby starts an action? Resolved: the prime's (D3). Auto-pick: it runs in the prime and has no project.
- When is a deploy done? Resolved: once the dobby runs the installed binary, or 30 minutes after the recorded success with a report that it needs a restart (D5). Auto-pick: a task that needs the new version should not start from the old one, but a busy hub must not block it in silence.
- Who writes the script config? Resolved: the operator alone (D2). Auto-pick: otherwise an orch at full autonomy could lift the release rule.
- Does a draft action already hold landings? Resolved: yes (D7). Auto-pick: the hold must stand before the operator releases the deploy.
- Does a failed action keep its holds? Resolved: yes (D7). Auto-pick: the entry says that what waits stays waiting.
- Does a held run take a run place? Resolved: no (D7). Auto-pick: otherwise held runs could starve the tasks the action waits for.
- How long does a done action stay? Resolved: 7 days (D9). Auto-pick: the entry wants the commit shown, and landings prune at once.
- What is the default timeout? Resolved: 60 minutes (D2). Auto-pick: it covers a deploy with its release gate on most days, and each script can set its own.
- Who may write an action's status by hand? Resolved: only a release or a return to draft (D1). Auto-pick: `done` by hand would fake the script.
- Is a stop verb needed? Resolved: yes (D10). Auto-pick: a hanging script blocks landings.
- What happens on a takeover by another machine? Resolved: failed, outcome unknown (D5). Auto-pick: running it twice may do harm.
- Tools that failed: `lym beam autonomy` refuses to run in a task worktree and was read from the prime instead.
