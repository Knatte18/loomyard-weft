---
verdict: BLOCKING
prior:
  - id: F1
    status: resolved
    answer: "Both preambles (area-access-probes-2026-12.md lines 8-14, landlock-abi9-kernel-2026-11-30.md lines 8-14) and their index entries at docs/research/README.md:316 and :324 now say what the move removed; area-access-probes keeps `status: open` with an index outcome opening `open;`, and the acted-on abi9 entry carries no status word."
  - id: F2
    status: resolved
    answer: "HubRefusal (internal/areacli/guard.go:141-155) now ends with areaengine.CheckConfinement() while the area is on, and names `lym area stop` when the file is gone or the switch is off; hubServerWayForward is gone and the integration test's hubWayForward is `confinement lives in tenter`."
  - id: F3
    status: resolved
    answer: "docs/overview.md:1098-1101 now say a host `lym beam start` and `lym s` refuse with the start's refusal and `lym reed attach` refuses with no supervisor running, which matches areaengine.Dial's refusal at internal/areaengine/client.go:42; the tree row at line 426 lists `place-window`, not `session`."
  - id: F4
    status: resolved
    answer: "docs/area-contract.md holds the LYM_STATE_HOME launch rule (lines 41-43), the zsh and fish startup-file sentences (44-48), the env_keep-only rule for other LYM_ variables (80) and the First boot walk (98-111), so docs/overview.md's pointers to the first boot and to what zsh and fish still read hold."
  - id: F5
    status: open
  - id: F6
    status: resolved
    answer: "internal/hubgeom/areaboot.go:177-195 adds outsideAreaCause, used by both outside branches (lines 37 and 95-96); with the area off it names `lym area stop` in the hub from a host shell."
  - id: F7
    status: resolved
    answer: "docs/research/README.md:317 now reads `measured with tools/machinecost probe -landlock at the study's commit`."
  - id: F8
    status: resolved
    answer: "_lym/landing/summary.md:60 now reads `**Blast radius:** shuttle`."
findings:
  - id: F9
    carries: F5
    severity: LOW
    class: decision
    location: internal/areacli/cli_test.go#TestAreaCLI
    summary: Deleting TestArea removed the only tests of kept parts (the `lym area deploy` flow, the Slack relay as the supervisor's child, the cap and kill-scope refusals, host exits, the attach scope); the record's Rulings section accepts the gap, but no listed added entry settles this held finding, so it stays open for the parent.
    fix: "Leave the removal in place and defer this finding to the run's parent, who picks one of two choices: accept the gap, as the arbiter's ruling arbiter-r1-373cde in _lym/discussion/decision-record.md already does with the follow-up board note area-to-tenter-followup-373cde; or have a later change restore these tests once lym calls tenter and a started area can host them. No fixer work in this run either way."
  - id: F10
    severity: BLOCKING
    class: consistency
    location: docs/research/README.md:320
    summary: The landlock-trials study's index entry, and its report's preamble, still say the area's restriction now closes every descriptor its process inherited above standard error (area-restrict-hygiene), though this diff removes Restrict and its closeInheritedDescriptors, which PATTERN-research-preamble requires the same change to update.
    fix: "In docs/research/README.md:320, replace the clause `on trial 7, the area's restriction now closes every descriptor its process inherited above standard error (`area-restrict-hygiene`);` with `on trial 7, the area's restriction closed every descriptor its process inherited above standard error (`area-restrict-hygiene`) until it was removed from lym, the confinement moving to the tenter module;`. Make the same change in the preamble `outcome` of docs/research/platform/landlock-trials-2026-12.md, lines 11-12, written without backticks as that preamble writes its other names: `on trial 7, the area's restriction closed every descriptor its process inherited above standard error (area-restrict-hygiene) until it was removed from lym, the confinement moving to the tenter module;`. Keep `status: open` and the index outcome opening with `open;`, and leave the report's body as it is."
---

### [LOW] TestArea's removal leaves kept area parts untested (carried F5)

**Location:** `internal/areacli/cli_test.go#TestAreaCLI`

**Issue:** The finding is held by the parent.
The decision record's `## Rulings` section holds arbiter ruling `arbiter-r1-373cde`, which accepts the gap and files the follow-up board note `area-to-tenter-followup-373cde`.
The record lists no added entry since round 1, though, and this review may resolve a held finding only by quoting such an entry's title.
It is carried open at LOW for the parent to close on that ruling.

### [BLOCKING] The landlock-trials study still records the area's removed restriction as standing

**Location:** `docs/research/README.md:320`

**Issue:** The index entry at `docs/research/README.md:320`, and the preamble at `docs/research/platform/landlock-trials-2026-12.md:11-12`, say that on trial 7 "the area's restriction now closes every descriptor its process inherited above standard error (`area-restrict-hygiene`)".
At the base, that closing was `closeInheritedDescriptors` in `internal/areaengine/restrict_linux.go:74-100`, which `Restrict` ran.
This diff deletes that file, and the launcher no longer restricts itself (`internal/areaengine/launcher_linux.go`).
A grep of `internal/areaengine` and `internal/areacli` finds no descriptor closing left.
`PATTERN-research-preamble` requires a change that acts on a study to update the report's preamble and its index entry in the same change.
Round 1's F1 updated the two other studies this diff undoes, but this third one was missed.
Focus entry 1 asked about the studies the diff undoes, which is how this one turned up.
The index entry lies in the README hunk the fix for F1 changed.

## Rejected

These are real issues, but not raised: an incremental round raises a new finding only at BLOCKING and only on a changed hunk, and none of these is either.
They are recorded here so the parent can file them.

- `docs/overview.md:720-722`, in the reed section, still says that on an area hub "the client restricts itself to the area before it becomes `tmux`".
  This diff removes the attach client's self-restriction (`internal/areacli/attach.go`, `becomeAttachClient`), so the sentence is stale.
  The line lies outside the overview hunks the diff changed.
- `lym reed attach` over an area hub with no supervisor refuses through `areaengine.Dial`'s `startWayForward` (`internal/areaengine/client.go:23,42`), which names `lym area start`.
  That start then refuses with `CheckConfinement`, whose way forward does work, so the chain ends at a working step, one hop later.
  This code is untouched by the diff.
- `CheckConfinement`'s way forward (`internal/areaengine/confinement.go:12-14`) says to run `lym config area --set enabled=false` "from a host shell" but not "in the hub".
  `ConfigAreaFromHost` finds the hub only from the working directory, so the refusal met over `--hub-path` from outside the hub needs a change of directory first.
  `goneFileWayForward` says "in the hub".
  This is below BLOCKING.
- `docs/overview.md:2634` still describes area-contract.md as "what a process inside a hub's closed area may touch and reach"; the page now states what lym holds of an area.
  The line is outside a changed hunk and below BLOCKING.

## Focus notes

- Focus 1, research preambles: area-access-probes and landlock-abi9 no longer describe `lym area session`, the ABI 9 ruleset or the attach client's restriction as standing.
  A third study, landlock-trials, still does (F10).
- Focus 2, `HubRefusal`: its way forward is now the confinement's refusal, turning `area.enabled` off through `lym config area`.
  That verb is exempt over an area hub (`guard.go:43`) and `ConfigAreaFromHost` performs it, so the step works.
  When the switch is off, `HubRefusal` names `lym area stop` instead.
  The integration test pins the shared `confinement lives in tenter` fragment.
  Not a defect.
- Focus 3, overview area section: no sentence there still says a host `lym beam start` starts the area or that `lym reed attach` attaches, and the tree row lists no `session` verb.
  The stale attach sentence at line 720 lies in the reed section, as listed under Rejected.
- Focus 4, contract against overview: every rule the focus names is back in docs/area-contract.md, and each overview pointer into it holds.
- Focus 5, stale area: `outsideAreaCause` reads `AreaOn` and names `lym area stop` when the area file is gone or the switch is off.
  That is the working step whenever `IsAreaHub` holds only through a live scope (`internal/areaengine/inside.go:126-145`).
  Not a defect.
