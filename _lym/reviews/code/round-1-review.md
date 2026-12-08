---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/README.md:324
    summary: Two studies' preambles and index entries still record actions this diff undoes (q5 via `lym area session`, Stage 1's ABI 9 ruleset and attach client), which PATTERN-research-preamble requires the same change to update.
    fix: "In docs/research/platform/area-access-probes-2026-12.md (preamble `outcome`, lines 8-11) and its index entry at docs/research/README.md:324, replace the clause `question 5 is acted on, as `lym area session` nests a task session's domain below the area's` with one saying question 5 is open again: `lym area session`, which acted on it, was removed when the area's confinement moved to the tenter module. Keep `status: open` and keep the index outcome opening with `open;`. In docs/research/platform/landlock-abi9-kernel-2026-11-30.md (preamble `outcome`, lines 8-14) and its index entry at docs/research/README.md:316, change the Stage 1 clause so it says the supervisor and socket grants stand, while its ABI 9 ruleset and the attach client's restriction were removed from lym, the confinement moving to the tenter module; keep `status: acted-on` (the creel groundwork stands) and keep the index outcome free of the status words. Leave both report bodies as they are."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: internal/areacli/guard.go:48
    summary: HubRefusal, which every host verb over an area hub with area.enabled on meets, still names `lym s`, `lym beam start`, `lym reed attach` and `lym area start` as the way forward, and each of them now refuses.
    fix: "In internal/areacli/guard.go, delete the `hubServerWayForward` constant (its one use is line 155) and change HubRefusal's last return to `return fmt.Errorf(\"area: %s is an area hub, over which lym refuses from outside its area: %w\", hubPath, areaengine.CheckConfinement())` (guard.go already imports areaengine). Update HubRefusal's doc comment: its way forward is the confinement's refusal, or a stop for a hub whose area file is gone or whose switch is off. In cmd/lym/areahubrefusal_integration_test.go:73 change `hubWayForward` to a fragment the new message holds, such as `confinement lives in tenter`; every `refuses` call at lines 77, 88, 95, 116, 117 and 126 uses it."
  - id: F3
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: docs/overview.md:1098
    summary: The area section still says a host `lym beam start` starts the area, has the supervisor run the start and `lym reed attach` then attaches, contradicting the diff's own lines 1089-1091; the tree row at line 426 still lists the removed hidden `session` verb.
    fix: "In docs/overview.md, rewrite lines 1098-1103 (from `On, every verb that boots the hub's tmux server` through `which lym refuses over the hub from outside;`) so they say that while the confinement waits on tenter, `lym beam start`, `lym s` and `lym reed attach` from a host shell refuse with `lym area start`'s refusal, which names turning `area.enabled` off; keep the following `on with no area file, that boot refuses too.` sentence consistent with it. At line 426, change the hidden-verb list ``supervise`, `exec`, `boot-session`, `attach-client`, `git-credential` and `session`` to ``supervise`, `exec`, `boot-session`, `attach-client`, `git-credential` and `place-window``, matching line 1088."
  - id: F4
    severity: MEDIUM
    class: scope
    origin: lens:code-scope
    location: docs/area-contract.md:44
    summary: The contract doc drops lym's own first-boot login flow, the zsh/fish startup-file sentences, the LYM_STATE_HOME launch rule and the env_keep-only rule for other LYM_ variables, none of them Landlock specifics, and docs/overview.md:1118-1119 still points at the first-boot walk and the zsh/fish text.
    fix: "In docs/area-contract.md restore, from the base revision's text (diff piece 003-docs.diff): after `so a lym call that the session's tools run still finds the host's lym state.` (line 43) the sentence `In an area that sets no `LYM_STATE_HOME`, one still running from before it did, the launch leaves `XDG_STATE_HOME` alone.`; after the bash/zsh/fish line (line 45) the three sentences beginning `Those files live in the home folder, which no grant covers` through `zsh still reads `~/.zshenv` and fish its `config.fish` there.`; after the defaults paragraph (line 77) the sentence `Any other `LYM_` variable, `LYM_REED_TMUX_CONF` among them, reaches the area only through an `env_keep` grant the hub adds.`; and the whole `### First boot` section with its four numbered steps and its closing sentence, placed before `## Outside: the exits`, rewording only `since no grant reaches the logins in the user's own Claude folders` to `since the area's own Claude folders hold none of the user's logins`. docs/overview.md:1118-1119 then hold as they stand."
  - id: F5
    severity: MEDIUM
    class: decision
    origin: lens:code-tests
    location: internal/areacli/cli_test.go#TestAreaCLI
    summary: Deleting TestArea removed the only tests of kept parts (the `lym area deploy` flow and its deploy record, the Slack relay as the supervisor's child, the cap and kill-scope refusals, host exits taking no command, the attach scope); the record asks to remove tests that need a Landlock domain, and no trailer names this coverage loss.
    fix: "Leave the removal in place and defer this finding to the run's parent, who picks one of two choices: accept the gap until lym calls tenter, when a running area can host these tests again; or have a later change add a host-side test of `lym area deploy` to TestAreaCLI, seeding `deploy.json` in the area state dir and reusing the deleted `newDeploySource` and `hostDeploy` helpers. Unverified: whether `lym area deploy` runs over a hub whose area was never started (its code was not read), and the relay, cap-verb, host-exit and attach-scope flows need a live supervisor, which `lym area start` no longer gives."
  - id: F6
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/hubgeom/areaboot.go:94
    summary: When IsAreaHub holds only because a scope of the area still holds a process while the area file is gone or area.enabled is off, the reed-boot and daemon-spawn refusals name turning area.enabled off, which changes nothing; the working way forward there is `lym area stop`.
    fix: "In internal/hubgeom/areaboot.go add one helper used by both `case outside:` branches (areaBoot line 36, which must pass hubPath in place of returning refuseBootOutsideArea directly, and RefuseSpawnOutsideArea line 94): read the config dir with standalonestate.AbsoluteUserConfigDir() and call areaengine.AreaOn(configDir, hubPath); when it reports on, keep the CheckConfinement-wrapped refusal as now; when off, refuse naming that a process of the area still runs with its area file gone or the switch off, with `way forward: run `lym area stop` in the hub from a host shell`."
  - id: F7
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/research/README.md:317
    summary: The cost study's index entry names `tools/machinecost probe -landlock` as its instrument, a flag this diff removes, while the survey entry was reworded to name its removed test at the study's commit.
    fix: "In docs/research/README.md:317 change `measured with `tools/machinecost probe -landlock`` to `measured with `tools/machinecost probe -landlock` at the study's commit`, matching the survey entry's wording. Leave the report docs/research/platform/landlock-cost-2026-12.md as it is."
  - id: F8
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:57
    summary: The blast radius `area` names less than the diff can break, since it also rewrites every session launch, relaunch, account relaunch and open path in internal/shuttleengine.
    fix: "In _lym/landing/summary.md change the line `**Blast radius:** area` to `**Blast radius:** shuttle`."
---

### [BLOCKING] Research preambles still record actions the diff undoes

**Location:** docs/research/README.md:324 (also docs/research/README.md:316, docs/research/platform/area-access-probes-2026-12.md:8-11, docs/research/platform/landlock-abi9-kernel-2026-11-30.md:8-14)

**Issue:** The area-access-probes study's outcome says "question 5 is acted on, as `lym area session` nests a task session's domain below the area's", and the ABI 9 kernel study's outcome says "the closed area's Stage 1 is built on this study: its supervisor, its ABI 9 ruleset and socket grants and its attach client".
This diff removes `lym area session`, the ruleset and the attach client's restriction.
`PATTERN-research-preamble` says a change that acts on, declines or replaces a study updates its preamble and index entry in the same change.
The diff did this for the survey study but left these two, so a reader takes removed code for the studies' current outcome.

### [MEDIUM] The host refusal over an area hub points at verbs that now refuse

**Location:** internal/areacli/guard.go:48

**Issue:** `HubRefusal` (guard.go:155) is the refusal every non-exempt host verb meets over a hub whose area file exists and whose `area.enabled` is on.
Its way forward is to run `lym s`, `lym beam start` or `lym reed attach` "which run inside the area", or `lym area start`.
Each of these now ends at `CheckConfinement` or at a missing supervisor.
The operator learns the real way forward only one refusal later.
`cmd/lym/areahubrefusal_integration_test.go:73` pins the old text.

### [MEDIUM] overview.md still describes a working host start of an area hub

**Location:** docs/overview.md:1098

**Issue:** Lines 1098-1103 still say that, with the area on, a host `lym beam start` starts the area, has the supervisor run the start inside it and then `lym reed attach` attaches, and that `lym s` runs those two.
The diff's added lines 1089-1091 say every start refuses until lym calls tenter.
The tree row at line 426 still lists the hidden `session` verb, which the diff removes; the §area list at line 1088 was updated.

### [MEDIUM] area-contract.md drops kept, non-Landlock behaviour

**Location:** docs/area-contract.md:44

**Issue:** The record lets the docs drop the Landlock specifics that move to tenter.
The diff also drops the `### First boot` section, which covers lym's own login flow for the area's Claude folders: the first-run marking, the refused launch and the four `lym claude login` steps.
It also drops the zsh and fish startup-file sentences, the `LYM_STATE_HOME` launch rule and the rule that other `LYM_` variables reach the area only through `env_keep`.
That behaviour stays in lym's code.
`docs/overview.md:1118-1119` still says the contract "names what zsh and fish still read" and "walks through an area hub's first boot", which it no longer does.

### [MEDIUM] Kept parts lost their only integration tests with TestArea

**Location:** internal/areacli/cli_test.go#TestAreaCLI

**Issue:** `TestArea` was the only test of several kept parts:
- the `lym area deploy` flow and its deploy record;
- the Slack relay running as the supervisor's child;
- the cap-memory and kill-scope refusals;
- host exits that take no command;
- the attach scope.

The record asks to remove the tests that need a Landlock domain.
TestArea needed one, and it also needs a started area, which no start now gives.
So the gap is the record's consequence, not a fixer's slip: the parent decides whether to accept it until lym calls tenter.

### [LOW] Outside-area refusal names the wrong way forward for a stale area

**Location:** internal/hubgeom/areaboot.go:94

**Issue:** `IsAreaHub` (internal/areaengine/inside.go:126-144) is also true when a scope of the area still holds a process while `AreaOn` is false.
In that state the `outside` branches of `areaBoot` and `RefuseSpawnOutsideArea` wrap `CheckConfinement`, whose way forward is to turn `area.enabled` off.
That step is already taken or moot.
`areacli.HubRefusal` gives `lym area stop` for the same state.

### [LOW] Cost study's index entry names a removed flag

**Location:** docs/research/README.md:317

**Issue:** The index entry says the study was "measured with `tools/machinecost probe -landlock`", a flag the diff removes from `tools/machinecost/main.go`.
The diff reworded the survey entry to name its removed test "at the study's commit", but not this one.

### [LOW] Blast radius understates the diff's reach

**Location:** _lym/landing/summary.md:57

**Issue:** The diff replaces `prepareSessionLaunch` with `engine.Prepare` in `run.go`, `relaunch.go` and `accountrelaunch.go`, and drops `inAreaSession` from `open.go`.
A mistake there breaks every session launch on every hub, not only the area.
The door `two-way` holds, since lym's own binaries alone speak the supervisor and launcher wire, and machinecost's report reader ignores the dropped JSON keys.

## Rejected

- code-correctness Finding 1 (`lym area show` prints only the config grant list's path grants): "path grant" is the defined name of a `kind: path` grant, so show, `docs/area-contract.md` and `docs/overview.md` agree. The record keeps the geometry as data, not as show output, and the area file's rows are the file the operator edits.
- code-affected-set Finding 6 (the gatecli capability-skip classifier keyed on "Landlock"): it is a generic skip classifier that builds and applies nothing, and the record does not ask to remove it. Skip messages naming Landlock can come back with tenter's tests.
