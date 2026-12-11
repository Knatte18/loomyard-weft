---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:interactions
    location: _lym/discussion/decision-record.md:78
    summary: "D1's premise that no tented lym path needs a GitHub write is false. The beam intake agent is an LLM session, so it runs tented, and its stencil has it run `lym board intake close`, a comment-and-close that D1 now refuses with a host-shell way forward the agent cannot take. The refusals are not in Scope or the acceptance criteria, and Open risks leaves whether these verbs run in a tent unread."
    fix: "In D1, replace `No tented lym path needs a GitHub write.` with a statement that names the intake agent (`_bolt/_lym/stencils/beam/beam-template-intake.md`, the close steps under its noise and already-fixed cases) as a tented caller of `lym board intake close`. Then pick one of two outcomes and state it. (a) Tenting disables intake closes: the stencil's close step changes to leave each close to the operator or the orch from a host shell, and D1's Bound says so. (b) A host-side carrier closes them, such as the dobby or another lym program outside every tent, acting on a record the intake agent writes. Decide `lym loom land` the same way. Read where Finalize's `lym loom land` runs (in a pane started under tenter, or in a lym program outside every tent) and state the answer with the code it rests on. Unverified: this review did not read which process runs Finalize's land. Add both refusals, and the stencil change if (a), to Scope's In list. Add one acceptance criterion: a tier0 test holds that a marked land and a marked intake close refuse before any GitHub call. Drop the Open risks line that begins `Whether lym loom land or lym board intake runs inside a tent today is unread`. In the support log, correct the walkthrough 4 line (`github-api allows internal/hubissues reads, comments and closes`) to match D1."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:bound-breaker
    location: _lym/discussion/decision-record.md:186
    summary: "D4's launch and code-run check opens only the token files that exist at start, and its Bound accepts a token cache that an older binary writes at the old place mid-session. A tent can then read a lym credential. A token written at the new place after launch is readable too, by a tent whose grant reaches the new directory. Both depart from the declared PATTERN-tent-exits text, `no lym credential readable in a tent`, and D4 does not cite it."
    fix: "In D4, have the launch check and the code-run check probe read access to the new credential directory itself, not only to the files in it, as the write check probes guarded directories. A tent that can list or open anything under that directory then refuses, whether or not a token file exists yet. For the old place, the per-user config directory a policy must grant, choose one outcome. (a) State the window as a departure that cites the declared text `no lym credential readable in a tent`. Name the window: an older lym binary on another hub can write the token cache there mid-session, and a running tent reads it until the next launch's migration. Then amend the declared PATTERN-tent-exits text in `## PATTERN changes`, and the `pattern/PATTERN-tent-exits.md` criterion, to name the exception. (b) Close the window: before a tented launch, every hub of the machine runs a lym at or after this change, and the check refuses otherwise, naming the hub. Unverified: whether lym can read each hub's deployed binary version from the hub registry."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:existing-paths
    carries: F8
    location: _lym/discussion/decision-record.md:130
    summary: "D2's revival bullet has `RevivalWrap` take the revived session's run directory from its caller. Each caller (`reedcli/cli.go:137`, `battencli/wire.go:1376`, `areacli/inside.go:273`) installs one rewrite per reed engine before any strand is known, and reed calls it with the stored line alone (`reedengine/lock.go:85-104`). So no run directory or account reaches it. Under D2's no-account rule, every tented revival under a policy declaring `account_dir` still refuses."
    fix: "Rewrite D2's revival bullet. Reed's revival hands the rewrite the revived strand's GUID (`revivalCmd` in `internal/reedengine/lock.go` already holds the `Strand`). `RevivalWrap`'s rewrite finds that strand's shuttle run with shuttle's existing run lookup by strand GUID (`findRunByStrand` in `internal/shuttleengine/rundir.go`), and passes the account that run's record names. A revival whose run record cannot be found refuses with the line D2's last bullet names. Drop the Open risks line beginning `How each RevivalWrap caller, reed, batten and area, finds the revived session's run directory is unread`. Unverified: that reed's `Strand.GUID` is the value shuttle stores as the run's strand GUID."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:walkthrough
    carries: F7
    location: _lym/discussion/decision-record.md:270
    summary: "D8 judges a revived receiver by the `RunState.Tented` that the `RevivalWrap` path writes in the run directory its caller passes. No caller has that directory, as in F3. So the record keeps the previous launch's value. A receiver revived without tenter after a tented launch (switch on, no tenter on `PATH`, `shuttleengine/tenter.go:175-178`) reads as tented and receives a tented sender's mail."
    fix: "In D8's receiver bullet, replace `in the run directory its caller passes (D2)` with the run record found by the revived strand's GUID, as F3's fix gives D2. State that the revival writes `Tented` false when it starts the session without tenter, the warn path in `revivalLine`, and true when it wraps the line. Keep the D8 acceptance row for a revived receiver, and add a row: a receiver revived without tenter after a tented launch reads as untented."
  - id: F5
    severity: LOW
    class: design
    origin: lens:bound-breaker
    carries: F16
    location: _lym/discussion/decision-record.md:227
    summary: "D6's Bound limits each destination to one line per budget and host a day, but the tented program chooses the hosts. Each new host the `new_hosts` or `host_bytes` budget refuses yields a new pair, so the number of 253-byte program-chosen lines to the orch and to Slack has no bound, outside D7's budget. Also, the Constraint says only a per-host budget event carries `host`, but a `new_hosts` event names one too."
    fix: "In D6, cap each destination at a fixed number of alert lines a UTC day, such as one per budget kind. After the cap, events are counted in the dobby's log and summed in the next day's first line. Or drop the host text from the Slack line and keep it only in the orch line. Rewrite D6's Bound to the resulting total. In the Constraints bullet on tenter's events, say that a `new_hosts` event also carries `host` (tenter's proxy package, budget.go). Add a row to D6's tier0 dobby-tick test: many distinct hosts in one day send no more than the cap."
prior:
  - id: F1
    status: resolved
  - id: F2
    status: resolved
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: open
  - id: F8
    status: open
  - id: F9
    status: resolved
    answer: "The fixer's rebuttal holds: observing the namespace read needs a process started under tenter, which only a repository tier1 test may do. The record names the read as an unobserved assumption, adds that tier1 test, and fails closed on an unreadable namespace, so either outcome of the read keeps the post refused."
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
    status: open
---

### [BLOCKING] D1 rests on a false premise: the tented intake agent needs a GitHub write

**Location:** `_lym/discussion/decision-record.md:78`

**Issue:** D1 says `No tented lym path needs a GitHub write` and has a marked `lym board intake close` refuse with the way forward `run the verb from a host shell`.
Neither `internal/boardcli/intake.go` nor `internal/loomcli/landingdeps.go` reads `tenting.InsideEnv` today, so both refusals are new behaviour.
The intake agent (`internal/intakeagent`, stencil `beam-template-intake`) is an LLM session lym starts, so it runs under tenter while `shuttle.tenting` is on.
Its stencil closes issues with `lym board intake close`, which comments and closes through `internal/hubissues/hubissues.go:235,247`.
Under tenting every intake close refuses, and the agent cannot take the way forward.
The record parks this under Open risks as unread, which is a deferred research question on the fact D1's route design rests on.
All four lenses raised it; the interactions lens also noted the refusals are missing from Scope and the acceptance criteria.

### [BLOCKING] D4's check leaves lym credentials readable in a tent, against the declared PATTERN-tent-exits text

**Location:** `_lym/discussion/decision-record.md:186`

**Issue:** D4's Bound says the check opens each file that exists, at start, and accepts that an older binary may write the token cache at the old place mid-session.
The old place is the per-user config directory that D4's own rationale says every policy grants for reading, so a running tent reads that token until the next launch.
The new place has the same gap: a token file that an unconfined process writes there after launch, such as `gh auth token`'s cache or a `slack.json` from Slack setup, is not probed.
The declared PATTERN-tent-exits text binds this task and reads `no lym credential readable in a tent`.
A departure must cite the listed text; D4 does not.

### [MEDIUM] D2's revival account has no input: the revival rewrite sees only the stored line

**Location:** `_lym/discussion/decision-record.md:130`

**Issue:** Carries F8.
The round 1 fix added the revival bullet, but its mechanism has no input.
`SetRevival` installs one rewrite per reed engine at wiring time.
`revivalCmd` (`internal/reedengine/lock.go:91-104`) holds the revived `Strand` but passes the rewrite only the line.
No caller of `RevivalWrap` has a per-strand run directory to pass.
Shuttle already finds a run by strand GUID (`findRunByStrand`, `internal/shuttleengine/rundir.go:330`), so the gap can be closed by handing the rewrite that GUID.

### [MEDIUM] D8's revived-receiver record rests on the same missing run directory

**Location:** `_lym/discussion/decision-record.md:270`

**Issue:** Carries F7.
The receiver rule now judges by last launch alone and names the orch's record, which settles most of F7.
The revival half still rests on the run directory that F3 shows no caller has.
So `RunState.Tented` is not rewritten on revival.
A revival that starts unconfined, because tenter is missing from `PATH`, leaves a tented record behind.

### [LOW] D6's alert lines are unbounded in count because the program chooses the hosts

**Location:** `_lym/discussion/decision-record.md:227`

**Issue:** Carries F16.
The fix capped the host at 253 bytes and dedupes per budget and host a day.
A tented program that contacts many distinct hosts gets a `new_hosts` or `host_bytes` event for each one (tenter `internal/proxy/budget.go`, read by the bound-breaker lens).
Each of those events is a new pair, so the number of lines with program-chosen text sent to the orch and to Slack grows with the program's choice.

## Not raised

These are valid points that sit below this incremental round's bar, which allows only a BLOCKING new finding on a changed hunk.
They are listed for the parent and the fixer's reading, not as findings:

- D4's migration takes `slack.json` and the area token files away from an older lym binary that still reads the old place.
  An older area's git credential helper (`internal/areacli/gitcredential.go:79`) and an older Slack relay then fail until that hub is redeployed.
  The Bound names only an older binary's write.
  (existing-paths, bound-breaker)
- The closed area's git credential helper runs outside every tent but inside an area that grants the token directory read-only.
  D4's migration under a lock cannot run there, and the record does not say whether such a process skips it.
  (existing-paths)
- D8's Bound lists two remaining instruction channels and omits reed's tmux socket, which `tmux-verbs-outside-tent` describes as reachable through `/tmp/tmux-<uid>`.
  (bound-breaker)
- D4's migration rules do not cover an old-place file whose modification time equals the new-place file's. (bound-breaker)
- D1 attributes the `GET /user` read to `internal/hubissues`; `githubclient` makes it. (walkthrough)
- The Open risks line on `areaengine`'s grant of the area token directory is settled by the code.
  The grant derives from `areaengine.TokenFile` through `areacli`'s `tokenDir` (`internal/areacli/hub.go:39`, `internal/areaengine/ruleset.go:54`), so it follows D4's move without a change.

## Rejected

- I3 (interactions), the refusals missing from Scope and acceptance criteria: merged into F1's fix rather than kept apart.
- The existing-paths and interactions lenses rated the revival defect BLOCKING. It carries F8 and F7, and a carried finding keeps or lowers its severity, so it stays MEDIUM.

## Focus departures

- The directive reads: "Check that the facts this rests on are pinned: what the Messages API accepts, and whether tenter's body-selector grammar ... reaches nested content-block fields."
  The selector grammar was read and holds (`guard.go`, `parseBodySelector`, `matchesFrom`, `matchesElements`).
  This review did not fetch Anthropic's Messages API reference again: the Constraint cites it by URL, which meets the rubric's pin rule.
