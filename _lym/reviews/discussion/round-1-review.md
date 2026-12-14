---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:176
    summary: "D9's bound says the view bypasses nothing, but the view lets any untented same-user run agent run the operator's identity-gated verbs: it can answer its own parent ask, add --by operator decisions, settle its own halts, set beam.autonomy and turn shuttle.tenting off."
    fix: "In D9, replace 'the view itself settles, writes and bypasses nothing' with the true reach. Any process that holds the token runs every action in the table as the operator's own unnamed shell. That covers `lym loom parent-review answer`, `lym loom decision add --by operator`, the halt-settling verbs, the autonomy switch, the tenting switch, the farm switches and every D12 board write. Today the shell guard refuses a run agent any command that sets or reads the strand variable, and the view's child drops that variable for it. In D2's bound, say that a run's agent outside a tent is such a same-user process. Say that only tenting keeps it from the state file under the per-user state directory (PATTERN-lym-files). In D1, say the run-agent refusal of `lym view serve` and `lym view open` guards neither the token nor the actions. Then either add a decision that keeps run agents out of the actions, or state the gap as accepted in D2 and list it under Open risks so it reaches the parent. Unverified: whether a tent's network proxy lets a tented session reach 127.0.0.1."
  - id: F2
    severity: BLOCKING
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:233
    summary: "D15's --dev flag has no stated bound. Any writer of the dev directory, such as a run agent editing its own worktree even when tented, can serve a script on the view's own origin that drives every action and board write with the operator's cookie. D15 also does not say what `open --dev` does when a server without dev mode already runs."
    fix: "Give D15 a Bound paragraph that states what a dev directory's writer can do and what limits it. Recommended limit: a server in dev mode refuses every POST, so actions and board writes are off, and its header marks the page as dev mode. A script served from the directory can then render pages but write nothing. Also state who may pass the flag. Then state what `lym view open --dev <dir>` does while a server without dev mode runs: refuse and name `lym view serve --dev` as the way forward, or end that server and start a dev one."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:47
    summary: "D1's re-exec meets a D9 child verb in flight and the single-instance lock without any stated rule. The new image keeps the child but not the goroutine that waits on it, so the refusal is lost and PATTERN-child-processes' reap rule applies. The lock and listener close at exec, so another serve can take them in that window. The idle exit's ordering against a running child is also unstated."
    fix: "In D1, state that the server holds its re-exec while any child verb runs, as the dobby's `holdReexec` in `internal/beamcli/dobbydeps.go` does. State that the new image calls `proc.ReapInheritedChildren` before it starts a child, and that the idle exit waits for running children within D9's child bound. State how the lock and the port survive the exec, or that a serve which takes them in that window wins and the old pages show D1's `lym view open` mark. Extend D1's second acceptance bullet with a child in flight across the binary replacement. Unverified: whether `internal/lock`'s file lock exposes its descriptor so it could be kept open across the exec."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:60
    summary: "D2's launcher, /auth and redirect flow rests on an unpinned browser fact: whether a SameSite=Strict cookie set on a redirect is sent on the redirected request when the chain began at a file:// page. The flow also moves the token from the board server's URL fragment into the /auth query, which puts it in browser history, and D2's bound does not say so."
    fix: "Research and record in Constraints, with the source and browser version, whether the operator's browser sends a SameSite=Strict cookie on a redirect whose chain began cross-site at a file:// page. If it does not, change D2 so that /auth answers a same-origin page that navigates on to the layout, and name that page's mechanism under the CSP. In D2's bound, either state that the token reaches browser history through the /auth URL, or change the launcher to hand the token without a URL query and state how /auth admits that request, given that D2 otherwise requires the server's own Origin on a POST."
  - id: F5
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:154
    summary: "D8's farm switch writes only the prime's beam.gate_host. That key is a per-task setting, so a beam's beam.yaml or a task's run_settings overrides it, and the gate also reads gate.farm.enabled first. So 'off' does not keep every run on this machine, and 'on' does not turn on a farm that gate.farm.enabled keeps off."
    fix: "In D8, state what the farm switch reads and writes given dobbyengine's per-task lookup of `beam.gate_host` (`internal/dobbyengine/tasksetting.go`) and the gate's read of `gate.farm.enabled` (`internal/gatecli/farmroute.go`). For example: on and off write `gate.farm.enabled` in the hub's `gate` module, and the placement picker writes the prime's `beam.gate_host`, listing each beam or task whose own value overrides it. Change D18's spec bullet and the D8 acceptance bullet to match. Unverified: that `lym config gate --set` accepts `farm.enabled` from the prime."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:187
    summary: "D8, D9 and D10 disagree on how a setting is written. D9 says every action is one child verb, while D10 calls the autonomy setter in process. D8 routes beam.gate_host through 'D10's locked setting path', which exists only for beam.autonomy. The setter resolves a cwd through lymcwd, which D3 forbids in the engine, and records reed's fixed --why."
    fix: "In D9, name the autonomy switch as its one in-process exception, or make it a child verb. In D10, state that the moved setter takes a worktree location handed by the CLI layer, not a directory resolved through `lymcwd`, and takes the `--why` from its caller. Its write stays a `lym config beam --set ... --why` child, and the view asks reed for a bar refresh as the hidden verb does (`reedengine.RequestBarRefresh` in `internal/beamcli/autonomytoggle.go`). In D8, drop 'through D10's locked setting path' and name the verb each farm write runs and the lock it takes, if any."
  - id: F7
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:124
    summary: "D6 reads local waiting runs from gateslot's queue tickets, but a ticket's Waiter record holds no worktree or slug. The row's 'slug or worktree' column and D6's criterion that names the waiting run have no source."
    fix: "In D6, name the new field: `gateslot.Waiter` gains the waiting holder's worktree, which `waiterOf` in `internal/gateslot/pool.go` can copy from the `Holder` it already takes. State that a ticket an older binary wrote reads without it and shows its pid. Change D6's rationale 'every source already exists per hub' to match."
  - id: F8
    severity: MEDIUM
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:96
    summary: "D4 keys every URL by shortname, but two live hubs on one machine can read one shortname. hubregistry's Live returns both and creel's resolve refuses them, and a path handed by open can collide with a recorded hub. The record does not say which hub /h/<shortname> serves."
    fix: "In D4, state what the view does with two live hubs of one shortname. For example: the hub picker lists both with their paths, and `/h/<shortname>` answers a refusal naming both paths with the way forward hubregistry's resolve gives. Also state that a handed path whose shortname a recorded hub already holds is dropped. Add the case to D3's tier1 acceptance bullet."
  - id: F9
    severity: MEDIUM
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:70
    summary: "D9 shows a verb's refusal under its item and D12 answers a stale write with a 409 holding the fresh entry. htmx 2 swaps no 4xx answer by default, and D2 sets htmx config only through two named meta keys, so neither display works as written. The htmx fact is unpinned."
    fix: "Pin htmx 2's default `responseHandling` in Constraints from the htmx 2 configuration reference. Then state in D2 either that the meta tag also sets `responseHandling` to swap the 409 and 422 answers, or that refusals answer 200 with the refusal fragment. Unverified: the default was not checked against the vendored htmx file, which does not exist yet."
  - id: F10
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:290
    summary: "Acceptance criteria leave tiers and a test to infer. D1's third bullet, D3's second bullet and D12's second bullet name no tier, and PATTERN-hub-view carries a (test) marker that no criterion names."
    fix: "Give D1's third bullet, D3's second bullet and D12's second bullet a tier each. Add one bullet naming the test PATTERN-hub-view's (test) marker stands for, with its intent (for example, no package other than `internal/hubview` serves HTTP to a browser) and its tier."
  - id: F11
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:81
    summary: "A hub path handed by open is 'checked against its hub's Bolt shortname record', but a hub outside the machine record has no recorded shortname to compare against. Any directory with a Bolt record passes and becomes a hub whose prime runs child verbs. The record also does not say how open hands a path or who may."
    fix: "In D3, state how `lym view open` hands its hub path to a running server (a route or a write to the state file under its lock) and who may do it. State the check a handed path must pass, for example that hubgeom builds a hub geometry with a prime worktree from it, and state the bound on what a handed path lets through."
  - id: F12
    severity: LOW
    class: design
    origin: lens:existing-paths
    location: _lym/discussion/decision-record.md:46
    summary: "The board server registers under runproc's HubOwner, so a hub's teardown ends it. The view server and its child verbs register in no runproc, so a hub teardown or a run's EndSubject no longer ends a child verb acting in that hub or run, and D1 gives no bound."
    fix: "In D1 or D9, state whether each child verb registers under its run's or hub's runproc owner with `runproc.ChildRecord`, so a teardown ends it. Otherwise state that D9's wait bound is what ends it, and why a teardown needs no end of its own."
  - id: F13
    severity: LOW
    class: consistency
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:233
    summary: "D15 reads 'the layouts' from the dev directory, while D4 reads each hub's view.layouts from that hub's config on every request. Which source wins in dev mode, and for which hub, is unstated, as is whether a re-exec keeps dev mode."
    fix: "In D15, state whether dev mode reads layouts from the directory for every hub or keeps each hub's `view.layouts`, and that a re-exec keeps the `--dev` directory."
  - id: F14
    severity: LOW
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:43
    summary: "D1 keeps the handed hub paths only across a re-exec. After an idle exit, a fresh serve starts from no state, as the board server's Run removes its state file, so a hub reached only through open drops from the picker, hubs and gate-runs until open runs there again."
    fix: "In D1, state whether a fresh serve keeps the hub paths the previous server's state file held, or that they drop and why that is acceptable."
  - id: F15
    severity: LOW
    class: design
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:310
    summary: "D11's criterion that the GitHub import guard still passes checks nothing. internal/landingshed itself imports internal/pullrequest, and the guard matches direct imports only, so nothing pins that A5's read makes no GitHub call."
    fix: "Replace the D11 guard bullet with one that pins A5's read: a tier0 test renders an A5 item from a landingshed pull-request record with no GitHub client reachable. Alternatively, state that the view reads the record through a reader whose package does not import `internal/pullrequest`. Unverified: which landingshed file declares the record reader, and whether that file is free of the import."
  - id: F16
    severity: LOW
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:131
    summary: "D6 dedupes a local and a farm holder by 'same worktree and tier'. A farm holder's worktree is the worktree root, while a local Holder's may be the anchored directory inside it, and a farm lease holds no pool slot, so when both occur is unstated."
    fix: "In D6, state the key the dedupe compares, such as the worktree root derived from each holder's worktree, and the case in which one run is both a local and a farm holder. Drop the rule if no such case exists."
  - id: F17
    severity: LOW
    class: design
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:153
    summary: "D8's throttle action runs `lym gate farm throttle on --for <duration>` with no farm machine. The panel draws one row per farm machine, and with two paired machines the verb needs the machine as its positional argument."
    fix: "In D8, state that each farm machine row's throttle switch passes that row's machine name, as `lym gate farm throttle status` lists it, as the verb's positional argument."
  - id: F18
    severity: LOW
    class: consistency
    origin: lens:walkthrough
    location: _lym/discussion/decision-record.md:241
    summary: "Part 1 of D16 ships the inbox with A4 and A6 items, which the spec draws with a link to the run, but the Runs layout lands only in part 2. D10 defers H1's links for this reason; A4 and A6 get no such rule."
    fix: "In D11, state that A4's and A6's run links appear once the Runs layout exists and are plain text before, as D10 states for H1."
  - id: F19
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/discussion/decision-record.md:280
    summary: "Open risks hold two lines that carry no open question for this run. Scope's Out already settles the peer-sent gate rows. The tenting line asserts how another note's switch should write, which is a fact of configengine, not a risk."
    fix: "Drop the first Open risks bullet; Scope's Out line already excludes the rows and names `lym-peer-mesh`. Replace the second with a Constraint stating that configengine admits `shuttle.tenting` only in the hub's default layer (`internal/configengine/layers.go`), so the switch shows on and off until `tenting-na-without-landlock` lands. Mark Q10 and Q11 in the support log's question ledger resolved to match."
---

### [BLOCKING] The view lets run agents act as the operator, and D9's bound denies it

**Location:** `_lym/discussion/decision-record.md:176`

**Issue:** The state file's token, the cookie and the forged `Origin` and `Host` headers that `curl` sends give any same-user process outside a tent every action in the table. D9 drops `LYM_STRAND_NAME` from each child. `internal/loomcli/decisioncmd.go` admits "the operator's own unnamed shell" and says `--by` "is a label that is not verified". `parentreview.go` reads the strand only from the environment. An untented run agent can therefore answer its own parent ask, record `--by operator` decisions, settle its own halts, raise `beam.autonomy` to `full` and switch the hub's tenting off. Today the shell guard keeps it from dropping the strand variable itself. D2's bound names same-user processes but not run agents, D9's bound claims the view bypasses nothing, and D1's run-agent refusal protects neither the token nor the actions.

### [BLOCKING] `--dev` serves a writable directory on the operator's origin with no bound

**Location:** `_lym/discussion/decision-record.md:233`

**Issue:** The CSP admits scripts from the server's own origin, and in dev mode those scripts come from the directory. A run agent that writes that directory can serve script that every `hx-post` runs with the `HttpOnly` cookie. The directory is naturally a lym worktree, which a tented agent also writes. D15 states no bound, and it does not say what `open --dev` does against a running server without dev mode.

### [MEDIUM] Re-exec and idle exit against a child verb in flight

**Location:** `_lym/discussion/decision-record.md:47`

**Issue:** `internal/selfexec/doc.go` says the new image keeps the children but none of the goroutines that waited on them. A D9 child in flight loses its waiting request and its refusal display, and PATTERN-child-processes requires `proc.ReapInheritedChildren`. The lock and listener close at exec, so a concurrent serve can take them. The record pins none of this, and D1's tier1 criterion covers only the happy path.

### [MEDIUM] The `/auth` cookie flow is unpinned, and the token reaches browser history

**Location:** `_lym/discussion/decision-record.md:60`

**Issue:** The first navigation starts cross-site, from a `file://` page, and passes through a redirect. Whether the browser then sends a `SameSite=Strict` cookie set on that redirect is a browser behaviour the record leans on without an observed result or a source. The board server's launcher kept the token in the fragment (`internal/boardserve/state.go`, `WriteLauncher`); `/auth` moves it into the query.

### [MEDIUM] The farm switch does not govern every run's placement

**Location:** `_lym/discussion/decision-record.md:154`

**Issue:** `beam.gate_host` is a per-task setting (`internal/beamsetting/beamsetting.go`), read up the project chain, and the gate's route checks `gate.farm.enabled` first. Writing the prime's value leaves beams and tasks with their own value on the farm, and "on" cannot lift a disabled farm. The spec line D18 keeps says the opposite.

### [MEDIUM] D8, D9 and D10 name write paths that disagree or do not exist

**Location:** `_lym/discussion/decision-record.md:187`

**Issue:** `setAutonomy` in `internal/beamcli/autonomytoggle.go` is fixed to `beamsetting.AutonomyKey`, writes the fixed `autonomySetWhy` that names reed's bar, and resolves its directory through `lymcwd.ResolveWorktree`. D3 and PATTERN-cwd-resolution keep `lymcwd` out of the engine. D9 says every action is a child verb. D8 routes `beam.gate_host` through this setter, which has no path for that key.

### [MEDIUM] Local waiting runs have no worktree to show

**Location:** `_lym/discussion/decision-record.md:124`

**Issue:** `gateslot.Waiter` (`internal/gateslot/priority.go`) holds priority, tier, gate key, slots, pid and start. The row's slug-or-worktree column and the D6 acceptance bullet that names the waiting run have no source.

### [MEDIUM] One shortname can name two hubs

**Location:** `_lym/discussion/decision-record.md:96`

**Issue:** `hubregistry`'s `Live` returns every entry whose Bolt record reads its shortname, and its resolve refuses a shortname that two hubs read (`internal/hubregistry/hubregistry.go`). `/h/<shortname>`, the picker and the `/` redirect have no rule for that case.

### [MEDIUM] Refusal display collides with htmx 2's error handling

**Location:** `_lym/discussion/decision-record.md:70`

**Issue:** D9 and D12 both show a non-2xx answer in the page. htmx 2 does not swap a 4xx answer unless `responseHandling` says so. D2 names only two config keys and pins no htmx fact about error swaps.

### [MEDIUM] Acceptance criteria leave tiers and the PATTERN test to infer

**Location:** `_lym/discussion/decision-record.md:290`

**Issue:** The discussion spec asks each new test's intent and tier to be named. D1's third bullet, D3's second bullet and D12's second bullet name no tier. The declared PATTERN-hub-view entry ends in `(test)`, yet no criterion names that test.

### [LOW] Handed hub paths have a vacuous check and no stated route

**Location:** `_lym/discussion/decision-record.md:81`

**Issue:** A hub missing from the machine record has no recorded shortname, so checking it against its own Bolt record admits any directory that has one. How `open` hands the path to a running server, and who may, is unstated.

### [LOW] Child verbs sit outside every runproc owner

**Location:** `_lym/discussion/decision-record.md:46`

**Issue:** The board server's `HubOwner` registration let a hub teardown end it. The view and its children register nowhere, so `EndSubject` and the hub teardown no longer reach a child verb acting in that hub.

### [LOW] Dev mode's layout source and re-exec are unstated

**Location:** `_lym/discussion/decision-record.md:233`

**Issue:** D15 and D4 each claim the layouts' source in dev mode.

### [LOW] Handed hub paths do not survive an idle exit

**Location:** `_lym/discussion/decision-record.md:43`

**Issue:** A fresh serve starts from no state, so a hub known only through `open` disappears from every tab.

### [LOW] The D11 import-guard criterion checks nothing

**Location:** `_lym/discussion/decision-record.md:310`

**Issue:** `internal/landingshed` imports `internal/pullrequest` (`deps.go`, `finalize_batch.go`), and the guard matches direct imports, so it passes whatever A5 calls.

### [LOW] The local-and-farm dedupe compares worktrees of two forms

**Location:** `_lym/discussion/decision-record.md:131`

**Issue:** A farm holder names the worktree root, while a local holder may name the anchored directory inside it.

### [LOW] The throttle action names no farm machine

**Location:** `_lym/discussion/decision-record.md:153`

**Issue:** `lym gate farm throttle` takes the machine as an optional positional argument, which it needs when more than one machine is paired (`internal/gatecli/farmthrottle.go`).

### [LOW] A4 and A6 run links in part 1 point at a layout that does not exist yet

**Location:** `_lym/discussion/decision-record.md:241`

**Issue:** D10 defers H1's links until Runs exists; A4 and A6 have no matching rule.

### [LOW] Open risks hold lines with no open question

**Location:** `_lym/discussion/decision-record.md:280`

**Issue:** Scope's Out line already settles the peer-sent rows. The tenting line states another note's layer, which configengine already fixes to the hub's default layer.

## Rejected

- Walkthrough F6 (`open --dev` with a running server that is not in dev mode) is folded into F2, since it is part of D15's missing bound.
- Bound-breaker F8's second half and walkthrough F5 (the locked path D8 names) are folded into F6. Their D8 first half is folded into F5.

## Focus departures

- "D3, D5, D6, D7 and D11 data sources: check against the code that each record holds the fields the panels need (queue tickets, mirrored farm queue report, tier-run records, the expected-time history, the A4 dobby notices and A6 sessions asking), that each has a reader reachable from another hub's geometry, and that a hub's URL key, its shortname, identifies one hub."
  The round settled the queue tickets (F7), the farm queue report, the tier-run records, the expected-time history and the shortname key (F8). For A4 and A6 it confirmed only that the fields exist: `Notice` and `Noticed` in `internal/dobbyengine/state.go`, and `SessionAsking` in `internal/shuttleengine/sessionstate.go`. It did not trace whether a reader of those two records is reachable from another hub's geometry, or which reader serves H4's account windows. A later round should check that.
