---
round: 1
focus:
  - "Every route that can start an area's supervisor or launcher (`lym area start`, the hidden supervise and exec verbs, reed's bootThroughSupervisor, VerbBeamStart, a live supervisor found by bootLiveSupervisor): does each one reach `areaengine.CheckConfinement` before any area process runs, so no hub starts in an area with no fence as the record requires?"
  - "`internal/areacli/start.go`: which side effects (machine id write, makeAreaWriteDirs, anything in prepareStart) happen before CheckConfinement refuses, and does the refusal's position leave any state that a later start or a host-side hub start trips over?"
  - "`internal/hubgeom/areaboot.go`: the `outside` branch (a hub already running in an area) now wraps the tenter refusal in place of 'start them from a pane of the hub's server'; is that way forward correct for that case, and do the reed boot and dobby/creel refusals still tell the operator a working way forward?"
  - "Removal scope against the record and its added decision: is anything that builds or applies a Landlock or seccomp restriction left in lym outside `internal/farmserve`, and did the diff remove or weaken anything the record keeps (the symlink-free open family and its callers, the inside test, CapAdmission, the attach-scope seccomp check, CheckLegacyTIOCSTI, grants, geometry, supervisor scopes and host exits, deploy record, Slack relay)?"
  - "`internal/areaengine/grants.go`: does the access-name form of PathGrant keep every consumer's meaning (Writes, Executes, AreaWriteDirs, show's output, startchecks), including write no longer implying the read bits the old mask carried?"
  - "Deleted and renamed tests (`area_test.go`, `ruleset_test.go` to `startchecks_test.go`, `cli_test.go`, `kernel_test.go`, `areaboot_*_test.go`, machinecost `cli_test.go`): did any assertion on behaviour the change keeps (grants, geometry, start checks, show, supervisor protocol) go without another test holding it, and does each kept test still check what its name says?"
  - "`internal/areacli/show.go` and `docs/area-contract.md`: does `lym area show` print what the summary claims (resolved grants with access names, hubs outside the creel root, the confinement refusal), and is dropping its `--task` flag licensed by the session-narrowing removal?"
  - "`internal/shuttleengine`: with prepareSessionLaunch and inAreaSession gone, does every launch, relaunch and open path still call engine.Prepare with the same error wrapping each caller had?"
  - "Supervisor/launcher wire protocol and the machinecost machine record: the Answer.Rules field, the launcher's first message and the machine record's Landlock ABI field change; does any other binary or stored record read them, and does that bear on the summary's `two-way` door and `area` blast radius given the diff also touches shuttleengine, hubgeom and tools/machinecost?"
  - "`hubgeom.SessionNarrowedEnv`: nothing sets it any more; is keeping its readers consistent with the record's 'stays as data with no consumer' rule, and are its doc comments still true?"
  - "Docs and comments the diff changes (`docs/area-contract.md`, `docs/overview.md`, README, glossary, `pattern/PATTERN-closed-area.md`, package doc.go files): do any still describe a Landlock ruleset, session narrowing or kernel check as lym's, and does any claim in `_lym/landing/summary.md` fail against the diff?"
---

The diff is almost all removal, so the risks sit in three places:
a path that still starts an unfenced area, a kept part that lost behaviour or test coverage with the removal,
and the merge-danger call against the protocol, record and package reach the diff has.
