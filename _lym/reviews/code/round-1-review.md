---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: scope
    origin: lens:code-affected-set
    location: internal/loomcli/raddlewiring.go#openHubBoard
    summary: The raddle filing, the Raddle-File row that files a Sketch's scoped tasks, never judges gate calls, because its board comes from boardengine.OpenHub, which leaves Config.GateCallRefused nil, so the change description's claim that the warning covers the tasks a split files is false.
    fix: "Move the judge constructor out of internal/boardcli/gatecall.go into package gatecli as an exported function, for example `func RunAgentCallJudge(location *lymcwd.Location) func(words []string) bool`, with the same body (sync.OnceValues over gateslot.LoadConfig(fabricengine.ConfigDirs(location)), logger.Warn and false on a load error, RefusesRunAgentCall otherwise), and delete gatecall.go; set `cfg.GateCallRefused = gatecli.RunAgentCallJudge(layout)` at internal/boardcli/cli.go:191. In internal/loomcli/raddlewiring.go openHubBoard, build the board as `cfg, err := boardengine.HubConfig(location.HubPath)`, then `cfg.GateCallRefused = gatecli.RunAgentCallJudge(location)`, then `boardengine.New(cfg)`, keeping the existing error wrap. loomcli already imports gatecli (internal/loomcli/gatewaits.go) and gatecli already imports fabricengine and lymcwd. Keep the change description's line 12 only once this lands. Unverified: that gatecli already imports internal/logger; add the import if not."
  - id: F2
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/boardengine/outsidesteps.go#refusedGateCallsWarning
    summary: The goal asks to refuse or reroute a whole-tree tmux-tier call at entry scoping; the diff only warns and files the task with the refused call unchanged, and no ruling settles that a warning meets the goal.
    fix: "Leave the code in place and defer this finding to the run's parent, who rules one of two choices: accept the warning, with its two named ways forward, as the reroute the goal asks for; or require a refusal of the write (or of a task's release) while its body asks a refused call, which the fixer then builds in refusedGateCallsWarning's callers."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/outsidesteps.go#addedStepsWarnings
    summary: Joining the two warning kinds into one string makes a kind that newly appears on an unchanged body silent whenever the loaded task warned for the other kind, so a task with a refused gate call and a clone-a-hub paragraph moved off the hardener recipe loses the outside-steps warning it got before this diff.
    fix: "Judge each kind on its own. Change warningOf to return the task's warning lines by kind (for example `func(Task) []string` with index 0 the outside-steps line and index 1 the gate-call line, \"\" for none), have Board.stepsWarning return that slice, and in addedStepsWarnings emit line i of a task when it is set and the task is new, its body changed, or line i of the loaded task is \"\". Keep the after order. Update the addedStepsWarnings doc comment, whose hardener sentence is then true again."
  - id: F4
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/boardengine/outsidesteps.go#refusedGateCallsWarning
    summary: "A refused whole-tier call outside a code span is missed: a trailing shell comment, a backslash continuation or words after the call in prose become targets free of `...`, so namesPackage clears the call (for example Run lym gate test --tier 2 ./... three times. stays silent)."
    fix: "Before passing the words to refused, trim them in refusedGateCallsWarning: drop every word from the first one starting with `#`; drop a word that is a lone backslash; strip trailing `.`, `,`, `;` and `:` from the last word; and for a match that does not sit inside a code span, keep words only while each starts with `-`, `.` or `/`, or is the value word directly after a flag word that holds no `=`. Add rows to TestStepsWarningNamesAGateCallTheGateRefusesARun for the prose form and for a fenced-block call with a trailing `# ...` comment, each expecting the warning."
  - id: F5
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/doc.go:563
    summary: The package doc's Steps outside a run section still describes the steps warning as naming only cloning a hub, hub-wide config and tasks on another hub, and says nothing of the refused lym gate test calls it now names.
    fix: "In the `# Steps outside a run` section of internal/boardengine/doc.go, add lines stating that the same warning also names each `lym gate test` call a task's body asks of its run that the hub's gate refuses a run's agents, judged through Config.GateCallRefused (nil judges none), with the two ways forward: name the package or the one test whose run counts as the proof, or move the call into the steps the operator or the hub orch takes; and that the hardener exemption does not apply to it."
  - id: F6
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: plugins/ly/skills/board/SKILL.md:148
    summary: The board skill's paragraph on when an upsert, upsert-batch, merge or promote adds a warning key lists only the outside-run steps and omits the new gate-call warning and its ways forward.
    fix: "After the paragraph at plugins/ly/skills/board/SKILL.md:148-155, add: such a write also adds a `warning` key when it leaves a task whose body asks its run for a `lym gate test` call the hub's gate refuses a run's agents, such as a tier 2 call that names no package, under the same new-or-changed rule; name the package or the one test whose run counts as the proof, or move the call into the steps the operator or the hub orch takes."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/raddlefile.go:113
    summary: The FileRaddle and filedStepsWarning doc comments still describe the returned warning as one line per filed task whose body names a step a run's session is refused, while a task now gets up to two lines, one of them for a refused gate call.
    fix: "At internal/boardengine/raddlefile.go:113 reword to: It returns the steps warning of the filing, one line per kind and filed task whose body names a step a run's session is refused or asks a gate call the hub's gate refuses a run's agents. At raddlefile.go:217 reword `one line per warning task` to `one line per kind and warning task`."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: internal/boardengine/siblings.go:121
    summary: The WriteReport.StepsWarning doc says each line names the steps or calls as the operator's or the hub orch's, but the gate-call line's first way forward is to name a package or one test, which the run takes itself.
    fix: "Replace the line `// Each line names those steps or calls as the operator's or the hub orch's.` with two lines: a steps line names those steps as the operator's or the hub orch's; a gate-call line names the package or one test as the proof, or the operator's or the hub orch's steps, as the way forward."
  - id: F9
    severity: NIT
    class: design
    origin: lens:code-correctness
    location: internal/boardcli/gatecall.go:24
    summary: A gate config that fails to load is cached by sync.OnceValues and logged again on every judged call, once per matching task on every write, for the life of a board server process.
    fix: "Log the load failure once, inside the sync.OnceValues function, and let the returned judge return false on a cached error without logging again."
---

### [BLOCKING] The raddle filing path never judges gate calls

**Location:** `internal/loomcli/raddlewiring.go#openHubBoard`
**Issue:** The diff routes `filedStepsWarning` through `Board.stepsWarning` (`internal/boardengine/raddlefile.go:225`).
That board comes from `openHubBoard` → `boardengine.OpenHub` → `HubConfig` → `New(cfg)` (`internal/boardengine/config.go:311-317`).
None of these steps sets `GateCallRefused`, so `refusedGateCallsWarning` returns "" through its `refused == nil` guard.
The Raddle-File row is where a Sketch's parts are scoped and filed, and the File seam (`raddlewiring.go:240-258`) mails each warning line to the parent.
That path, the one that does entry scoping, stays silent.
The change description's line 12 says the warning applies to "the tasks a split files", and the diff does not bear that out.
The board CLI's own writes and `lym board serve` are covered.

### [MEDIUM] A warning, where the goal asks to refuse or reroute

**Location:** `internal/boardengine/outsidesteps.go#refusedGateCallsWarning`
**Issue:** The goal's "What to do" is to "refuse or reroute them there".
The diff files the task as written and prints a warning that names two ways forward.
The reason the change description gives for that choice is the writer's own claim.
The record has no ruling on it, so the parent decides.

### [MEDIUM] Joined warning kinds suppress a newly arising kind

**Location:** `internal/boardengine/outsidesteps.go#addedStepsWarnings`
**Issue:** `stepsWarning` joins both kinds into one string.
The skip test `existed && prior.Body == task.Body && warningOf(prior) != ""` treats them as one.
Take a hardener-recipe task whose body asks for a refused gate call and also names cloning a hub.
As loaded, it warns through the gate line alone.
Move it off hardener with its body unchanged: its outside-steps line now applies, but the whole warning is skipped.
Before the diff that move warned, and the doc comment at the same site still says such a task "did not warn as loaded".

### [MEDIUM] Calls outside a code span are read with trailing words as targets

**Location:** `internal/boardengine/outsidesteps.go#refusedGateCallsWarning`
**Issue:** `gateTestCall` captures up to a backtick or the end of the line.
So a prose call followed by more words, a fenced call with a trailing `# comment`, and a call ending in a `\` continuation each pass extra words that `RefusesRunAgentCall` parses as targets.
`namesPackage` then sees a target with no `...` and clears the call.
The change description admits the prose case.
The fenced-block cases are common forms of a command written into a Method, and they stay silent too.

### [MEDIUM] The boardengine package doc misses the new warning kind

**Location:** `internal/boardengine/doc.go:563`
**Issue:** The `# Steps outside a run` section covers only the outside-run steps.
The steps warning now also names refused gate calls, through a new `Config` seam, and the hardener exemption does not apply to them.

### [MEDIUM] The board skill misses the new warning

**Location:** `plugins/ly/skills/board/SKILL.md:148`
**Issue:** Agents learn from this skill when a board write adds a `warning` key and what to do about it.
The diff adds a warning kind with its own ways forward, and the skill does not name it.

### [LOW] FileRaddle and filedStepsWarning docs are stale

**Location:** `internal/boardengine/raddlefile.go:113`
**Issue:** Both doc comments still say one line per task, for steps only.

### [LOW] WriteReport.StepsWarning doc misstates the gate-call line's way forward

**Location:** `internal/boardengine/siblings.go:121`
**Issue:** The gate-call line does not name the call only as the operator's or the hub orch's.
Its first way forward is to name the package or the one test.

### [NIT] A failed gate config load is logged on every judged call

**Location:** `internal/boardcli/gatecall.go:24`
**Issue:** `sync.OnceValues` caches the error, but `logger.Warn` sits outside it.
So a board server process logs it for every matching task on every write.

## Settled focus questions

- `RefusesRunAgentCall` judges a call as the verb does for every form the verb reaches `tmuxTierRefusal` with.
  That covers `--tier` lists and the `=` form, `--upto`, `--host`, words after `--`, `--all` and `--card` beside `--tier 2`, and `--gate` alone.
  Unknown flags and a non-number `--tier` fail `ParseFlags` and refuse nothing, as the verb refuses them earlier anyway.
  `Command()` builds a fresh tree with no I/O, so it is safe to call from the board path.
- Callers of `boardengine.New`: boardcli, including `serve` through `serveOptions`, sets the seam.
  loomcli's raddle board does not, which is F1.
  retrocli's `openBoard` files through `UpsertTask` (`internal/retrocli/cli.go:167`), which returns no write report, so a warning there would reach no one.
  The other callers (beamcli, ideengine, battencli, runpusher, loomcli pusher) write status or other fields, not task bodies.
- Tests: no test covers the boardcli wiring in `gatecall.go`, and dropping `cfg.GateCallRefused = gateCallRefusal(layout)` would fail none.
  The warning is advisory and guards no record or run state, so under the rubric's test-economy rule this is no finding.

## Rejected

- `--gate all --tier 2` is reported as a tmux-tier refusal whose first way forward does not fix it (lens:code-correctness): the verb refuses the call either way, the warning's claim that the gate refuses it is true, and its second way forward applies.
- A body that only forbids or quotes a refused call still warns (lens:code-correctness): the warning is advisory, and the existing outside-steps check makes the same documented trade, warning on wording that only describes a step.
- retrocli's board left without the seam (lens:code-scope): its one task write, `UpsertTask` at `internal/retrocli/cli.go:167`, discards the write report, so setting the seam there would surface nothing.
