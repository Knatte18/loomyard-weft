# Support log: hub-view

## Interview

### Turn 1 — board and exploration (autonomous)

The entry's body names four points for the Discussion: where the server comes from and what becomes of the board viewer, how it reads every hub, what progress a gate run shows, and the order of the parts.
No `Decision for hub-view:` note is on the board.
Touching entries: note `lym-peer-mesh` (peer farms), task `farm-two-machine-builds` (build deploy to linked machines), note `tenting-na-without-landlock` (tenting `n/a` and a reed switch).

Five lookup subagents answered:

- The board viewer: `internal/boardserve`, one server per hub behind a lock, loopback, token in an owner-only state file, long poll, six write kinds, exit on binary replacement or idle; `lym board open` starts it detached. No other browser-facing server exists.
- Hubs: `internal/hubregistry` is the machine record of hubs, written by each hub's creel daemon, read by creel, `lym machine start` and the board's foreign-hub reads. No cross-hub reader of run state exists. No daemon is machine-wide.
- Gate: slot holders on disk per hub (worktree, tier, start); farm holders in the listener state record and the farm's queue report with `expected_seconds`; tier-run records under the hub's gate directory for 14 days. No live progress beyond a started-binaries line. The throttle is machine-wide per farm machine; `gatecli` composes reed's farm field.
- Runs and inbox: every Now and Runs item has a data source in the current hub; settling verbs are unexported and bound to the cwd; the autonomy toggle writes through a `lym config beam --set` child.
- Config and processes: config modules are hub-wide or per worktree, no user-level config; long-lived processes follow PATTERN-child-processes and PATTERN-daemon-wakeups; no htmx or static asset embed exists.

Own reads: the spec, the research study, the discussion spec, `boardserve`'s doc, `hubregistry`'s doc, `farmlisten`'s doc, the slot holder and tier-run record types, the farm queue holder, the bar text, and the autonomy toggle. `go.mod` has no markdown module.

### Turn 2 — design picks (autonomous)

Each question went to the ledger as an auto-pick, with the recommendation taken:

1. Server: one machine-wide `lym view` server, the board server's lifecycle moved to the user state directory.
2. Reading hubs: the machine record of hubs per request, geometry through `hubgeom`, records through their sole parsers.
3. Layouts: a hub-wide `view` config module, every URL carrying a hub, so each page reads one hub's layouts.
4. Progress: elapsed against expected time.
5. Actions: lym verbs as child processes from a fixed table; board writes in process.
6. Board viewer: retired, `lym board open` opens the Board layout; `board.html` keeps its file mode.
7. Order: frame and Now with the three wishes first, then Runs, Board, Cost.
8. The peer-sent gate runs and the tenting `n/a` state go to Open risks for the parent.

### Turn 3 — lens review

Six forks returned reports, saved beside this log; none was missing. Own checks after them:
`internal/loomcli/parentreview.go` and `internal/loomcli/decisioncmd.go` admit the operator's own unnamed shell, named by the absence of `agentname.StrandNameEnv`;
`internal/landingshed` holds the pull-request record's fields; `lym config` takes `--layer`.

- walkthrough 1, bound-breaker 1, existing-paths 1, board-scope 1 (tenting write refused in a worktree layer; layer differs from F2's): fixed, D10 writes `--layer default` from the prime; Open risk says F2 writes the same layer.
- existing-paths 2, walkthrough 5 (listener record counts runs, does not list them; other hubs' holders double): fixed, D6 reads the mirrored queue report, keeps only the hub's own worktrees, host from the connected farm.
- bound-breaker 5, existing-paths 5 (stale holder files and listener records show phantom runs): fixed, D6 reads holders through the held-lock read and farm rows only while the listener runs.
- walkthrough 4 (local waiters never read): fixed, D6 reads the queue tickets.
- bound-breaker 9 (carried and build records are no runs): fixed, D6 leaves them out and shows blocked tiers as blocked.
- interactions F8 (one run listed as local and farm): fixed, D6 shows it once as the farm run.
- existing-paths 3, interactions F9 (autonomy write bypasses reed's lock and `--why`): fixed, D10 shares the locked setter and every write carries a `--why`.
- walkthrough 3, bound-breaker 4 (farm switch has no placement to restore): fixed, D8 writes `auto` on turning on; D18 updates the spec.
- interactions F4, bound-breaker 3 (CSP blocks `style` attributes): fixed, D2 adds a generated stylesheet route and SVG presentation attributes; Constraint pins the CSP fact.
- interactions F1, walkthrough 8, bound-breaker 8 (deploy kills open tabs): fixed, D1 re-execs keeping port and token, and a served script marks a page whose server ended.
- walkthrough 9, bound-breaker 2 (cookie reaches every loopback port): fixed by stating the true bound in D2; a per-page header token was rejected, see Rejected alternatives.
- interactions F2, walkthrough 6 (a hub missing from the machine record cannot be opened): fixed, `open` hands its hub path, kept in the server's state.
- interactions F5 (`/` redirect ambiguous on a shared server): fixed, `/auth` carries the hub; `/` goes to the first live hub.
- interactions F3, bound-breaker 6, walkthrough 2 (children inherit a strand's identity; unverified verbs): fixed, D9 drops lym session variables and cites the caller checks.
- existing-paths 4, bound-breaker 7 (runproc registration and the removed role): fixed, D1 registers in no hub's runproc directory; D12 keeps the role recognised.
- interactions F6, F7, walkthrough 7 (renderer after its first user; shipped template refusing itself; dead H1 links): fixed, D13 is its own decision landing in part 2, each part ships only its layouts, H1 links once Runs exists.
- walkthrough 10 (A5 spawns a GitHub query per refresh): fixed, D11 reads `landingshed`'s record with no GitHub call.
- walkthrough 11 (beam runs judged at the hub's level): fixed, D11 uses the run's beam's level.
- walkthrough 12 (no reader of another machine's records): fixed, D3 reads them through `internal/fabricengine`.
- board-scope 2 (peer-sent runs, class decision): kept in Open risks for the parent; nothing to fix.
- leanness 1 (rejected alternatives in rationales): fixed, rationales keep the positive reason only.
- leanness 2, 3, 4, 5 (assumptions, constraints, field lists and notes repeat decisions): fixed, assumptions name ids only, constraints keep only what no decision says, field lists and duplicate notes cut.
- leanness 6 (D10 repeats the `n/a` risk): fixed, D10 keeps only its behaviour.
- leanness 7 (third open risk names no question): fixed, cut.
- leanness 8 (D15 bullet too vague): fixed, the D16 bullet names what part 1 ships.

## Rejected alternatives

- **One server per hub, grown from `boardserve`.** Fits per-hub config and runproc's hub ownership, but serves the same cross-hub panels once per hub and gives the operator one bookmark per hub.
- **Layouts in a machine-wide file under the user state directory.** That directory holds Go-written caches, not files the operator edits, so it needs a PATTERN-lym-files change and a second config path.
- **Layouts in code.** The spec rules it out.
- **Progress as packages or tests done.** No code knows it while a run is in flight, and a count from test output is per language, against PATTERN-language-table.
- **Calling the settling verbs in process.** They are unexported, resolve the cwd and share CLI state; exporting each would duplicate their locks and refusals outside their packages.
- **Keeping the board server beside the view.** Two servers would write one board, and the view carries every write it has.
- **Server-sent events for live refresh.** Needs the htmx SSE extension and a long-lived stream per panel; five-second polling per panel is enough at the spec's density.
- **A hand-written markdown renderer.** goldmark is the common pure-Go renderer and escapes raw HTML by default.
- **A per-page token in an `hx-headers` attribute instead of the cookie.** Full page loads, layout links and bookmarks would then carry the token in the URL or go unauthenticated; the cookie's leak to other loopback ports is stated as D2's bound instead.
- **Exit on binary replacement, as the board server does.** Leaves every open page dead after a deploy until `lym view open` runs again.
- **The farm switch writing `beam.gate_host`.** A beam's or task's own value overrides the prime's, and the gate reads `gate.farm.enabled` first, so off would not keep every run local and on could not lift a disabled farm.
- **A bare `lym config beam --set` for the autonomy switch.** Races reed's buttons outside their lock and writes no reason.

## Review rounds

### Round 1

The review's findings F1 to F19 were fixed in the record.
Open risks now hold only D2's and D15's accepted bounds:
the peer-sent gate rows moved to Scope's Out line and the tenting `n/a` state to a Constraint, superseding Turn 2's item 8 and Turn 3's lines on those risks.
The farm switch now writes `gate.farm.enabled`, and the placement picker the prime's `beam.gate_host`.

### Round 2

- F1: D15 keeps a dev-mode server and a server without dev mode on separate ports, so an old dev-mode tab's POST carries a foreign Origin; D1's port sentence names the exception.
- F2: a `/hubs` path a dev-mode server takes is marked in the state file and dropped by the next serve without `--dev`; D1's kept-paths sentence matches.
  Refusing `/hubs` in dev mode was the equal alternative; marking keeps `lym view open --dev` from another hub working against a running dev server.
- F3: D3 resolves a hub path to its prime the way `primeOfHub` in `internal/machinecli/forget.go` does, moved into `internal/hubgeom`.
- F4: account windows come from `hubgeom.ReadAccountOverview`, which goes through `shuttleengines.AccountKeeper`'s `AccountOverview`.
  The review's new seam capability was not added, since `AccountOverview` already returns each account's windows (`internal/shuttleengine/accountkeeper.go:87`).
- F5: D1 holds the re-exec and the idle exit for every action in flight under one lock with action starts;
  D9 names `actionChildWaitBound`, keeps a timed-out child running under the new `view-action` role, and makes the prime's anchor move wait for such children.
- Self-check: the state file keeps every dev port, so no older dev tab shares a later server's port;
  a closing server answers new actions 409; a running child's item keeps its late outcome, disables its actions and offers an end action through `runproc.EndRecord`;
  a recorded hub no prime resolves from is listed with its cause; Scope and Acceptance name the anchor wait and the child bound.

## Question ledger

- Q1 (resolved, auto-pick): one machine-wide server or one per hub? One machine-wide server, D1; one bookmark for every hub.
- Q2 (resolved, auto-pick): how does the server find every hub? The machine record of hubs, D3.
- Q3 (resolved, auto-pick): where do layouts live for a machine-wide server? A hub-wide `view` module, read from the URL's hub, D4.
- Q4 (resolved, auto-pick): what does "how far it has come" show? Elapsed against expected time, D7.
- Q5 (resolved, auto-pick): how do actions reach other hubs' verbs? Child `lym` processes in the target worktree from a fixed table, D9.
- Q6 (resolved, auto-pick): what becomes of the board viewer? Its server retires; `lym board open` opens the Board layout, D12.
- Q7 (resolved, auto-pick): how long do ended gate runs stay in the panel? 24 hours, D6.
- Q8 (resolved, auto-pick): refresh interval? Five seconds per panel, a named constant, D4.
- Q9 (resolved, auto-pick): order of the parts? D16.
- Q12 (resolved, auto-pick): what does the farm switch write? `gate.farm.enabled`, D8; the placement picker writes the prime's `beam.gate_host`.
- Q13 (resolved, auto-pick): what does a deploy do to the server? Re-exec keeping port and token, D1; open pages keep refreshing.
- Q10 (resolved): rows for tier runs other machines send here wait on `lym-peer-mesh`; Scope's Out line excludes them.
- Q11 (resolved): the tenting `n/a` state waits on `tenting-na-without-landlock`; a Constraint states the switch shows `on` and `off` until then.
