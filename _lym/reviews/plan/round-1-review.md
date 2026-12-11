---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: handler
    location: "_lym/plan/08-loom-through-broker.md:54"
    summary: "Card 8 puts `lym loom start`'s tented branch inside runDriverSpawnAndWait, but startCmd's RunE reaches reed's server earlier: c.reed.Up(), ensureStatusStrand, c.reed.FollowRun() and spawnWatchdog over c.reed.TmuxPath() (internal/loomcli/start.go:679-712, sharedbootstrap.go:405-433). A tented start therefore fails on the refused socket before the branch runs, and the card's claim that driverPaneProbe.Strands() is the first reed read is false."
    fix: "In card 8, add `internal/loomcli#loomCLI.startCmd` under **Edit:** (checked with validate-plan --overlay; no new blocking finding). Rewrite the runDriverSpawnAndWait bullet so the tented branch sits in startCmd's RunE: after seedAndCommitBootstrap and the bootstrap lock, before c.reed.Up(). It skips reed.Up, ensureStatusStrand, FollowRun and spawnWatchdog, releases the bootstrap lock and calls RunKind(KindLoomDriver). Replace the sentence naming driverPaneProbe.Strands() as the first reed read with the real list of start.go's reed calls, and say whether the host runner's loom-driver kind brings up the status strand and the watchdog (the ahead snapshot's card 8 loom-driver bullet does not; unverified beyond that snapshot text)."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: "lens:guard-reach"
    location: "_lym/plan/08-loom-through-broker.md:54"
    summary: "Card 8's tented branch sends every `lym loom start` to the loom-driver kind, whatever the driver arm. runDriverSpawnAndWait also serves the Go arm (spawnGoDriver and the run-lock handshake, internal/loomcli/start.go:459-480), and the dependency's loom-driver runner always calls startLLMDriverArm. So a tented start of a Go-seeded run would start an LLM driver. D5 names loom-driver as loom's LLM driver start only."
    fix: "In card 8's start bullet, gate the tented branch on mustUseLLMDriverArm(driver) (internal/loomcli/start.go:52). For the Go arm inside a tent, refuse through shuttleengine.NoBrokerRequest, naming `lym loom start` of a Go-driver run and the host shell. State this input as the refusal's reaching input."
  - id: F3
    severity: MEDIUM
    class: decision
    origin: "lens:guard-reach"
    location: "_lym/plan/10-tented-reed-verb-refusals.md:27"
    summary: "Card 10 refuses `lym reed list`, `status` and `remove`, and `lym orch status` and `stop`, inside a tent. Each reaches reed only for work the broker's list or end request covers. D6 refuses only a verb whose reed work no broker request covers, and the Scope licenses refusing only reedcli's, areacli's and orchcli's attach, window and follow verbs. Several texts send tented agents to exactly these verbs: the orch stencil (_bolt/_lym/stencils/orch/orch-template-role.md:98, :245), internal/loomcli/rownotice.go:108, the post --parent refusal's way forward (internal/creelcli/parentreceiver.go:38, which card 9 moves into ParentOf unchanged), internal/creelengine/doc.go:414, and the help text at internal/orchcli/distill.go:27 and refresh.go:75. These would point at refusals."
    fix: "The parent chooses one of two options. (a) Card 10 drops reed's list, status and remove and orch's status and stop from its refused set. A card (card 10, or a new one through lym loom insert-card) routes them through shuttleengines.Access, so they answer from the brokered Reed's list and send end through the brokered runner. The texts listed in the summary then stay true. (b) Keep the refusals. Record them as an Added after Discussion entry in the decision record. Card 10, and card 9 for the ParentOf refusal text, gain targets that reword every text listed in the summary to name the host shell. The orch stencil lives under _bolt, outside this worktree; whether a card can target it is unverified."
  - id: F4
    severity: MEDIUM
    class: design
    origin: handler
    location: "_lym/plan/01-creel-broker-call.md:32"
    summary: "Card 1 retries a broker call on a connLostError, which it calls the dial failure. But connLostError also marks a drop after the request was written: internal/creelengine/client.go:258 on a failed write and :283 on a connection closed before the answer. A daemon that exits on a binary replace mid-request would make the client re-send a broker-start the daemon may already have acted on. That can start a second run of an ungated spec with no output file, such as Open's Unawaited start, which runningMatch never joins."
    fix: "In card 1's Intent, retry only when connect() itself fails, before any byte of the request is written: dial through connect() inside Broker, or check that the error came from connect, never from the exchange. A drop after the write returns at once. Its error names the request as possibly served and the way forward: the run's id from the caller's list, or lym shuttle join. Add one row to TestDaemon_Lifecycle's broker rows. A listener that reads the request line and closes the connection without answering fails the call after one request, with no retry."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: handler
    location: "_lym/plan/08-loom-through-broker.md:47"
    summary: "Card 8 says a step stop already reaches the broker through stepStopRunner as a broker end. But stepStopRunner returns c.runner, the in-process runner wiring.go:712 builds, whenever wire ran, and falls back to pairShuttleRunner only otherwise (internal/loomcli/looparm.go:185-188). Its callers (looparm.go:163, :175, gotoresume.go:72) therefore reach reed's socket in a tent when the verb was armed."
    fix: "In card 8, add `internal/loomcli#loomCLI.stepStopRunner` under **Edit:** (checked with validate-plan --overlay together with F1's target; no new blocking finding). Add a bullet: inside a tent (tenting.Inside), stepStopRunner returns pairShuttleRunner(c.location), the brokered runner, even when wire built c.runner. Replace the claim in the pairShuttleRunner paragraph with that rule."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: "lens:guard-reach"
    location: "_lym/plan/07-webster-through-broker.md:35"
    summary: "Card 7's tented runCmd calls RunKind(KindWebster, worktree, 0), and the webster kind carries no option. So a tented `lym webster run --fresh` silently runs a non-fresh websterengine.Run, where today the flag reaches RunOptions{Fresh: fresh} (internal/webstercli/run.go:107, :146)."
    fix: "In card 7's runCmd paragraph, refuse `--fresh` inside a tent before RunKind, through shuttleengine.NoBrokerRequest, naming `lym webster run --fresh` and the host shell. Name the reaching input: `lym webster run --fresh` from a tented pane."
  - id: F7
    severity: MEDIUM
    class: decision
    origin: handler
    location: "_lym/plan/02-shuttle-brokered-runner.md:111"
    summary: "D6 says each attach entry point inside a tent becomes D5's join, which finds the run by its output-file set from list and reads its outcome from the recorded result. Card 2's attachBrokered matches only running runs, so a brokered run that finished with a recorded result after its caller left at the cap is answered as not found. The caller's next Run starts the whole run again, where today's attach harvests a finished, still-unconsumed run (internal/shuttleengine/attach.go:203-215, soleFinishedCandidate :275)."
    fix: "The parent chooses one of two options. (a) Card 2's runningMatch and attachBrokered also join a run whose result is recorded and not yet taken once, and answer its result. This needs a consumed mark the broker records, which neither the dependency's list nor this plan has. (b) Keep running-only matching, which the overview's Shared Decision 'Joining a run' already states. Record in the decision record, as an Added after Discussion entry, that a finished brokered run is reached only through lym shuttle join <id>."
  - id: F8
    severity: LOW
    class: design
    origin: "lens:guard-reach"
    location: "_lym/plan/11-broker-docs-pattern-tmux.md:88"
    summary: "Card 11's note lists the inline reed builders that no card routes, but its list misses two sites the same search finds in this part's packages. One is `lym area boot-session`'s reedengine.New (internal/areacli/inside.go:271), which card 10 does not refuse. The other is loom's wire, whose in-process reed and runner (internal/loomcli/wiring.go:707, :712) still serve armed loom verbs outside card 8's branches, such as `lym loom run`'s loomPreRun c.reed.Up() (internal/loomcli/arm.go:588)."
    fix: "In card 11's note paragraph, add internal/areacli/inside.go:271 (boot-session) and internal/loomcli/wiring.go:707 and :712 (loom's wire, reached by armed verbs such as `lym loom run`) to the listed sites. State that the search's results include sites in this part's packages that no card routes, not only sites outside them. Change the overview's Shared Decision 'Reed sites outside this part's packages' to say the same."
  - id: F9
    severity: LOW
    class: consistency
    origin: "lens:guard-reach"
    location: "_lym/plan/08-loom-through-broker.md:49"
    summary: "Card 8's tentedStep forwards only --arbiter-attempt and always asks for the loom-step kind, which the dependency runs as one --until-stop step. A tented `lym loom step` without --until-stop, or with a run-id argument, is silently run as something else."
    fix: "In card 8's tentedStep bullet, refuse inside a tent through shuttleengine.NoBrokerRequest a step without --until-stop or with a run-id argument other than the worktree's own run, naming the host shell. Or state that tentedStep maps every step to the until-stop kind, and why that is the same result."
  - id: F10
    severity: LOW
    class: design
    origin: "lens:repo-invariants"
    location: "_lym/plan/03-strandbroker-client.md:68"
    summary: "internal/creelcli/cli.go has 958 lines against PATTERN-file-length's 1000-line cap and no ratchet entry. Card 9 grows postCmd there, and card 3 adds BrokerDial in creelcli with no file named. Neither card states a line budget, so together they can push cli.go past the cap."
    fix: "In card 3's BrokerDial paragraph, name a new file internal/creelcli/brokerdial.go for BrokerDial. In card 9's postCmd paragraph, state that the tented branch is a call of at most a few lines into a helper in internal/creelcli/parentreceiver.go, so cli.go stays under 1000 lines."
  - id: F11
    severity: NIT
    class: consistency
    origin: "lens:affected-set"
    location: "_lym/plan/11-broker-docs-pattern-tmux.md:86"
    summary: "docs/overview.md:2683 repeats shuttle's verb list (run|open|agent|manifest|state|await|await-forks), but card 11 adds join only to the shuttle feature entry, so that second list stays incomplete."
    fix: "In card 11's docs/overview.md paragraph, also add join to the shuttle verb list at docs/overview.md:2683."
---

### [BLOCKING] A tented `lym loom start` hits reed's socket before the tented branch

**Location:** `_lym/plan/08-loom-through-broker.md:54`

**Issue:** `startCmd`'s RunE calls `c.reed.Up()` at `internal/loomcli/start.go:679`.
It then calls `c.ensureStatusStrand()`, which runs `c.reed.Status`, `AddStrand` and `ReplaceStrand` (`sharedbootstrap.go:405-433`), then `c.reed.FollowRun()` and `spawnWatchdog` over `c.reed.TmuxPath()`.
All of this runs before `spawnOrAwaitPark` reaches `runDriverSpawnAndWait` (`start.go:719`).
`c.reed` is wire's in-process engine (`wiring.go:707`, `:1418`), which card 8 keeps.
Inside a tent, the start therefore fails on D7's refused socket grant and never reaches the broker.
That contradicts D6, and the acceptance criteria's tented verbs.

### [BLOCKING] The tented start sends a Go-driver run to the LLM driver kind

**Location:** `_lym/plan/08-loom-through-broker.md:54`

**Issue:** `runDriverSpawnAndWait` serves both arms (`start.go:459-480`).
The dependency's `loom-driver` runner calls `startLLMDriverArm` unconditionally.
D5 scopes `loom-driver` to loom's LLM driver start.
Card 8 branches with no arm check, so a Go-seeded run started from a tent would get an LLM driver.
The guard-reach lens also notes that the same branch drops today's parked-driver resume and its working-driver no-op (`start.go:418-456`).
The fix for F1 moves the branch, and that fix has to settle those cases too.

### [MEDIUM] Card 10 refuses verbs a broker request covers

**Location:** `_lym/plan/10-tented-reed-verb-refusals.md:27`

**Issue:** D6 and the Scope license refusing only reed work no request covers: attach, window and follow.
`lym reed list`, `lym reed status` and `lym orch status` read strands, which `list` answers, and `lym reed remove` and `lym orch stop` end strands, which `end` serves.
The orch runs tented (card 10 says so), and its stencil, its verbs' help and the `post --parent` refusal all point it at these verbs.
The affected-set lens raised the stranded texts; the guard-reach lens raised the over-reach. They are one defect and are merged here.
Whether to serve or refuse is the parent's call, so the class is `decision`.

### [MEDIUM] Card 1's retry can re-send a start the daemon already took

**Location:** `_lym/plan/01-creel-broker-call.md:32`

**Issue:** `connLostError` is the type of every lost connection, not only a failed dial (`client.go:69`, `:258`, `:283`).
A retry keyed on it re-sends a `broker-start` after a mid-request drop.
This is the binary-replace case the retry exists for.
D5's duplicate guards are the join of a gated kind and the attach probe on output files.
Neither covers an ungated start with no output file.

### [MEDIUM] stepStopRunner returns the in-process runner in a tent

**Location:** `_lym/plan/08-loom-through-broker.md:47`

**Issue:** `stepStopRunner` prefers `c.runner` (`looparm.go:185-188`), which is wire's in-process runner on every armed verb.
The card's claim that a step stop already goes to the broker through it holds only for a lightly wired receiver.

### [MEDIUM] A tented `webster run --fresh` drops the flag

**Location:** `_lym/plan/07-webster-through-broker.md:35`

**Issue:** The webster kind carries no options, and card 7 does not handle `--fresh` (`internal/webstercli/run.go:107`).
A tented caller asking for a fresh run gets a resumed run, with no refusal.

### [MEDIUM] The tented attach never answers a finished brokered run

**Location:** `_lym/plan/02-shuttle-brokered-runner.md:111`

**Issue:** D6 makes the attach entry points D5's join, reading the outcome from the recorded result.
Card 2 matches running runs only, so attach answers not found for a run that has finished.
A caller that left at its cap and runs again redoes finished work.
Only the explicit `lym shuttle join <id>` reaches a finished run.
The overview chose this deliberately, so the finding asks the parent to confirm or reverse it.

### [LOW] Card 11's note misses unrouted reed builders inside this part's packages

**Location:** `_lym/plan/11-broker-docs-pattern-tmux.md:88`

**Issue:** The card's own search finds `internal/areacli/inside.go:271` and `internal/loomcli/wiring.go:707`/`:712`.
No card routes or refuses either site, and the note omits both because it lists only sites outside this part's packages.

### [LOW] tentedStep maps every step to the until-stop kind

**Location:** `_lym/plan/08-loom-through-broker.md:49`

**Issue:** A plain `lym loom step`, or one given a run id, changes meaning in a tent, and the card states no rule for that.

### [LOW] creelcli/cli.go sits near the file-length cap

**Location:** `_lym/plan/03-strandbroker-client.md:68`

**Issue:** `internal/creelcli/cli.go` has 958 lines, and cards 3 and 9 add code to creelcli with no file or budget named (`PATTERN-file-length`).

### [NIT] docs/overview.md's second shuttle verb list misses join

**Location:** `_lym/plan/11-broker-docs-pattern-tmux.md:86`

**Issue:** `docs/overview.md:2683` lists shuttle's verbs a second time, and card 11 updates only the feature entry.

## Rejected

- The guard-reach lens's "parked-live start no longer wakes the driver" finding is not kept on its own: it is the same branch and the same fix as F1 and F2, and F2's prose names it.
- The repo-invariants lens's held checks need no action: the seam structs, tier tags, the ratchet in card 2 (the moved members are whole and unchanged, and both entries are lowered) and card order.
- Card 9's missing `**After:** 1-creel-broker-call` while both cards edit `daemon.dispatch` is no finding: card 9 uses nothing card 1 creates, and its gate passes from either order.
- The overview's tier0 sum, about 0.6 s over cards 1 to 4, matches the cards' estimates and sits far under the 60-second budget.
- Every inline reed builder site the decision record lists is covered: shuttlecli/cli.go:144 and gatecli/cardfixer.go:143 by card 5; burlercli/wiring.go:143, weavercli/wiring.go:47, battencli/drive.go:570 and cancelcmd.go:595 by card 6, with burlercli/wiring.go:203-210 stopped by burler run's refusal; webstercli/wiring.go:201 and :331-336 by card 7; loomcli/looparm.go:212 by card 8.
- D1's dobby restart and D3's reed-side changes (reconcile spare, resume restore, record-pane end and relaunch) are carried by the dependency strand-broker-daemon (ahead snapshot cards 1, 2 and 10), as this record's Takes line assigns.
