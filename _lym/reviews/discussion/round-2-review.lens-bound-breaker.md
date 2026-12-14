```yaml
lens: bound-breaker
outcome: reported
```

**Bound-breaker lens: attacking the record's bounds, guards and claims about existing code.**

Claims attacked:
- D15's bound, that a dev-mode server refuses every POST except `/hubs`, so dev-directory script writes nothing: **broken** (F-a).
- D3 and D15, that a handed path or a dev script's `/hubs` POST lets through no more than a hub's prime: **broken** (F-b).
- D1, that holding the re-exec as `holdReexec` does means no child outlives the goroutine that waits on it: **broken** (F-c).
- D9, that the child is waited on with a bound, and D1, that a running child holds the exit at most for D9's child bound: **broken**, because nothing says what happens when the bound passes (F-d).
- D9, that without the view the shell guard refuses a run agent's strand-variable command: **broken as framed** (F-e).
- D3 and D10, that account windows come through the account store's package: **broken** (F-f).
- D1, that the lock and listener close at the exec because `FileLock` keeps no descriptor across it: **held**. Go opens files close-on-exec, and `selfexec` uses `syscall.Exec` (`internal/selfexec/identity_unix.go:33-38`). The other side of the window, where a racing serve wins and the re-exec'd process exits, also held.
- D1 and D15, that a re-exec keeps dev mode: **held**. `CheckWith` re-execs with `os.Args` (`internal/selfexec/selfexec.go:92`).
- D2, that a web page of another site cannot act: **held**. A page on another loopback port gets the cookie (same site), but its POSTs carry another Origin. `/auth` with a guessed token is refused.
- D2, that only tenting keeps a run agent from the server: **held** (`docs/tenter-network.md:134`).
- D8, that the farm switch's `lym config gate --set farm.enabled` from the prime is accepted: **held**. `gate` is hub-wide (`internal/configreg/configreg.go:173`), and an unnamed shell in the prime passes `hubWriteRefusal` (`internal/configcli/hubwide.go:80-104`).
- D10, the tenting write: **held** in the default layer (`internal/configengine/layers.go:87-89,421`). The autonomy setter taking a handed location also held (`internal/beamcli/autonomytoggle.go:104-118`).
- D9, that the operator's unnamed shell passes `decision add` and `parent-review answer`: **held** (`internal/loomcli/decision.go:832-834`, `internal/loomcli/parentreview.go:136`).
- A4 and A6 readers working from another hub's geometry: **held**. `dobbyengine.ReadState(path)` with `hubgeom.DobbyBeamDir(location)` (`internal/hubgeom/dobbygeom.go:93`), and `shuttleengine.ReadSessionStates(cfg, anchorPath, …)` (`internal/shuttleengine/sessionread.go:46`).

**F-a: BLOCKING, design, `_lym/discussion/decision-record.md:290` (D15 Bound)**
- Summary: A dev-mode tab's script keeps acting after the operator switches back to a normal server, so D15's "refuses every POST" bound does not hold.
- Counterexample:
  1. The operator runs `lym view open --dev <worktree>`, and an agent-written script loads in the tab.
  2. Later the operator runs `lym view open`. Per D15 (`:285`) it ends the dev server and starts a normal one.
  3. Per D1 (`:45`) the new server binds the port its state file names, which is now free, and `/auth` gives the browser a new cookie for `127.0.0.1`. Browser cookies do not separate ports.
  4. The old dev tab is still open on the same origin `127.0.0.1:<port>`. Its script POSTs with the server's own Origin, and the jar now holds a valid cookie, so every D9 action and D12 board write passes.
  5. D1's "refreshes fail" mark (`:59`) never fires, because the tab's requests succeed.
- A tented writer, which D2 says cannot reach the server, can act as the operator this way.
- Evidence: decision-record.md:45, :59, :284-291.
- Fix direction: tie the cookie to the server's token generation, or bind a dev server to a port and cookie name no normal server reuses. State the bound against tabs from an earlier server.

**F-b: BLOCKING, design, `_lym/discussion/decision-record.md:106` (D3), reached from `:291` (D15)**
- Summary: A path handed through `/hubs` survives dev mode and idle exits, and a click then runs lym verbs in a prime a tented agent built.
- Counterexample:
  1. Dev-dir script POSTs `/hubs` with a directory inside the tented agent's worktree, shaped so that `lymcwd.ResolveWorktree` resolves it and a Bolt record reads a shortname. That passes D3's only check (`:103`).
  2. D1 (`:47`) keeps the path across every fresh serve, so it outlives dev mode.
  3. Later, on a normal server, the operator clicks the farm switch on that hub. The view runs `lym config gate --set farm.enabled=…` from the agent-made prime, with no strand.
  4. A hub-wide write commits in `_bolt` and pushes (`internal/configcli/configcli.go:775`). The push goes from the host, with the operator's credentials, to whatever remote the agent configured, outside tenter's proxy.
- That breaks PATTERN-tent-exits ("no GitHub write but the host's `webster-reset` push").
- "No more than a hub's prime" never says what a crafted prime lets the operator's verbs do.
- Evidence: decision-record.md:47, :98-106, :189, :291. `internal/configcli/hubwide.go:80-104` passes an unnamed shell in a prime.
- Fix direction: a dev-mode server refuses `/hubs` too. Paths handed in dev mode are not persisted. Or D3 states what a handed hub's child verbs may write and push.

**F-c: MEDIUM, design, `_lym/discussion/decision-record.md:51` (D1)**
- Summary: `holdReexec` checks `holds()` and then execs with no lock shared with child starts, so an action that starts a child in that gap is orphaned across the exec.
- Detail: D1 says it holds the re-exec "as the dobby's `holdReexec` … holds it". But `holdReexec` calls `holds()` and then `check(...)`, which may exec (`internal/beamcli/dobbydeps.go:1055-1062`). In the view, HTTP handlers start children concurrently with the watch loop. A handler that starts a child after `holds()` returns false and before `syscall.Exec` leaves a child nothing waits on: its refusal is lost and its runproc record is never removed. In the dobby, the hold comes from a carrier on the same tick goroutine, so the race does not arise there.
- Evidence: dobbydeps.go:1053-1062, decision-record.md:51-53.
- Fix direction: state that child starts and the re-exec check are serialised under one mutex, or that a binary change seen by the watch loop refuses new actions before it checks the hold.

**F-d: MEDIUM, design, `_lym/discussion/decision-record.md:210` (D9), with `:56-57` (D1)**
- Summary: D9's child bound has no value and no action at expiry, and both readings break a stated claim.
- Detail:
  - If the server stops waiting and lets the child run, the claim "no child outlives the goroutine that waits on it" (`:52`) fails. The idle exit at `:57` then leaves a child whose runproc record "the server removes once the child ends" (`:214`) is never removed.
  - If the server kills the child's group, it can cut a `lym config` hub-wide write mid commit or push (`internal/configcli/configcli.go:775`), or a `lym loom decision add` mid commit, and leave a half-done record. The record does not say which reading it means.
- Evidence: decision-record.md:52, :56-57, :210, :214.
- Fix direction: name the bound and what expiry does, and state what bounds the damage of that action.

**F-e: LOW, consistency, `_lym/discussion/decision-record.md:219` (D9 Bound)**
- Summary: D9 frames the shell guard as what keeps a run agent from operator-identity verbs today, but the guard is a guardrail, not a barrier.
- Detail: `rows.go` states "It sees static text only, so it is a guardrail and not a barrier". `env -i PATH=… lym loom decision add --by operator …` names no variable and passes it today. `hubWriteRefusal` likewise "guards a mistaken write, not a determined agent".
- Effect: the Open risk that the parent is asked to decide (`:346-348`) presents the view as opening a gap that an untented agent can already use.
- Evidence: `internal/shellguard/rows.go:538` and its comment block; `internal/configcli/hubwide.go:78-79`.

**F-f: BLOCKING, design, `_lym/discussion/decision-record.md:109` (D3), used by D10's H4 at `:227`**
- Summary: "Account windows through the account store's package" names `internal/shuttleengine/claudeengine`, which no package outside `internal/shuttleengines` may import, and no seam exposes a window read.
- Detail: PATTERN-shuttle-provider-seam allows only `internal/shuttleengines` to import a concrete engine. The account store's functions are unexported. `shuttleengines` offers `AccountKeeper` and `RecordReaders`, and neither reads five-hour or seven-day windows.
- Evidence: `pattern/PATTERN-shuttle-provider-seam.md` (lines 3-4, 9-10); `internal/shuttleengine/claudeengine/accountstore.go:1-3,50-146`; `internal/shuttleengine/accountkeeper.go` method list; `internal/shuttleengines/shuttleengines.go:151,298`.
- Fix direction: name the seam capability the view reads windows through, added in `internal/shuttleengines`.

Tool calls:
1. Read `internal/selfexec/selfexec.go:60-105` and `identity_unix.go:25-45`, to see which argv and env the re-exec passes and how the exec runs. The manifest listed only that package's function names.

No throwaway repositories were created.
