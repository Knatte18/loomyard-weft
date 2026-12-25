## Goal

```markdown
## Goal

Check each claim listed below against the code, and correct the doc where the doc is wrong.
The agents that rewrote the docs reported them on 2026-12-24; nobody has confirmed them, and some are wrong.

## How

- Judge every claim by the code on this branch. Find the sentence by its content: the line numbers are from before the last repairs.
- Correct what is wrong in as few words as fit, or cut the sentence when a reader does not need it.
  A list that goes out of date, such as files, callers or line numbers, is better cut, or replaced by where to look it up, than completed.
- Skip a claim that is wrong, already corrected or too small to matter to a reader.
- Change docs only. In `pattern`, a rule keeps its force and its reach: correct what describes the code,
  and where the code seems to break a rule, leave both and name it in the change description.
- A doc that describes a design and not what is built, such as `docs/design/gui/spec.md`, is judged as that:
  correct it only where it says how the code is today.
- Delete `docs/logging-inventory.md`, a count of one day's trace logs whose line numbers are mostly gone,
  with its link in `docs/overview.md` and its row in `internal/lymcwd/enforcement_test.go`.
- Write no report. The change description says in a sentence or two how many claims held, and names any rule the code seems to break.

The work divides well by directory among a few subagents.

## Claims

- README.md:79: says `beam.autonomy` has an `off` level that is the default; the levels are `halts` and `full`, the default is `halts`, and `off` is retired (`internal/dobbyengine/reinterpret.go`, `internal/dobbyengine/template.yaml`). Line 80 builds on the same three levels.
- README.md:125: says you approve a raddle split, or the orch does at `halts` and `full`; with `loom.raddle.auto_approve` false the run's parent approves it at every level, and with it true there is no approval (`internal/loomengine/raddletable.go`, `RaddleModeAt`).
- README.md:156: says `lym help index` lists every command meant for you; its default operator list omits `lym loom pr-continue` (`internal/loomcli/prcontinue.go`).
- README.md:162: the `gate.scoper` list omits the `rust` scoper (`internal/gateslot/template.yaml`).
- docs/code-comment-conventions.md:48: says no stencil asks an agent to load a skill; `contracts/stencils/rewrite/rewrite-template-worker.md` and `rewrite-template-reviewer.md` do.
- docs/design/gui/spec.md:64: inbox actions render in a block under the item's line, not on its first line.
- docs/design/gui/spec.md:81: a daemon that is down has a grey dot, not red; the header shows `N beams`, not `beams 2/2`.
- docs/design/gui/spec.md:82: there is no beam list, and clicking the dots does nothing.
- docs/design/gui/spec.md:85: there is no beam list in which to set a beam's level.
- docs/design/gui/spec.md:99: `resume` shows on every halt you settle, review escalations included; `cancel` and `decision` buttons also show.
- docs/design/gui/spec.md:103: there is no `findings…` button; the findings form is always shown.
- docs/design/gui/spec.md:106: a session asking (A6) is not static, since it has an `open pane` button.
- docs/design/gui/spec.md:112: a line in the smallest inbox reloads the same layout filtered to its kind, and the tile stays small.
- docs/design/gui/spec.md:122: a farm machine row has no up or down state, hardware threads, slot squares or `{parallel}` counts.
- docs/design/gui/spec.md:127: queue lines show run name, tier and time, not where each may run.
- docs/design/gui/spec.md:129: the smallest farm panel drops the throttle switch and the queue.
- docs/design/gui/spec.md:139: `in flight` also leaves out cancelled runs.
- docs/design/gui/spec.md:141: the row strip column has no sort.
- docs/design/gui/spec.md:166: the task title is not bold.
- docs/design/gui/spec.md:171: clicking the handle expands an entry, not clicking the title.
- docs/design/gui/spec.md:182: the menu labels are `Type…`, `Project…` and `Priority…`; the list also omits `Queue before…`.
- docs/design/gui/spec.md:192: a queue move redraws the whole Board panel, not just the section.
- docs/design/gui/spec.md:195: priority has its own `Priority…` form; the edit form holds only title, brief and body.
- docs/dotnet-hub.md:22: the list of whole-run causes is incomplete, since any changed file that is neither inert nor `.cs` runs whole.
- docs/gate-farm.md:106: says the Windows script ends with Ready or Setup failed; it prints that message, then runs `lym peer start` and pauses (`lymnet/peerengine/windowssetup.go:239-242`).
- docs/hub-view.md:28: a dev-mode server that starts fresh takes a new free port, not the one the state file names (`internal/hubview/run.go`, `listenForMode`).
- docs/hub-view.md:64: the autonomy switch also runs a `lym config` child, which is not in the action table (`internal/hubview/header.go`, `serveAutonomy`).
- docs/hub-view.md:191: ended runs are ranked failed and blocked first and then cut to ten, so they are not always the ten latest (`internal/hubview/gateruns.go`, `gateRows`).
- docs/hub-view.md:192: a small tile's line opens the same layout filtered to that kind, where the tile stays small (`internal/hubview/inbox.go`, `Render`).
- docs/hub-view.md:193: only the paired machine the listener is connected to shows slots and holders (`internal/hubview/templates/farm.html`).
- docs/hub-view.md:200: a small `cost-live` tile still draws the run lines; only the unknown-cost list shrinks to a count (`internal/hubview/templates/costlive.html`).
- docs/hub-view.md:202: the `cost-run` heading shows the run's slug, not its title, and links it only when the hub has a `Runs` layout (`internal/hubview/costruns.go`, `fillRunPage`).
- docs/hub-view.md:205: when the pushed records do not read or hold no child run, this machine's copy is shown (`internal/viewcli/runs.go`, `pushedRecords`).
- docs/hub-view.md:380: an action whose script is running offers `Copy slug` as well as `Edit…` (`internal/hubview/templates/board.html`).
- docs/languages.md:218: exempts only the scope kinds' packages, the test kits and lym's Go tooling from the literal test; `internal/langtable/literalscan_enforcement_test.go` also exempts `internal/hubview/server.go`.
- docs/python-hub.md:139: red-first does not keep the head's text of `pyproject.toml`, `pytest.ini`, `setup.cfg` or `tox.ini` (`pythonimpact/reader.go`, `TestSide`).
- docs/python-hub.md:141: a test-side directory is one whose name ends in `tests`, not any directory holding a test file other than the tier's `dir`.
- docs/python-hub.md:157: a source module beside tests keeps the head's text only if a directory above it ends in `tests`.
- docs/python-hub.md:236: the farm run also sets `UV_PYTHON_DOWNLOADS=never` (`languages.yaml`, `run_settings`).
- docs/python-hub.md:252: `pyNM` and `abi3` wheels of the same minor version also fit (`lymnet/farmcaller/uvlock.go`, `minorNoNewer`).
- docs/reed-exploration.md:32: says one full-height column per worktree; each placed strand gets its own window, a group window or the overview, and the shell window holds Selvage alone (`internal/reedengine/doc.go`).
- docs/reed-exploration.md:37: describes a `Column` subtree object; the placements are only own-window, overview and hidden (`internal/reedengine/render/types.go`).
- docs/reed-exploration.md:41: says reed renders the layout string itself; the only layout it issues is the even layout of a group window.
- docs/reed-exploration.md:51: says `lym reed attach` pops a maximized window; it attaches the operator's terminal in place (`internal/reedcli/attach.go`).
- docs/reed-exploration.md:56: says reed assigns `--session-id`; the Claude engine builds that flag (`internal/shuttleengine/claudeengine/command.go`).
- docs/reed-exploration.md:118: says reed owns a `render(columns)` layout function; the `render` package holds only the display vocabulary and its check.
- docs/reed-exploration.md:238: confirms "Column owns its subtree, reed renders layout", which differs from the code as at lines 37 and 41.
- docs/reed-proposal.md:29: writes the commands as `lyx reed …`, here and throughout, but the binary is `lym`; `spawn` and `deny-agent` have no matching file in `internal/reedcli`.
- docs/reed-proposal.md:158: "Its column-per-worktree part" reads as part of `internal/reedengine`, which has no column-per-worktree layout or `mplex` code.
- docs/reference/claude-accounts.md:44: the hub-wide letter check reads only the `account` key of each `beam.yaml`, not `task_account` (`internal/hubgeom/accountletters.go`, `namedAccountLetters`).
- docs/reference/claude-accounts.md:127: a resume whose run record names a registered account resolves no setting and writes no row (`claudeengine/accountenv.go`, `resolveLaunchAccount`).
- docs/reference/claude-accounts.md:133: unpinned rows of the prime and the beams are also read to set the orch reserve (`claudeengine/accountrow.go`, `orchAccounts`).
- docs/reference/claude-accounts.md:144: "Every launch resolves the setting afresh" does not hold for such a resume.
- docs/reference/claude-accounts.md:200: a reservation's ten minutes restart when a launch takes it (`claudeengine/accountreserve.go`, `takeReservation`).
- docs/reference/claude-accounts.md:309: an unused window scores 1 only with no burn and no measured session rate (`claudeengine/pickorder.go`, `windowRoomScore`).
- docs/reference/claude-accounts.md:332: `account register`, `account unregister` and `account show --explain` do not migrate the retired list.
- docs/reference/claude-accounts.md:348: a switch excludes only the account the run launched on; an earlier one can be reused after its limit resets (`claudeengine/accountswitch.go`, `SwitchAccount`).
- docs/reference/claude-accounts.md:471: "as the next section says" points at the wrong section; the orch move is described earlier, under "The orch's account".
- docs/reference/claude-trust-dialog-repro.md:22: `lym clone` is not a command; it is `lym fabric clone`.
- docs/reference/claude-trust-dialog-repro.md:23: no "Fabric-Fixture Invariant" exists; the `hubforge` fixture rule is in `PATTERN-test-isolation`.
- docs/reference/claude-trust-dialog-repro.md:49: `lym` has no teardown command; the nearest is `lym fabric remove <slug>`.
- docs/reference/tmux_scripting.md:3: calls the Windows port "tmux"; the code uses `psmux` on Windows (`internal/reedengine/doc.go`).
- docs/reference/weaving-glossary.md:29: the list of seats leaves out assistant seats and the assistant chair (`internal/seatengine`).
- docs/reference/weaving-glossary.md:34: no Go comment reserves `cartoon`, and `lym board find cartoon` returns nothing.
- docs/reference/weaving-glossary.md:35: there is no weaver note on the board, and `weaver` is now a module (`internal/weaverengine`).
- docs/reference/weaving-glossary.md:57: only a strand launched with creel's hooks gets the message in full; any other gets a typed notice and reads it with `lym creel read`.
- docs/reference/weaving-glossary.md:89: no Go file under `internal/` says `burler` is named for burling and mending.
- docs/reference/weaving-glossary.md:145: neither the board nor the code has a `shed-sub-run-block` task keeping `cartoon`.
- docs/reference/weaving-glossary.md:147: a block's sub-recipe is expanded into its own rows at build time (`internal/shedbuild`), not run as one producer.
- docs/reference/weaving-glossary.md:159: a note cannot be claimed, but it can depend on other entries (`internal/boardengine`).
- docs/reference/weaving-glossary.md:186: there is no weaver board note; the row means the one named at line 35.
- docs/reference/weaving-glossary.md:221: `lym board` finds no `shed-sub-run-block` entry and no weaver or hardener note.
- docs/rust-hub.md: the list of cases where the scoper runs every tier whole (no line reported) omits a base that is missing or not an ancestor of HEAD, and a failed git read (`internal/rustimpact/derive.go`).
- docs/shared-libs/README.md:35: `gitexec` also has `RunStdin` and other runners, not only a pair.
- docs/shared-libs/README.md:39: `logger` also has `Error`, and Warn and above go to stderr by default.
- docs/shared-libs/README.md:48: under `go test`, `LYM_TRACE=1` alone lets the durable sink run.
- docs/shared-libs/configengine.md:33: the stacks leave out the machine layer, and that the prime has no worktree layer.
- docs/shared-libs/configengine.md:42: environment variables are also resolved on the template fallback.
- docs/shared-libs/configengine.md:74: with upper layers and no base, `LoadOrTemplate` still runs `FillMissing` and `MissingKeys` (also line 262).
- docs/shared-libs/configengine.md:86: not every fill is logged; a sparse hub base and per-name map entries are not.
- docs/shared-libs/configengine.md:94: the local and machine layers refuse extra keys.
- docs/shared-libs/configengine.md:96: the warning does not always name a reconcile.
- docs/shared-libs/configengine.md:104: a machine-layer file with an old name is refused as "not in the template".
- docs/shared-libs/configengine.md:225: the `boardengine.LoadConfig` message continues past the quoted text.
- docs/shared-libs/configengine.md:251: the `FindBaseDir` not-initialized error includes no file path.
- docs/shared-libs/configengine.md:265: with upper layers, fallback-path errors are keyed on a config file path, not the module.
- docs/shared-libs/configengine.md:283: `JSONEntries` modules write through `yamlengine.SetEntries`, with no template key check.
- docs/shared-libs/configengine.md:288: `Set` also checks hub worktree writes with `ValidateWorktree` and the overlay selector rule.
- docs/shared-libs/configengine.md:328: `Edit` applies the same checks to a hub worktree file.
- docs/shared-libs/envsource.md:9: not all env reads go through `envsource.Build()`, as in `internal/githubclient/token.go`.
- docs/shared-libs/envsource.md:47: `lym board` has no `status` verb.
- docs/shared-libs/lymcwd.md:5: `lymcwd` does build the `.lym-anchor` path and trims `-LYMHUB`.
- docs/shared-libs/lymcwd.md:8: the import allowlist also includes `internal/lymdirs`.
- docs/shared-libs/lymcwd.md:27: `Getwd` is inside `internal/lymcwd`, and the test allowlist also admits `scankit` and research probes.
- docs/shared-libs/lymcwd.md:29: `Getwd` does no cleaning.
- docs/shared-libs/lymcwd.md:45: `Resolve` can also return `ErrAnchorNotRecorded` and anchor read or validation errors.
- docs/shared-libs/lymcwd.md:75: there is no board marker; `NamedWorktree` reads the worktree's `.lym-anchor`, else `"."`.
- docs/shared-libs/lymcwd.md:140: `PATTERN-cwd-resolution.md` holds no per-token ownership map; it is in `internal/lymcwd/enforcement_test.go`.
- docs/shared-libs/lymcwd.md:165: the `os.Getwd` ban has more exemptions than two.
- docs/shared-libs/lymcwd.md:190: `PATTERN.md` holds no per-token ownership map.
- docs/shared-libs/yamlengine.md:56: `Reconcile` also takes `perNameMaps` and `openMaps`, and returns `kept` and `dropped`.
- docs/shared-libs/yamlengine.md:66: lists are carried whole, not overlaid or reported leaf by leaf.
- docs/shared-libs/yamlengine.md:69: list elements are not reported as `removed` when both sides hold the list.
- docs/shared-libs/yamlengine.md:96: `MissingKeys` also takes `openMaps`.
- docs/shared-libs/yamlengine.md:109: `FillMissing` also takes `openMaps`.
- docs/shared-libs/yamlengine.md:148: the walk descends only when the file and template both hold a mapping.
- docs/shared-libs/yamlengine.md:167: `SetValues` also takes `perNameMaps`, `shapes` and `openMaps`.
- docs/shared-libs/yamlengine.md:181: list keys are accepted too.
- docs/shared-libs/yamlengine.md:210: `Known` also includes list, open-map and per-name keys.
- docs/slack-app.md:61: an old `slack.json` is removed, not moved, when the one in the credential directory is as new or newer.
- docs/slack-app.md:85: with the orch's slack button off, the relay answers other messages in the channel.
- docs/typescript-hub.md:35: with `baseUrl` set, a bare specifier is also resolved against it (`internal/typescriptimpact/resolve.go`).
- docs/typescript-hub.md:308: `--host farm`, or an upkeep call with no `--host`, still sends runs to the farm despite `beam.gate_host: local` or `farm: false`.
- pattern/PATTERN-action-scripts.md:12: for a not-started outcome, `Execute` frees both locks before recording it (`internal/actionengine/runner.go`).
- pattern/PATTERN-action-scripts.md:35: a run that fails or is stopped before the script starts settles as failed, not released.
- pattern/PATTERN-action-scripts.md:52: a done action first seen over an hour after it settled is not told (`internal/dobbyengine/actionreports.go`, `actionNewsAge`).
- pattern/PATTERN-autonomy-table.md:75: the level scan walks only `cmd/` and `internal/`.
- pattern/PATTERN-bolt-squash.md:11: the squash is not limited to once a day; a failed or refused attempt is retried after an hour, and a hub pause holds it back.
- pattern/PATTERN-bolt-squash.md:28: the destructive guard also allows the leased push in `internal/fabricengine/destroy.go`.
- pattern/PATTERN-child-processes.md:67: `EndSubject` does not end every process for the subject (`internal/runproc/end.go`).
- pattern/PATTERN-child-processes.md:76: `internal/actioncli/cli.go:87-92` removes its own record with `runproc.Remove`.
- pattern/PATTERN-child-processes.md:98: there is no `tmuxkit.Main`; `testmain.Main` calls `costkit.Start`.
- pattern/PATTERN-config-layers.md:11: `internal/modelspec`, `reviewbudget.Route` and some `dobbyengine` and `batcher` code also read layers through `configengine.StackLayers`.
- pattern/PATTERN-config-layers.md:48: the `assist_reviewer_fan` keys of `loom.code`, `arras.plan` and `motif.discussion` are open to the local layer too.
- pattern/PATTERN-config-layers.md:73: `configengine.HasMachineLayer` also gives the layer to a module whose only machine key is retired.
- pattern/PATTERN-config-layers.md:109: no load refuses a header-only stub; `refuseMovedKeys` refuses a file holding a moved old key.
- pattern/PATTERN-config-layers.md:141: `sheddriver` and `codexengine` also call `LoadOrTemplate`.
- pattern/PATTERN-config-layers.md:142: `samplerengine`, `darnengine`, `dobbyengine` and `driftengine` also call `Load`.
- pattern/PATTERN-cwd-resolution.md:6: `Resolve` requires cwd to equal the anchored directory, which can be a subdirectory of the worktree.
- pattern/PATTERN-cwd-resolution.md:15: the enforcement test also allows `os.Getwd` in `cmd/lym/main.go`, `internal/testkit/scankit` and research probes.
- pattern/PATTERN-cwd-resolution.md:34: `loomengine`, `fabricengine` and `ideengine` import `internal/lymcwd`.
- pattern/PATTERN-cwd-resolution.md:45: `Geometry` structs are also built in `internal/reportcli/cli.go` and `internal/fabriccli/clone.go`.
- pattern/PATTERN-daemon-wakeups.md:18: there is no resize watch loop or poll mode; `internal/reedengine/watchloop.go` holds only the file-watch opener.
- pattern/PATTERN-daemon-wakeups.md:263: the ticker scan covers `lymnet/` too (`scankit.SourceRoots`).
- pattern/PATTERN-dobby-runs.md:15: a pass panic halts the dobby's run and holds every pass until it re-execs (`internal/dobbyengine/passes.go`, `PassPanic`).
- pattern/PATTERN-dobby-runs.md:34: under `--no-orch`, the adopt's hold check also brings worktrees up through `orchcli.BeamUp` (`internal/adoptcli/holdcheck.go:341`).
- pattern/PATTERN-fabric-boundary.md:18: the owner set lists `configsync`, but `owners` in `internal/fabricvocab/fabricvocab.go` does not.
- pattern/PATTERN-fabric-boundary.md:30: the scan in `internal/lymcwd/enforcement_test.go` has no `configsync` carve-out.
- pattern/PATTERN-fabric-boundary.md:33: `weftnameImportOwners` leaves out `boardengine`, `fabriccore` and `fabricvocab`.
- pattern/PATTERN-fabric-boundary.md:45: `cmd/lym/rawgitmutation_test.go`, `boardguard_test.go` and `destructiveguard_test.go` enforce parts of the git rule.
- pattern/PATTERN-fabric-boundary.md:94: not every teardown tags the weft tip first.
- pattern/PATTERN-fabric-boundary.md:99: the child pushes the weft branch only for `Remove`, not `Cleanup` (`internal/fabriccore/teardownchild.go`).
- pattern/PATTERN-fabric-boundary.md:127: `destructiveGuardAllowlist` also lets other `fabricengine` files remove their own temp files, markers and probe directories.
- pattern/PATTERN-fabric-core.md:92: the engine does hold narrow tests, such as `config_test.go` and `reinterpret_test.go`.
- pattern/PATTERN-gate-farm.md:17: the `TestFarmRunRoute` list leaves out `internal/creelcli`, `lymnet/peerservice` and `lymnet/testkit/netkit`.
- pattern/PATTERN-gate-farm.md:56: the start probe binds a loopback TCP port and dials it (`lymnet/farmserve/probe.go`, `probeClosedPort`).
- `pattern/PATTERN-gate-slot.md:18`: `internal/gateslot`'s package doc mentions non-tier holders but lists none.
- `pattern/PATTERN-gate-slot.md:120`: the list of verify sites omits PR-Review, which the same section later says runs through `Verify`.
- `pattern/PATTERN-gate-slot.md:133`: `batchGateSpec` adds one entry named `batch`, which runs the `card` key's call; there are no separate `card` and `batch` entries.
- `pattern/PATTERN-gate-slot.md:149`: the template and code have a `finalize` gate key, and no `landing` gate key was found.
- `pattern/PATTERN-gate-slot.md:150`: the base command is the `code-burler-fix` call in `planVerifySource` and `darnVerifySource`, not a `final` or `landing` call.
- `pattern/PATTERN-gate-slot.md:174`: the failure record belongs to the `finalize` gate key, and timed-out, unjudged and budget-only runs write none even when they exit non-zero.
- `pattern/PATTERN-gate-slot.md:193`: `internal/sourceformat/tool.go` also calls `verifyrun.Run`, which the bullets above do not name.
- `pattern/PATTERN-gitrepo-client-boundary.md:58`: `noforceadd_test.go` scans only the non-test files directly in `internal/gitrepo`, so it does not enforce "never `git add -f`" for all of lym.
- `pattern/PATTERN-hub-events.md:20`: a web log hook was found only in `claudeengine`, none in `codexengine`; whether Codex sessions can search the web was not checked.
- `pattern/PATTERN-language-table.md:65`: the literal scan walks `scankit.SourceRoots()`, which also covers `lymnet`, not only `internal/` and `cmd/`.
- `pattern/PATTERN-language-table.md:69`: the exemptions leave out `internal/hubview/server.go`.
- `pattern/PATTERN-language-table.md:81`: the glyph alphabet scan also covers `lymnet`.
- `pattern/PATTERN-leaf-packages.md:196`: `lymnet/internal/watch/watch.go` also imports fsnotify.
- `pattern/PATTERN-lym-files.md:162`: `lymnet/peerengine/setup.go` writes `revision`, `port` and `release_key`, and no boot.
- `pattern/PATTERN-lym-files.md:174`: the peer, pin and release records of `lymnet` are written through `lymnet/internal/records`, not `internal/state`.
- `pattern/PATTERN-lym-files.md:265`: `internal/fslink/linkcalls_enforcement_test.go` also holds directory keys, which admit every link call below them.
- `pattern/PATTERN-owner-machine.md:31`: the pull request record commit runs the pre-push check (`pullRequestRecordCommitter` in `internal/loomcli/landingdeps.go`); the sentence may mean only the commits the pusher follows.
- `pattern/PATTERN-pair-remote.md:69`: the pre-push check also stops the push of a run another machine owns (`internal/loomcli/prepush.go`).
- `pattern/PATTERN-pair-remote.md:82`: a run or hub pause holds a pair pusher's start after its pre-push check has stopped a push (`pairHeld` in `internal/runpusher/start.go`).
- `pattern/PATTERN-pair-remote.md:169`: `Request.QuietAtQuestion` with agents idle at a question also skips the wait (`internal/pairteardown/skip.go`).
- `pattern/PATTERN-pair-remote.md:191`: a local-mode removal settles no claim, and a `running` batten run keeps it (`internal/pairteardown/teardown.go`, `claim.go`).
- `pattern/PATTERN-refusal-way-forward.md:22`: the "closed list of denied forms" is far shorter than the rows in `internal/shellguard/rows.go` and `push.go`.
- `pattern/PATTERN-refusal-way-forward.md:28`: the `refuse-raw` row has forms and `cmd/lym/norecoverydeny_test.go` builds it with `go test`, so `go test` is token-scanned.
- `pattern/PATTERN-reed-panes.md:188`: `BeamUp` also starts the orch session through `Runner.Start` (`internal/orchcli/start.go:188`), so creel is not the only Go code that types into it.
- `pattern/PATTERN-run-fsm.md:63`: `pairteardown.HandOver` keeps the local pair when called from inside it or while the run's landing is still owed.
- `pattern/PATTERN-run-relay.md:16`: on a `settle: operator` halt the orch still gets the post or notice for information once the hold succeeds (`relayengine/relayer.go`).
- `pattern/PATTERN-shed-driver.md:44`: `sheddriver.Deps` has no `Verify` field.
- `pattern/PATTERN-shed-driver.md:80`: the loop files omit `loopchild.go` and `loopwatchdog.go`.
- `pattern/PATTERN-shed-driver.md:86`: the import allowlist omits `gopanic` and `pauserecord`.
- `pattern/PATTERN-shed-recipe-registry.md:39`: PR-Review's off looks up `beam.pull_request` through the run's files, the board's project chain and the template; it also reads the origin, whether the branch has commits, and sometimes GitHub's rules. A comment in `loomrecipe/testdata/tapestry-rows-before-motif.yaml` repeats the old wording.
- `pattern/PATTERN-shuttle-provider-seam.md:122`: the heading in `wait.go` is "Completion Signal Invariant", not "Completion signal".
- `pattern/PATTERN-shuttle-provider-seam.md:140`: the scans also cover `apierrorretry.go` and `accountrelaunch.go`.
- `pattern/PATTERN-single-repo-hub.md:41`: `internal/hardencli/cli.go` spells `refs/lym/` in its help text.
- `pattern/PATTERN-single-repo-hub.md:53`: `archiveTagNamespaceAt` hands the code store a non-zero tag namespace in a one-repository hub.
- `pattern/PATTERN-single-repo-hub.md:58`: `CloneHub` does not push the seed; the caller does, through `PushCloneBoard`.
- `pattern/PATTERN-single-repo-hub.md:60`: a one-URL clone is refused when origin holds records under `refs/lym/` but no board.
- `pattern/PATTERN-single-repo-hub.md:66`: a failed seed can keep the hub (`settleUnansweredSeedPush`), and an existing records branch is moved back, not removed.
- `pattern/PATTERN-single-repo-hub.md:71`: one-repository cleanup also takes the records branch from `lym.primeRecordsBranch` and lists `plain_archive_tags`.
- `pattern/PATTERN-single-repo-hub.md:73`: the cleanup code branches on `facts.OneRepository`, so the hub does add a lifecycle branch.
- `pattern/PATTERN-sole-parsers.md:159`: `CheckReviewRound` also unmarshals the review frontmatter to read `prior`.
- `pattern/PATTERN-test-isolation.md:7`: the hermetic guard also exempts `docs/research/reed/tmux-control-mode-probe/`.
- `pattern/PATTERN-test-isolation.md:10`: the guard also counts `gitexec.Run`, `exec.Command` and the `hubforge` hub builders as git-spawning.
- `pattern/PATTERN-test-isolation.md:122`: `testmain` also exports `ProcPPID`, `ProcState` and `ProcComm`.
- `pattern/PATTERN-test-isolation.md:126`: with `tier2` or `tier3`, a socket on an unregistered reed capability-probe key is no finding.
- `pattern/PATTERN-test-isolation.md:158`: on Windows `startServer` does nothing.
- `pattern/PATTERN-test-isolation.md:171`: `ServerEnviron` also removes `CLAUDE_CONFIG_DIR`, `CODEX_*` and `LYM_RUN_PROCESS`.
- `pattern/PATTERN-test-isolation.md:250`: `farmstart` also runs `newuidmap`, `newgidmap` and `sshd`.
- `pattern/PATTERN-test-isolation.md:259`: other kit code also asserts beyond its own setup, such as `fabrickit`'s `RequireWorktreeSeamWarning`.
- `pattern/PATTERN-test-isolation.md:260`: `shedfake` has `CallOK`, not `Call`.
- `pattern/PATTERN-test-isolation.md:263`: `stencilkit` uses `t.Errorf` to assert which edit directive a prompt carries.
- `pattern/PATTERN-test-only-code.md:19`: the allowlist comment in `cmd/lym/testonlycode_linux_test.go` also admits a temporary entry.
- `pattern/PATTERN-test-speed.md:30`: `tierTagNames` lists only `tier0` to `tier3`, so a `tier4` or `tier5` tag passes.
- `pattern/PATTERN-test-speed.md:95`: `internal/farmlive/installed_contract_test.go:18` names `tier3`, not `tier5`.
- `pattern/PATTERN-test-speed.md:113`: the `lym` build is turned on by a tier's `prebuilt_lym` setting, not by a tag (also line 122).
- `pattern/PATTERN-test-speed.md:210`: `TestFarmRunRoute` and `TestNetworkModule_ImportsKeepTheModuleAndItsLayersApart` carry `//lym:guard` with neither `//lym:watch` nor `//lym:only`.
- `pattern/PATTERN-test-speed.md:218`: the two tests' `//lym:only` lines also leave out `release`.
- `pattern/PATTERN-tolerant-records.md:11`: `ParseArbiterAttemptDir` reads `verdict.yaml` ignoring unknown keys.
- `docs/skills.md`: names `lym init` and `lym loom abandon`, which were not found.
- `pattern/PATTERN-cli-cobra.md`: lists `sshdest` under `peercli`, `selfexec` under `hardencli` and `pairteardown` under `adoptcli`, which do not import them.
- `docs/getting-started.md`: on JSON output, leaves out the readable summary on a terminal.
- `docs/shared-libs/stencil.md`: on what burler passes.
- docs/overview.md, section `## Module dispatch`: says `main` is the only thing that imports a module; some CLI packages import other modules' CLI packages, such as `internal/beamcli` importing `internal/battencli` and `internal/configcli` importing `internal/fabriccli`.
- docs/overview.md, entry **batten**: says the `Land` row also notifies every landing; the row's only notice is posted when the records side of the pull stopped (`internal/battenshed/land.go:106`).
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: converged; each finding below was fixed or disputed by the round's fixer, and no fresh reviewer has seen the result; the fixer report says which.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - overview-cwd-resolution-stale (class consistency, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
