# Remove lym's Landlock and seccomp code; area start refuses until tenter

The confinement kernel of the closed area (Landlock, seccomp, the ruleset, the contract) moves to its own Go module, tenter.
This change removes it from lym first, so the two never live side by side; a later change makes lym call tenter.
No hub runs in an area today, and none can after this change: every start refuses and names why.

## What is removed

- `internal/areaengine`: the kernel's Landlock ABI check and probe (`CheckKernel`, `LandlockABI`),
  the ruleset and its rights (`Rule`, `Ruleset`, the access masks), `Restrict` and `Narrow` with the seccomp filter and its BPF assembler,
  the contract (`ContractOf`), the session narrowing (`SessionRuleset`, `NarrowsToPair`, `SessionLaunchLine`),
  the supervisor's `rules` verb and `HubRulesFromInside`, and their tests.
- The launcher no longer receives a ruleset or restricts itself; it reads only the hub root and starts the area's processes.
  The attach client enters its attach scope and becomes the tmux client with no self-restriction,
  and the attach-scope answer carries only the tmux socket directory.
- `internal/areacli`: the hidden `lym area session` verb, `RestrictionToMeasure`,
  and the tests that need a Landlock domain (`TestArea`, `TestAreaEngineSessions`, the survey walk and its probe).
- `internal/shuttleengine` no longer wraps provider lines in the session verb inside an area.
- `tools/machinecost`: the `-landlock` probe, its rule count and the kernel's Landlock ABI in the machine descriptor of its report.

## What stays

The area file, the grant list `area.grants` and its config, the geometry, the supervisor with its scopes and host exits,
the deploy record, the Slack relay, reed's view of the area and Claude's per-hub state home stay, as the later change hands them to tenter.
The inside test, `CapAdmission` and the attach-scope check stay: they only read `Seccomp_filters` from `/proc`.
`CheckLegacyTIOCSTI`, a terminal check, stays.
A path grant (`PathGrant.Access`) now carries its access names instead of a Landlock mask, so no Landlock right is left in lym.

## What refuses

`areaengine.CheckConfinement` refuses every area start, naming that the confinement lives in tenter
and the way forward: turn `area.enabled` off and start the hub without an area.
`lym area start` reaches it where the kernel check stood, after its file and write checks,
so `lym beam start` from a host shell over an area hub refuses the same way.
reed's server boot and the dobby or creel daemon spawn of a hub with `area.enabled` on now end their refusals with it too,
in place of their earlier way forwards, which pointed at starting the area or starting from a pane of the hub's server.
So does the refusal every host verb over an area hub meets, in place of one that pointed at `lym s`, `lym beam start` and `lym reed attach`.
Where a process of the area still runs while its area file is gone or `area.enabled` is off,
the boot and spawn refusals name `lym area stop` instead, since turning the area off changes nothing there.
`lym area show` prints the hub's resolved path grants with their access names, the hubs outside the creel root,
and the refusal under `confinement`; its `--task` flag and its rules and contract fields are gone.
`docs/area-contract.md` says the same and drops the Landlock specifics.
The research studies this change acts on (area access probes, the Landlock ABI 9 kernel study and the Landlock trials)
and their index entries in `docs/research/README.md` now record what the move removed.

## Design decisions

- The symlink-free open family (`OpenBeneath`, `OpenRegularBeneath`, `DialBeneath`, `ChdirBeneath`, `OpenWorktree`, `ChdirWorktree`) stays with its callers.
  These are `openat2` opens that apply no Landlock or seccomp restriction,
  and the parts this change keeps (the area config read, the Slack relay, creel's dial, reed's area attach, the supervisor) depend on them.
  Whether lym later switches them to tenter's copy is the later change's call.
- The narrowed-session marker `LYM_AREA_NARROWED` moves from `areaengine` to `hubgeom`, its one reader, as `hubgeom.SessionNarrowedEnv`.
  Nothing in lym sets it any more; its readers, which keep a narrowed session from starting a hub-wide daemon, stay for the confinement tenter brings.
- The confinement refusal sits where the kernel check stood in `start`, after the area file and write checks,
  so the operator still sees a broken area file first; the supervisor spawn after it stays in place for the later change to reach.
- The farm server's own seccomp sandbox (`internal/farmserve`) is no part of the closed area and is untouched.
- The research study `area-outside-needs-survey.md` and its index entry now name the removed walk test as a file at the study's commit.

## To check by hand

- Removing `TestArea` (`internal/areacli/area_test.go`) also removed the only tests of parts this change keeps:
  the `lym area deploy` flow, the Slack relay as the supervisor's child, the cap and kill-scope refusals, the host exits' refusal of commands from inside the area, and the attach scope.
  `TestHostWindow` in `internal/areacli/hostexits_test.go` stays.
  No started area can host them until lym calls tenter, so the gap is accepted here and the tests return with that later change.
- `docs/overview.md:722`, in the reed section, still says the attach client restricts itself to the area before it becomes `tmux`;
  this change removes that self-restriction, so the sentence is stale.
- `docs/overview.md:2634` still describes `area-contract.md` as what a process inside a closed area may touch and reach,
  while the page now states what lym holds of an area.
- `CheckConfinement`'s way forward (`internal/areaengine/confinement.go`) says to run `lym config area --set enabled=false` from a host shell,
  but `lym config area` finds the hub only from the working directory, so an operator meeting the refusal over `--hub-path` must first change into the hub.

## Merge danger

**Door:** two-way
**Blast radius:** shuttle
