# Support log — tmux-verbs-outside-tent

## Interview

The session ran autonomously with no advisors; each turn below is a question the writer put to itself, with its pick.

### Turn 1 — Which daemon carries the requests?

Exploration found four processes outside every tent: creel's daemon (unix socket, JSON-lines protocol, kernel peer placement),
the area supervisor (unix socket, area hubs on Linux only), the dobby (no socket, file intake) and the pusher (no socket).
Recommended: creel's daemon, since every tent already reaches its socket for mail and it already places callers by the kernel.
Alternatives: the reed watchdog with a new socket; a new broker daemon; the area supervisor.
Pick: creel's daemon (D1), auto-pick.

### Turn 2 — How does a request name its caller?

Creel's daemon reads SO_PEERCRED and SO_PEERPIDFD and walks the peer's ancestry to the strand whose pane holds it; `LYM_STRAND_NAME` is only a claim it checks.
Strand names carry the slug and role (`internal/agentname`).
Tenter runs each program in its own PID namespace, and the kernel reports the peer pid in the reader's namespace.
Pick: the strand creel places; slug and role from its name; environment never trusted (D2), auto-pick.
Revised in turn 7: the name comes from a guarded identity record, not from reed's state.

### Turn 3 — Which requests?

The verbs that reach reed use spawn, remove, end, hold, relaunch, send text, send key, paste, capture, operator activity, wait mark and status.
Typing, keys and capture are what reach an unconfined pane shell.
Recommended: start, list, end and relaunch, with no text, keys, capture or command line.
Pick: D3, auto-pick.

### Turn 4 — Where does a started run's loop live?

Shuttle's run loop types guarded follow-ups and stops the run; creel's daemon restarts when its binary is replaced.
Recommended: the daemon spawns a detached host runner from validated fields.
Alternative: the daemon holds the run loop itself.
Pick: D5, auto-pick.

### Turn 5 — Scope per caller

A task strand's run is its slug; the orch parents runs and today ends, relaunches and lists their strands through tender, cancel, teardown and status.
Pick: D4, auto-pick.

### Turn 6 — How is "no tmux socket in a tent" held?

lym writes no policy.
tenter handles Landlock's RESOLVE_UNIX at ABI 9, so a granted socket directory is the one way in, and tenter goes on without Landlock on a machine lacking it unless the policy requires it.
Recommended: the tenter check start also tests a connect and refuses the launch (D7).
Pick: D7, auto-pick; revised in turn 7 to canary sockets in both tmux socket directories.

### Turn 7 — Lens review

Every lens returned a report.
Findings, merged across lenses, with what was done:

- bound-breaker 1 (BLOCKING), `reed.json` is writable from a tent, so placement through its strand names is forgeable — fixed: D2 places through a reed-written identity record in the per-user state directory; the tmux-tier criterion forges `reed.json` too.
- existing-paths 1 (BLOCKING), reed's `Parent` is the run's parent, not the starting strand — fixed: the identity record holds the starter, `Parent` keeps its meaning (D2, D4).
- walkthrough 1 and bound-breaker 3 (BLOCKING), a symlinked prompt file read by the host runner leaks files outside the tent — fixed: the prompt travels as text, and the runner reads no named file (D5).
- bound-breaker 2 (BLOCKING), a task strand could start an orch-role strand — fixed: no caller starts the orch role (D4, D5).
- bound-breaker 4 (BLOCKING), D7 probed one socket while `/tmp/tmux-<uid>` holds every hub's and the user's default server — fixed: canary sockets in both tmux socket directories (D7); the Goal now names the user's tmux sockets.
- interactions F1 (BLOCKING), creel's client reads strands hub-wide and `list` is scoped — fixed: creel's client makes no reed read in a tent, its daemon resolves recipients (D6).
- walkthrough 2 and 3, existing-paths 3 (MEDIUM), loom resume, tender revive and the account move send or relaunch differently than a replay — fixed: `relaunch` takes a closed kind, `replay`, `account` or `loom-resume`, run in a host runner (D3, D5).
- interactions F3 (MEDIUM), relaunch held in the daemon — fixed: relaunch runs in a host runner (D5).
- interactions F2 (MEDIUM), parent and target worktree missing from the runner's argv — fixed: the broker sets the target worktree and starter itself (D5).
- existing-paths 2 (MEDIUM), nothing restarts creel's daemon after a binary replace — fixed: the dobby tick starts it while tenting is on (D1), with a criterion.
- bound-breaker 6 (MEDIUM), a relaunch while the switch is off runs untented — fixed: `start` and `relaunch` are refused with the switch off (D3).
- bound-breaker 5, interactions F6, existing-paths 5 (MEDIUM/LOW), the refusal also stops replays and gate runs — fixed: the open risk names them.
- board-scope 1 (MEDIUM), creel's socket grant depends on each hub's policy and on T10's placeholders — fixed: D1's rationale says no grant beyond creel's mail, and an open risk names T10.
- existing-paths 4 (LOW), no slug for the orch's own worktree — fixed: runner registered under the beam's slug or `runproc.HubOwner` (D5).
- existing-paths 6 (LOW), no hub socket where no hub reed runs — fixed by the canary, which needs no hub (D7).
- walkthrough 4 (LOW), runner not reaped — fixed: `proc.Reap` (D5).
- walkthrough 5 (LOW), which process sees which `TMUX_TMPDIR` in the test — fixed in the criterion.
- bound-breaker 7 and interactions F4 (LOW), the start answer can block and no join is named — fixed: the broker answers at once with the run id, and a later call joins by it (D5).
- interactions F5 (LOW), sessions started before D7 keep their reach — fixed: stated in D7's bound.
- board-scope 2 (LOW), D7 and T10 both extend the check start — rejected: a text-only overlap of one file, no design conflict.
- leanness 1, 2, 3, 4, 7, 8 (LOW/MEDIUM) — fixed: auto-mode section points at the ledger, restating PATTERN constraint bullets cut, D3's duplicate line cut, the Scope verb list replaced by D6's rule and the entry's named verbs, the Goal's restatement of D8 cut.
- leanness 5 and 6 (LOW) — rejected: the reporter itself found nothing to move.
- New from the fixes: creel's mail placement has the same `reed.json` gap; D9 files it as a note rather than widening this entry.

## Rejected alternatives

- The reed watchdog as the broker: it lives with the tmux server, but would need a new socket, a new grant in every hub's `_tenter/` policy, which lym does not write, and creel's caller placement copied or moved.
- A new broker daemon: the same new grant and a new lifecycle, for no gain over creel's daemon.
- The area supervisor: it exists only for area hubs, while tenting runs on hubs with no area.
- The dobby: one per beam, with no socket and no caller placement.
- Brokering at the `shuttleengine.ReedOps` level, one request per reed operation: the client would compose the launch line and could type text, which is the escape the task closes.
- Proxying whole lym verbs by argv, the orch's verbs included: a verb's flags would reach a host process unchecked, against a closed request set.
- Holding the run loop inside creel's daemon: a daemon restart on a binary replace would drop every brokered run.
- Moving reed's socket to a directory no tent is granted, instead of a check: lym writes no policy, so no location is ungranted on every hub; the check holds whatever the policy.
- Placing callers through `reed.json` or writing the starter into reed's `Parent`: the first is writable from a tent, the second would redirect a child's `--parent` mail away from the orch.
- Passing a prompt file path to the host runner: the runner would follow a link the tent made to a file outside its grants.
- Probing only the hub's own reed socket: a grant on `/tmp` would still reach other hubs' servers and the user's default server.
- Fixing creel's mail placement in this run: it is outside the entry and changes mail authority for every strand; filed as a note (D9).

## Review rounds

_No rounds yet._

## Question ledger

- Q1 Which daemon carries the requests — resolved: creel's daemon (D1); auto-pick.
- Q2 How a request names its caller — resolved: kernel peer placement to a pane, identity from reed's guarded identity record (D2); auto-pick.
- Q3 The request set — resolved: start, list, end, relaunch with closed kinds (D3); auto-pick.
- Q4 Where a started run's loop lives — resolved: a detached host runner (D5); auto-pick.
- Q5 The orch's scope — resolved: its worktree and the runs it parents (D4); auto-pick.
- Q6 How the no-socket goal is held without writing policy — resolved: canary sockets in the check start (D7); auto-pick.
- Q7 Who restarts creel's daemon for tented sessions — resolved: the dobby tick while tenting is on (D1); auto-pick.
- Q8 Whether to fix creel's mail placement here — resolved: no, a note (D9); auto-pick.
