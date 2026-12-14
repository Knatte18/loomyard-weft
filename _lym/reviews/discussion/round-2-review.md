---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:interactions
    carries: F2
    location: _lym/discussion/decision-record.md:288
    summary: "D15's bound, that a dev-mode server refuses every POST, fails once the operator switches back. A fresh serve binds the same port (D1), the operator's /auth sets the new cookie for 127.0.0.1, and a dev-served script still running in an old tab then posts with the server's own Origin and a valid cookie, so it runs every D9 action and D12 board write."
    fix: "In D15's Bound paragraph, add that a dev-mode server and a server without dev mode never share a port. A server started with --dev binds a free port other than the one the state file names for a server without dev mode, and the state file records the dev port apart. A server without dev mode never binds the port a dev-mode server last used and takes a free one instead. Because D2 refuses every POST whose Origin is not the server's own, a script left in an old dev-mode tab then sends a foreign Origin and is refused, even though the browser sends it the new cookie. Change D1's port sentence (line 45) to name this exception. Add a D15 tier1 acceptance bullet: after `lym view open --dev <dir>` and then `lym view open`, the new server answers on a port other than the dev server's, and a POST carrying the dev server's Origin and the new cookie is refused. A per-server cookie name does not close the gap, since the browser sends every 127.0.0.1 cookie to every port."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:291
    summary: "D15 leaves /hubs open in dev mode, and D1 keeps every handed path that passes D3's check across a fresh serve. A dev directory's script, tented writer included, can hand a crafted hub inside its own worktree that stays listed after dev mode ends. The operator's later clicks then run D9 child verbs there, such as a hub-wide `lym config` write that commits and pushes from the host with the operator's credentials, which PATTERN-tent-exits forbids a tented program."
    fix: "In D15's Bound, replace 'a script that posts to `/hubs` hands a path, which lets through no more than D3 says' with a rule that keeps dev-mode paths out of a later server. A hub path that a dev-mode server takes through `/hubs` is kept in the state file marked as taken in dev mode, and a serve without --dev drops every such path when it reads the file at start. A path a dev directory's script hands is then listed only while the server refuses every POST. Mirror this in D1's sentence on the hub paths a fresh serve keeps (line 47). Extend the D15 tier0 acceptance bullet: a path posted to `/hubs` of a dev-mode server is not listed by the next serve without --dev. An equal alternative is to have a dev-mode server refuse `/hubs` too and to name how `lym view open --dev` hands its own hub path instead, for example as a `lym view serve` argument at the start."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:100
    summary: "D3 resolves each hub's path to its prime through `lymcwd.ResolveWorktree`, but that function takes a worktree root: `resolveCore` first finds the git worktree root of its input and takes the hub path as that root's parent. A hub path from `hubregistry` or from `open` is the hub container, not a worktree, so every hub fails D3's check and the view lists none."
    fix: "In D3, replace the resolve of the hub's path through `lymcwd.ResolveWorktree` with the resolve `lym machine start` already uses on a machine-record entry. `primeOfHub` in `internal/machinecli/forget.go` resolves each directory under the hub path, the Bolt checkout excepted, through `lymcwd.ResolveWorktree`, and takes the prime's name from `fabricengine.PrimeName`. State that the view's CLI layer resolves the prime of a recorded and of a handed hub path that way, through that resolver moved where `machinecli` and `viewcli` both call it, and that a hub path no prime resolves from fails D3's check. Unverified: the lines of `primeOfHub` after the `fabricengine.PrimeName` call (`internal/machinecli/forget.go:227` onward) were not read."
  - id: F4
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:109
    summary: "D3 reads account windows 'through the account store's package', which is `internal/shuttleengine/claudeengine`. PATTERN-shuttle-provider-seam lets only `internal/shuttleengines` import a concrete engine, the store's functions are unexported, and no seam capability (`AccountKeeper`, `RecordReaders`) returns five-hour or seven-day windows, so D10's H4 has no permitted reader."
    fix: "In D3, replace 'account windows through the account store's package' with a read through `internal/shuttleengines`. Add a read capability that an engine with accounts implements, returning each registered account's five-hour and seven-day window, exposed by `shuttleengines` the way `AccountKeeper` and `RecordReaders` expose theirs. State that `internal/hubview` never imports `internal/shuttleengine/claudeengine`. In D10, state that H4 draws one bar per account that capability returns, and none when no engine has it. Unverified: whether a window reader exists outside `claudeengine`. A search of `internal/shuttleengine` and `internal/reedengine` for five-hour and seven-day readers found none."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    carries: F3
    location: _lym/discussion/decision-record.md:51
    summary: "D1's re-exec hold and idle exit still let an action in flight be cut or orphaned. D9's child bound has no value and no stated expiry action, so either a child is killed mid commit or push, or it outlives its waiter against D1's line 52. The hold covers only D9 child verbs, not D10's in-process autonomy setter or D12's in-process board writes. `holdReexec` checks and then execs with no lock shared with child starts. A child under `HubOwner` is also ended by `lym fabric anchor`'s `EndSparing` (`internal/fabriccli/anchor.go:469`), which D9 does not mention."
    fix: "In D9, name the child bound as a named constant and say what its expiry does. Either the server stops waiting, shows the item as timed out and leaves the child in its own group with its runproc record. Or the server ends the child's group, and D9 states why each table verb's write stays whole when cut. Reword D1's 'no child outlives the goroutine that waits on it' (line 52) to match. In D1, extend the re-exec hold and the idle exit to every action in flight, the D10 autonomy setter and D12 board writes included. State that an action's start and the re-exec check run under one lock, so that no action starts once the watch loop has seen the binary replaced. In D9, name the runproc role the child registers under, and state whether `lym fabric anchor`'s `EndSparing` of the hub owner's records (`internal/fabriccli/anchor.go:469`) spares it or ends it. If it ends it, say why that is accepted. Extend D1's second acceptance bullet to an in-process autonomy write in flight across the replacement."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: open
  - id: F3
    status: open
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
  - id: F9
    status: resolved
  - id: F10
    status: resolved
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
---

### [BLOCKING] D15's POST refusal does not outlive dev mode

**Location:** `_lym/discussion/decision-record.md:288`, with D1 line 45 and D15 lines 284-286.

**Issue:** This finding carries prior F2: a dev directory's writer can still drive the actions with the operator's cookie.
The interactions, bound-breaker and walkthrough lenses each built the same counterexample on their own.
`lym view open` without `--dev` ends the dev server.
D1 binds the fresh server on the port the state file names, which the ended server has just freed.
The browser keeps one cookie jar for `127.0.0.1` across ports (D2's own bound, line 85), so the operator's `/auth` hands the old dev-mode tab a valid cookie.
That tab's origin is unchanged, so its script's POSTs pass the Origin and Host checks.
D1's mark never appears, because the tab's requests succeed.
D2 says a tented writer cannot reach the server, but such a writer acts as the operator this way.

### [BLOCKING] A dev-mode `/hubs` path outlives dev mode

**Location:** `_lym/discussion/decision-record.md:291`, with D1 line 47 and D3 lines 103-106.

**Issue:** D3's only check is that a path resolves and has a Bolt record that reads a shortname, and a writer can meet it inside its own worktree.
D1 keeps the path across every fresh serve.
Once dev mode ends, the operator's clicks on that hub run D9 child verbs from an agent-built prime.
A hub-wide `lym config` write there commits and pushes (`internal/configcli/configcli.go:775`), and an unnamed shell in a prime passes `hubWriteRefusal` (`internal/configcli/hubwide.go:80-104`).
The push runs on the host with the operator's credentials, to a remote the agent chose.
This is the GitHub write from a tent that PATTERN-tent-exits rules out.
D15's "no more than D3 says" does not state this reach.

### [BLOCKING] D3 hands `ResolveWorktree` a hub container

**Location:** `_lym/discussion/decision-record.md:100`.

**Issue:** `lymcwd.ResolveWorktree` calls `resolveCore`, which runs `gitWorktreeRoot` on its input and takes `HubPath` as that root's parent (`internal/lymcwd/lymcwd.go:93-130`).
`hubregistry.Entry.HubPath` (`internal/hubregistry/hubregistry.go:44`) and the path `open` hands are hub containers.
So the recorded and the handed hubs alike fail to resolve and are dropped.
The round's fix for F11 brought this resolve in.
The codebase already resolves a prime from a hub path in `primeOfHub` (`internal/machinecli/forget.go:213`).

### [BLOCKING] Account windows have no reader the provider seam allows

**Location:** `_lym/discussion/decision-record.md:109`, used by D10's H4 at line 227.

**Issue:** The account store is `internal/shuttleengine/claudeengine/accountstore.go`, a concrete engine.
PATTERN-shuttle-provider-seam lets only `internal/shuttleengines` import one.
The store's readers are unexported.
`shuttleengine.AccountKeeper` and `shuttleengines.RecordReaders` offer no window read.
As written, D3 has the plan import the engine directly, which breaks a listed PATTERN entry.

### [MEDIUM] Actions in flight across the re-exec, idle exit and the child bound

**Location:** `_lym/discussion/decision-record.md:51`, with D1 lines 52-57, D9 lines 210-214, D10 lines 230-234 and D12 line 254.

**Issue:** This finding carries prior F3, whose subject is a re-exec or idle exit cutting an action in flight, with what the fix left open.
D1 now holds the re-exec for D9 child verbs.
Neither the hold nor the idle exit covers D10's in-process setter, which waits on its own `lym config` child under `autonomy-set.lock`, or D12's in-process board writes.
`holdReexec` (`internal/beamcli/dobbydeps.go:1055-1062`) checks `holds()` and then runs the exec with no lock shared with child starts.
The dobby runs both on one tick goroutine, but the view's HTTP handlers run beside its watch loop.
D9's bound has no expiry action, and both readings break a stated claim: killing the child can cut a hub-wide commit or push, and leaving it running contradicts line 52.
`lym fabric anchor` ends every `HubOwner` record outside its spare list (`internal/fabriccli/anchor.go:469`, through `internal/fabriccli/anchordeps.go:259-262`), so it can signal a view child in the prime partway through a write.

## Rejected

- bound-breaker F-e (LOW, D9 frames the shell guard as a barrier while `internal/shellguard/rows.go` calls it a guardrail): in this incremental round only a BLOCKING finding may be raised, and this one is not. D2's bound already says that an untented agent holding the token acts as the operator, so the parent's Open-risks call is not misled on who can act.
- interactions F-A, F-B and bound-breaker F-c, F-d, and existing-paths finding 1: merged into F5 as the carry of prior F3, since each is a way an action in flight is cut or orphaned by the server's lifecycle or a hub-level end.
- interactions F-C and walkthrough finding 1: the same defect as bound-breaker F-a, kept as F1.
- interactions F-D: the same defect as bound-breaker F-b, kept as F2.
- bound-breaker F-a's and interactions F-C's suggestion of a per-server cookie name: not taken into F1's fix, since the browser sends every `127.0.0.1` cookie to every port, so the old tab would still carry the new one.
