---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:repo-invariants
    location: _lym/plan/23-area-slack-relay.md:38
    summary: "`supervisor.slackRelay` lives in areaengine but its `presence` and `status` actions need slackengine's readers and writers and hubgeom's Slack paths, and both packages import areaengine (cards 14, 22, 23), so the card as written is an import cycle with no seam named."
    fix: "In card 23, add `plan:internal/areaengine#SuperviseConfig` and `plan:internal/areacli#superviseCmd` under **Edit:**, and state in the Intent that `SuperviseConfig` carries the relay's start argv plus three funcs (`relayStatus`, `setPresence`, `relayConfigured`) that `superviseCmd` wires in areacli from `slackengine` and `hubgeom.SlackGeometryOf`/`hubgeom.SlackMachine`, so areaengine imports neither package. This target change passed `lym loom validate-plan --overlay` together with the other target fixes of this review."
  - id: F2
    severity: BLOCKING
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/01-lymtemp-area-root.md:5
    summary: "Cards 6, 11 and 12 point `TMPDIR`/`GOTMPDIR` at a lymtemp run directory under the area root that the supervisor holds, but lymtemp exports no way to make or hold a run directory on a given `*Root` (`newRun` is unexported, `internal/lymtemp/run.go:45`) and card 1 adds none."
    fix: "In card 1, add under **Create:** `plan:internal/lymtemp#Root.NewRun` -> `func (r *Root) NewRun() (dir string, err error)`, which makes a run directory under r with the same name, mode and lock as `newRun` and holds its lock for the process's life; state in the Intent that the supervisor (card 11) calls it on `OpenAreaRoot`'s root, and add a row to `TestOpenRoot` for a run directory made under an area root. This target change passed `lym loom validate-plan --overlay`."
  - id: F3
    severity: BLOCKING
    class: design
    origin: lens:affected-set
    location: _lym/plan/23-area-slack-relay.md:51
    summary: "D12 sends every in-area reader of relay state, presence or the Slack token through the `slack-relay` verb, but card 23 converts only `away`, `status`, `SendReady` and the starter; the other in-area readers and writers of the credential and relay files are left on paths the area cannot read, so `lym slack start`, the turn-end hooks, creel's relay posts and dobby's reminders fail inside an area."
    fix: "In card 23, add under **Edit:** `internal/creelcli#slackBridge.RelayPostReady`, `internal/slackcli#slackCLI.start`, `internal/slackcli#slackCLI.setPresence`, `internal/slackcli#slackCLI.promptHook`, `internal/slackcli#slackCLI.replyHook`, `internal/slackcli#slackCLI.barLine`, `internal/slackcli#slackCLI.toggle`, `internal/slackcli#slackCLI.forwardingOn`, `internal/beamcli#waitReminderDeps` and `internal/orchengine#WithPresence`, and under **Extends:** `internal/beamcli/doc.go` and `internal/orchengine/doc.go`. State in the Intent that, inside an area, each asks `status` (configured, relay live) or `presence` through the verb in place of `RequireConfigured`, `RelayLive`, `ReadPresence` and `WritePresence`, and name the repository search that found them: every caller of `slackengine.RequireConfigured`, `RelayLive`, `ReadPresence`, `WritePresence` and `ReadCredentials` outside the relay. This target change passed `lym loom validate-plan --overlay`."
  - id: F4
    severity: BLOCKING
    class: consistency
    origin: handler
    location: _lym/plan/22-area-slack-records.md:54
    summary: "Card 22 has `slackengine.LoadConfig` read each hub-side layer file of the slack module itself through `OpenBeneath`, which breaks `PATTERN-config-layers` (`pattern/PATTERN-config-layers.md:9`: only `internal/configengine` reads or stacks a module's layer files and forms their paths)."
    fix: "In card 22, drop `internal/slackengine#LoadConfig` from **Edit:** and add `internal/configengine#Dirs` and `internal/configengine#LoadOrTemplate` there, `internal/configengine/doc.go` under **Extends:**, and under **Uses:** the seam tests that reflect over `Dirs`: `internal/battencli#TestWire_EverySeamFilled`, `internal/loomcli#TestWire_BeamRecipe`, `internal/loomcli#TestWire_DarnRecipe`, `internal/loomcli#TestWire_EverySeamFilled`, `internal/loomcli#TestWire_SamplerRecipe`, `internal/testkit/envkit#TestFullEnv_FillsEverySeam`, `internal/testkit/envkit#TestNilSeams_ReportsExactPaths` and `internal/testkit/envkit#TestNilSeams_SkipsNilLegalPaths`. Rewrite the paragraph: `configengine.Dirs` gains an opener seam, nil meaning `os.Open`, through which configengine opens every layer file; the relay's wiring sets it to `areaengine.OpenBeneath` under the hub root for an area hub, since configengine cannot import areaengine (areaengine imports reedengine, which imports configengine). This target change passed `lym loom validate-plan --overlay`. Unverified: which configengine function opens the layer files under `LoadOrTemplate`; the fixer names it in the Intent."
  - id: F5
    severity: BLOCKING
    class: design
    origin: lens:guard-reach
    location: _lym/plan/17-host-refusal.md:46
    summary: "`RootCheck` refuses a cwd under any `lyma-<uid>-*` for every verb with no outside-the-area condition, but D7 bounds that refusal to lym run outside the area; inside, `TMPDIR` is a run directory under the area root (card 6), so a tier1 test run from a pane that starts the built lym in `t.TempDir()` is refused, which breaks D9's gate-from-a-pane criterion."
    fix: "In card 17's `RootCheck` paragraph, make the area-root cwd refusal apply only when `HostProc().Self()` finds the process outside every area, and name the directory it reads as the host system temp directory, `/tmp` unless the host `TMPDIR` sets another, the directory `AreaRootPath` derives the area root under. Add a `TestArea` subtest: lym run from a pane with its cwd in a directory under the area root runs."
  - id: F6
    severity: MEDIUM
    class: design
    origin: lens:affected-set
    location: _lym/plan/22-area-slack-records.md:53
    summary: "D3 forbids the host-side relay from opening anything under the hub root through a link, but card 22 guards only four `ForwardingOn` callers: the relay's other forwarding reads (`relay.go:381`, `:631`, `:676`, `:695`, `outbound.go:188`, `bridgein.go:892`, `keeper.go:438`), its watch (`relay.go:590`), its `dropForwarding` write (`keeper.go:487`), and its board, beam, pause and config reads through `beamSlugs`, `receiverPaused`, `orchProject` and `mentionWindow` stay on plain opens."
    fix: "In card 22, add under **Edit:** `internal/slackengine#relayStart`, `internal/slackengine#wakeLoop.watch`, `internal/slackengine#wakeLoop.diskCheck`, `internal/slackengine#wakeLoop.wake`, `internal/slackengine#outbound.postMessages`, `internal/slackengine#bridgeReader.noticeChannels`, `internal/slackengine#channelKeeper.retire`, `internal/slackcli#beamSlugs`, `internal/slackcli#receiverPaused`, `internal/slackcli#orchProject` and `internal/slackcli#mentionWindow`. State in the Intent that every relay-side read of the forwarding file goes through a geometry-taking reader built on `OpenBeneath`; that the relay never writes the forwarding file, because D12 makes it in-area-written, so `channelKeeper.retire` asks no `dropForwarding` for an area hub; and that the relay's board, beam, pause and config reads open under the hub root through `OpenBeneath`. Name the search: every `ReadForwarding`, `ForwardingOn` and `ForwardingPath` use in `internal/slackengine` and every hub read in `internal/slackcli/wiring.go`'s `runRelay` deps. This target change passed `lym loom validate-plan --overlay`."
  - id: F7
    severity: MEDIUM
    class: consistency
    origin: lens:guard-reach
    location: _lym/plan/18-spawn-site-refusals.md:19
    summary: "Card 18 calls `creelcli.spawnDaemon`'s refusal a fail-loud wiring guard that D7 always refuses first, but a host creel daemon of a hub without an area reaches it while delivering to an area hub whose daemon is down (`creelengine/outbound.go:345-353` through `hubDirectory.Spawn`), with its cwd in its own hub, so `RootCheck` never runs."
    fix: "In card 18, rewrite the `spawnDaemon` sentence: it is a correctness halt reached by another hub's outbound worker, the worker retries, and a host-started daemon would serve the area hub's socket outside the area. Add a `TestArea` subtest in card 18's Intent, with `plan:internal/areacli_test#TestArea` under **Edit:**: with the area hub's daemon stopped, a post from a hub without an area starts no daemon of the area hub, and the post is delivered once a pane restarts it. Keep `DobbyStart`'s refusal as a wiring guard."
  - id: F8
    severity: MEDIUM
    class: scope
    origin: lens:guard-reach
    location: _lym/plan/17-host-refusal.md:61
    summary: "D7 has every lym hub walk skip area hubs, but `claudeengine.(*Claude).recordedHubAccountDirs` (`internal/shuttleengine/claudeengine/machineusage.go:116-135`) walks `records.Live()` and reads `ClaudeAccountsDir` under every recorded hub, area hubs included, from host processes; card 17 does not list it."
    fix: "In card 17, add `internal/shuttleengine/claudeengine#Claude.recordedHubAccountDirs` under **Edit:**, and state that outside an area it leaves out each hub `Records.IsAreaHub` reports, reading nothing under it. Name the repository search: every caller of `hubregistry.Open` with `Live`, `Lookup` or `Find` (`machinecli/hubs.go`, `slackcli/wiring.go`, `creelcli/hubdirectory.go`, `claudeengine/machineusage.go`). This target change passed `lym loom validate-plan --overlay`."
  - id: F9
    severity: MEDIUM
    class: consistency
    origin: handler
    location: _lym/plan/09-proc-area-scopes.md:9
    summary: "Card 9 routes `runMemoryCappedPlatform`, which returns `(killed, treeKilled bool, err error)` (`internal/proc/memorycap_linux.go:161`), to `runAreaCapped`, whose planned signature returns only `(treeKilled bool, err error)`, so `RunMemoryCapped` inside an area loses `killed`, the report of a command the kernel ended with SIGKILL."
    fix: "In card 9, change the `runAreaCapped` Create line to `func runAreaCapped(capper AreaCapper, cmd *exec.Cmd, limit int64, kind string, start StartFunc) (killed, treeKilled bool, err error)`, with `killed` set as `runMemoryCapped` sets it. Add to the Intent that `runScopedPlatform` discards `killed`, and add a `TestAreaCapper` assertion that the self-SIGKILL command reports `killed`."
  - id: F10
    severity: LOW
    class: scope
    origin: lens:affected-set
    location: _lym/plan/22-area-slack-records.md:50
    summary: "Card 22 sends host creel dials through `DialBeneath` in `Client.connect` and `socketAnswers` only, but `lym creel hubs` dials every recorded hub's socket, area hubs included, with a raw `net.Dial` in `daemonAnswers` (`internal/creelcli/hubsverb.go:40`)."
    fix: "In card 22, add `internal/creelcli#daemonAnswers` under **Edit:**, and extend the creel paragraph: outside every area, `daemonAnswers` dials through `areaengine.DialBeneath` under the creel root, as `socketAnswers` does. This target change passed `lym loom validate-plan --overlay`."
  - id: F11
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/00-overview.md:52
    summary: "The Shared Decision says `githubclient` and `battenshed` import `areaengine` directly, but githubclient's leaf allowlist forbids it (`internal/githubclient/leaf_enforcement_test.go:18-24`), and cards 21 and 24 install the token and the Land seam through `cmd/lym` and `battencli`."
    fix: "In `00-overview.md`'s `### Decision: import direction and seams`, rewrite the sentence as: `hubgeom`, `slackengine`, `creelengine` and the two engines import `areaengine` directly; `githubclient` and `battenshed` take the inside answer through seams that `cmd/lym` and `battencli` set (cards 21, 24)."
  - id: F12
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/15-area-memory-caps.md:38
    summary: "Card 15's `supervisor.capMemory` in areaengine passes `scopeCPUWeight`'s low weight to `proc.CapScope`, but `scopeCPUWeight` is unexported in proc and is the string `\"1\"` (`internal/proc/memorycap_linux.go:38`), while `CapScope` takes `cpuWeight uint64`."
    fix: "In card 15, add `plan:internal/proc#LowCPUWeight` -> `const LowCPUWeight uint64 = 1` under **Create:**, state that `scopeCPUWeight` is derived from it, and have `supervisor.capMemory` pass `proc.LowCPUWeight` for a `run` scope. Unverified: that the plan gate admits the added Create line, which this review did not overlay."
  - id: F13
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/17-host-refusal.md:63
    summary: "Card 17 says cross-hub creel already takes an area hub's names from its registry entry alone and is untouched, but outside an area `creelcli.hubGeometry` builds them from the Bolt record (`internal/creelcli/hubdirectory.go:180-193`), and card 22 changes it."
    fix: "In card 17, replace the sentence `Cross-hub creel already takes an area hub's names from its registry entry alone (the creel part) and is untouched.` with `Host creel's geometry of an area hub comes from its area-registry entry (card 22).`"
  - id: F14
    severity: LOW
    class: consistency
    origin: lens:repo-invariants
    location: _lym/plan/26-area-pattern.md:31
    summary: "Card 16's attach ends what is left in an attach scope through `runproc.EndProcess`, and its `lym area attach-client` execs tmux, but no card updates `PATTERN-child-processes`' `EndProcess` bullet, which lists its users (`pattern/PATTERN-child-processes.md:52-53`), or `PATTERN-cli-cobra`'s interactive-handoff exception (`pattern/PATTERN-cli-cobra.md:46-50`)."
    fix: "In card 26, make the `EndProcess` bullet gain `lym reed attach`'s area branch beside `lym area stop`. In card 22, make the `PATTERN-cli-cobra` background change also add `lym area attach-client` and the area branch of `lym reed attach` to the interactive-handoff exception."
  - id: F15
    severity: LOW
    class: scope
    origin: lens:guard-reach
    location: _lym/plan/23-area-slack-relay.md:48
    summary: "Card 23's `RootCheck` exemption for `lym slack relay` guards a state that cannot occur: the supervisor starts the relay with its working directory at `/`, so `RootCheck`'s cwd walk never meets an area hub for it; only the `--hub-path` check through `GuardPath` needs `SupervisedRelay`."
    fix: "In card 23, delete the sentence `RootCheck exempts lym slack relay on the same condition.` and drop `plan:internal/areacli#RootCheck` from its **Edit:** list. In card 17, drop `lym slack relay` from `RootCheck`'s exempt list."
  - id: F16
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/plan/01-lymtemp-area-root.md:31
    summary: "Card 1 adds `TestOpenRoot` rows asserting that an area root that is a link or has mode 0755 is refused, but `OpenAreaRoot` reaches the same `openRoot` and `checkRoot` checks that the existing rows `refuses a root that is a link` and `refuses a mode other than 0700` already pin (`internal/lymtemp/root_test.go:69`, `:105`)."
    fix: "In card 1, cut the link and 0755 rows from the `TestOpenRoot` sentence and keep only the row that a fresh area root is created 0700 at `AreaRootPath`'s path. Lower the card's tier0 estimate to match."
---

### [BLOCKING] Card 23's supervisor needs slackengine and hubgeom, which import areaengine

**Location:** `_lym/plan/23-area-slack-relay.md:38`

**Issue:** `supervisor.slackRelay` in areaengine serves `presence` (writes the machine's presence in lym's credential directory) and `status` (configured, relay state, bridged machines). Both are slackengine readers and writers over paths that `hubgeom.SlackGeometryOf`/`SlackMachine` build. Cards 14, 18 and 22 make hubgeom import areaengine, and cards 22 and 23 make slackengine import it. `go list -deps ./internal/areaengine` today holds neither package. The card names no seam through `SuperviseConfig`, and neither `SuperviseConfig` nor `superviseCmd` is among its targets.

### [BLOCKING] No exported run-directory creator for the area root

**Location:** `_lym/plan/01-lymtemp-area-root.md:5`

**Issue:** Card 6's `EnvRoots` and card 11's `SuperviseConfig` carry "the run directory it holds under the area root", and D6 points `TMPDIR` and `GOTMPDIR` at it. lymtemp's exported API is `Dir`, `MkdirTemp`, `CreateTemp`, `Remove`, `ProcessRoot`, `MkdirPrivate`, `Root.Path` and `Root.Sweep`, all on the process root. `Root.newRun` is unexported. `PATTERN-lym-files` puts every temp directory under lymtemp, so the supervisor cannot make the directory itself.

### [BLOCKING] In-area readers of Slack credentials and presence left unconverted

**Location:** `_lym/plan/23-area-slack-relay.md:51`

**Issue:** D12 says in-area code reads presence and relay state only through the verb, because lym's credential directory and `<area state dir>/relay/` are unreadable inside. Card 23 converts `away`, `status`, `SendReady` and `starter.ensure`/`StopRelay`. These sites still read or write those files directly:
- `slackBridge.RelayPostReady` (`RelayLive`), so the in-area creel daemon refuses every relay post;
- `slackCLI.start` and `forwardingOn` (`RequireConfigured` reads the token file);
- `setPresence` (`lym slack back`);
- `promptHook` and `replyHook` (presence read and write);
- `barLine` and `toggle` (presence);
- dobby's `waitReminderDeps` (presence);
- `orchengine.WithPresence`.

This misses an enumeration rather than one site, so the finding is about the method: the card names no search.

### [BLOCKING] Card 22 has slackengine read config layer files itself

**Location:** `_lym/plan/22-area-slack-records.md:54`

**Issue:** `PATTERN-config-layers` rules that only `internal/configengine` reads or stacks a module's layer files and forms their paths. `slackengine.LoadConfig` calls `configengine.LoadOrTemplate` today (`internal/slackengine/config.go:50`). The card has slackengine open each hub-side layer file through `OpenBeneath` before decoding, which moves layer reading out of configengine. configengine cannot import areaengine, since areaengine imports reedengine and reedengine imports configengine, so the symlink-safe open has to enter configengine through a seam.

### [BLOCKING] The area-root cwd refusal also fires inside the area

**Location:** `_lym/plan/17-host-refusal.md:46`

**Issue:** D7 frames the `lyma-<uid>-*` cwd refusal inside "every lym verb run outside the area". Card 17's `RootCheck` applies it "for every verb, the exempt ones too" with no outside condition, and does not say which temp directory it reads. Inside an area, card 6 points `TMPDIR` at a run directory under the area root, so `t.TempDir()` and hubforge hubs of a gate run from a pane lie under `lyma-<uid>-<h>`. A tier1 test there that starts the built lym in such a directory is refused. That breaks D9's criterion that a gate tier runs from a pane.

### [MEDIUM] The relay's hub reads are guarded at four sites only

**Location:** `_lym/plan/22-area-slack-records.md:53`

**Issue:** D3 binds the relay to open nothing under the hub root through a link, and D12 makes the forwarding file in-area-written and relay-read. Card 22 calls its four `ForwardingOn` callers "every relay-side reader". A grep finds seven more `ReadForwarding` reads, the `wakeLoop.watch` on the forwarding directory, and the relay's own `dropForwarding` write from `channelKeeper.retire`. Beyond the forwarding file, the relay's `Hub` seams read the board, beam records, pause records and the mention-window config under the hub through plain opens: `beamSlugs`, `receiverPaused`, `orchProject` and `mentionWindow` in `internal/slackcli/wiring.go`.

### [MEDIUM] The creel daemon spawn refusal is reachable, not a wiring guard

**Location:** `_lym/plan/18-spawn-site-refusals.md:19`

**Issue:** `refusal-spec.md` admits a wiring guard only when no on-disk state reaches it. The host daemon of a hub without an area reaches `spawnDaemon` for an area hub through its outbound worker whenever the area hub's daemon is down, and the card's own sentence ("its outbound worker retries") names that path. Its miss would start an area hub's daemon outside the area, so it guards something critical and takes a reaching test.

### [MEDIUM] The Claude usage hub walk reads under area hubs

**Location:** `_lym/plan/17-host-refusal.md:61`

**Issue:** `recordedHubAccountDirs` reads `fabriclayout.ClaudeAccountsDir` of every hub `records.Live()` answers, and `Live` includes area-registry entries. A host Claude engine of another hub thus reads agent-written files under an area hub, which D7's hub-walk rule forbids. Card 17 names only machinecli's walks and no search.

### [MEDIUM] `runAreaCapped` drops `RunMemoryCapped`'s `killed` result

**Location:** `_lym/plan/09-proc-area-scopes.md:9`

**Issue:** `runMemoryCappedPlatform` returns `killed, treeKilled, err`, and `killed` reports a command the kernel ended with SIGKILL. The card routes it to `runAreaCapped`, whose Create signature returns `treeKilled, err` only.

### [LOW] `lym creel hubs` dials area hubs' sockets with a raw dial

**Location:** `_lym/plan/22-area-slack-records.md:50`

**Issue:** `daemonAnswers` in `internal/creelcli/hubsverb.go:40` runs `net.Dial("unix", socketPath)` on each recorded hub's socket. That is a host-side connect to an area hub's creel socket outside D3's `O_PATH` rule, and card 22 covers only `Client.connect` and `socketAnswers`.

### [LOW] The overview names two packages that will not import areaengine

**Location:** `_lym/plan/00-overview.md:52`

**Issue:** githubclient's leaf test admits no areaengine import. Card 21 installs the token path from `cmd/lym`, and card 24 wires `InsideArea` from `battencli`. The overview tells an implementer the opposite.

### [LOW] Card 15 names an unexported proc constant from areaengine

**Location:** `_lym/plan/15-area-memory-caps.md:38`

**Issue:** `scopeCPUWeight` is unexported in proc and typed as the string `"1"`, so areaengine cannot pass it, and it does not fit `CapScope`'s `uint64` parameter.

### [LOW] Card 17's claim about cross-hub creel contradicts the code and card 22

**Location:** `_lym/plan/17-host-refusal.md:63`

**Issue:** Outside an area, `hubGeometry` calls `hubgeom.CreelGeometry`, which reads the Bolt record. Only the inside branch reads the registry. Card 22 adds the outside registry branch, so card 17's "already … untouched" is false.

### [LOW] Two PATTERN backgrounds stay stale after card 16

**Location:** `_lym/plan/26-area-pattern.md:31`

**Issue:** The `EndProcess` bullet lists the verbs that end processes through it, and the interactive-handoff exception lists the commands that hand stdio to tmux. Card 16 adds one of each, and neither background change lists it.

### [LOW] The relay's `RootCheck` exemption guards no reachable state

**Location:** `_lym/plan/23-area-slack-relay.md:48`

**Issue:** The supervisor starts the relay in `/`, so `RootCheck`'s cwd walk finds no area hub for it. The exemption adds an escape hatch that no input uses.

### [LOW] Card 1 re-pins `openRoot`'s link and mode checks

**Location:** `_lym/plan/01-lymtemp-area-root.md:31`

**Issue:** `OpenAreaRoot` reaches the same `openRoot` and `checkRoot` that `TestOpenRoot`'s existing link and mode rows cover. Only the area root's path and creation are new behaviour.

## Rejected

- Lens repo-invariants finding 5 (no test file named per tier): the cards name no files, so nothing in them forces a mixed-tier file, and the test-speed scan refuses one at the card gate.
- `TestAreaHubRefusal` (card 17) merged into `TestAreaCLI`: weighed and dropped. It drives the root pre-run's refusals from `cmd/lym`, a different package's surface, and covers behaviour no planned test reaches.
- Card 14's outside `BootArea` branch as an unreachable guard: the card already classes it as a wiring guard with no reaching test, and the guard-reach lens confirmed that every host path reaches `RootCheck` or attach first.
