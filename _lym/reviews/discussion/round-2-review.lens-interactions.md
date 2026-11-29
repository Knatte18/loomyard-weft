```yaml
lens: interactions
outcome: reported
```

Task: interactions lens. I traced each pair of decisions that act on the same state, then checked the criteria and constraints against those decisions.

Pairs checked:
- D2 lock and handoff × D7 re-exec: broken (lock across exec, F-d)
- D2 handoff of another handshake version × D7 pending-update hold: held
- D2 snippet's previous-binary fallback × D7 "previous stays until first connect": held
- D2 kept binaries by digest × D7 caller sends the installed `lymfarm`: held
- D2 handshake version in pairing × D7 frozen handshake and new-pairing path: held
- D2 candidate refresh × D6 port re-pick × D3 criterion: broken (F-e)
- D2 bootstrap on the listener port × D5 auth before any frame: held
- D4 listener drain on binary replace × D1 install order (`lymfarm` before `lym`): held
- D4 socket protocol-version check × D7 build-id compare × D12 "runner of the caller's build": broken (F-a)
- D4 drain on opt-out × D2 pair refusal: held
- D4 one farm at a time × D2 one pairing per hub: held
- D3 frame cap and heartbeat × D7 binary update and D8 Go distribution over the held connection: held
- D6 slot count in hello × D14 clamp × D15: held
- D7 frozen hello × D6 slot count, D8 Go version, tool lines and packages in the hello: broken (F-b)
- D7 update hold × D13 trim hold × D15 farm-queue hold: held
- D7 new server's failed start probes → exec previous × D9 stop on probe failure: held
- D9 down causes × D7 down-while-pending × D18 status reason: held
- D10 tmpfs mount × D7 re-exec and a killed server's restart × D10 start sweep: broken (F-c)
- D10 lymtemp root in the `tmp` sibling × D11 runner drop to the run user: broken (order, F-h)
- D10 grant-time floor → trim and busy × D13 hold-then-trim: held (D13 Bound reconciles)
- D10 and D12 run-directory deletion order × D12 PID-namespace kill: held
- D11 install-directory contents list × D7 staged update binary × D2 fetch temporary file: broken (F-g)
- D11 final override set × D12 env path rewrite under `tree` × D13 `-mod=readonly`: held
- D11 shared `GOCACHE` and run user × D13 root-run trim: held
- D11 world-readable Go directory × D8 Go kept by version: held
- D12 runner timeout and grace × D17 caller deadline and no verdict: held
- D12 low-free-space flag × D10 floor × D17 no verdict: held
- D12 stray files in the result × D17 local rerun's fresh listing: broken (F-f)
- D12 runner one-slot pool × D11 `LYM_GATE_SLOT` override × D16 inherited-slot call stays local: held
- D13 file proxy × D11 `GOTOOLCHAIN=local` × D8 exact `GOVERSION`: held
- D14 no local ticket while farm-queued × D15 tickets counted ahead and queue moves: held
- D14 late grant release × D15 move cancels the request it leaves: held
- D15 exclusion of no-verdict records × D17 no-verdict record × D18 host: held
- D15 farm `WallSec` with transfer × D18 definition: held
- D16 `shared_build` local × D15 candidate: held
- D17 local rerun lease × D14 farm-lease end: held
- Constraint non-root mode × D2, D9, D10 and D11 criteria: held (propagation left to other lenses)
- Constraint daemon wakeups × D3 backoff, D8 5 s retry, D15 1 s re-estimate: held
- Constraint green record × D17 no-verdict record: held
- D2 criterion (other handshake version) × D2 snippet flow: held
- D7 criterion (second caller not granted while pending) × D4 one farm per hub: held
- D10/D12 criterion (stray by farm, not local) × D17 rerun listing: held

Findings:

F-a — MEDIUM, design, `_lym/discussion/decision-record.md:99`
- Summary: D7 compares the server's build with the `lymfarm` beside the listener's `lym`, read once per connect (`:133`, `:136`), but D4 checks a gate call only by farmwire protocol version (`:99`).
- Break: a gate call from a `lym` of another build reaches the listener and is served by a runner of the listener's build. Two such calls are one started before a deploy that reconnects after the old listener drains, and a `lym` at another path.
- Result: D12's rationale that "the farm's guards never drift from the caller's" (`:243`) does not hold for that call.
- Fix: the unix-socket message carries the calling `lym`'s matching `lymfarm` build id, and a call whose id differs from the connected server's runs locally.
- Evidence: decision-record.md:99, :133, :136, :243.

F-b — MEDIUM, design, `_lym/discussion/decision-record.md:132`
- Summary: D7 freezes the handshake, "a hello naming the server's build id and protocol version", but other decisions put more into that hello.
- D6 puts the farm's slot count in "its hello" (`:125`). D8 puts the Go version, the `git`/`tmux` lines and "the OS packages it has of those the caller names" there (`:153`).
- Break: the D8 package report needs the caller's list before the hello, so it cannot be part of a frozen hello sent first. Each new provisioning field, such as a .NET SDK for work hubs, would also force a new pairing.
- Fix: keep only the build id and protocol version in the frozen hello. Move the slot count, toolchain and package report to an unfrozen message sent after the caller names its packages.
- Evidence: decision-record.md:125, :132, :153.

F-c — MEDIUM, design, `_lym/discussion/decision-record.md:181`
- Summary: D10 has the server mount its own `size=16g` tmpfs at `/srv/lf`, but a tmpfs mount outlives the process that made it.
- Break: D7's re-exec (`:138`), and a restart after a killed server (`:189`), each meet a RAM root that is already mounted. The record does not say whether the start reuses it or mounts again.
- Result: a second mount stacks over the first. It hides the old cache, prebuilt binaries and leftover run directories, which still hold RAM the D10 sweep can no longer reach. That breaks the 24 GB budget D10 and the Open risks size against (`:367`).
- Fix: D10 states that a start reuses an existing tmpfs at the RAM root, or unmounts it first, before the sweep.
- Evidence: decision-record.md:138, :181, :189, :367.

F-d — LOW, design, `_lym/discussion/decision-record.md:64`
- Summary: D2's exclusive lock guards against a second server, and D7 re-execs the server in place (`:138`). The record does not say the lock survives the exec.
- Break: Go opens files close-on-exec, so a file lock drops at the re-exec. A shortcut start in that window takes the lock and becomes the server with only its own pairing. The re-exec'd server then hands over "its pairing" (`:65`), one pairing, and exits.
- Fix: the lock fd is kept across exec, or the handoff carries every pairing the handing server holds.
- Evidence: decision-record.md:64, :65, :138.

F-e — LOW, consistency, `_lym/discussion/decision-record.md:377`
- Summary: the D3 criterion has the farm reconnect "after a restart of the listener on another port named in the last connect's candidates". No decision produces that case.
- D6 changes the port only when `pair` re-picks it, and that prints a new target (`:123`). The listener's new port is never in a connect made before the restart (`:68`).
- Fix: the criterion tests an address change on the same port, and D6 states that a port change needs the new target pasted into the shortcut.
- Evidence: decision-record.md:68, :123, :377.

F-f — LOW, design, `_lym/discussion/decision-record.md:303`
- Summary: D12's result message carries the farm attempt's stray files (`:238`), but D17's local rerun takes a fresh listing after the local lease, and no decision carries those strays into the rerun's verdict.
- Today `retryTier` passes one listing to every attempt, "so a file an earlier attempt left still fails the run" (internal/gatecli/tierrun.go:88-91). A crashed farm attempt's stray files are now dropped silently.
- Fix: D17 states whether the farm attempt's stray files fail the call.
- Evidence: decision-record.md:238, :303; internal/gatecli/tierrun.go:88-91.

F-g — LOW, consistency, `_lym/discussion/decision-record.md:211`
- Summary: D11 lists what the install directory holds "only" and names a fetch's temporary file (D2). It leaves out D7's update binary, which the server writes "beside its own in the install directory" and probes before the swap (`:137`).
- Fix: add the staged update binary to D11's list.
- Evidence: decision-record.md:137, :211.

F-h — LOW, consistency, `_lym/discussion/decision-record.md:183`
- Summary: D10 has the runner open an `internal/lymtemp` root in the `tmp` sibling and sizes the path for the run user's uid. D11 has the runner drop to the run user "before it starts any command", but neither says the root is opened after the drop.
- Break: lymtemp refuses a root not owned by the user (pattern/PATTERN-lym-files.md:65). A root opened as root becomes `lym-0`, owned by root, and the run user's nested lym processes refuse it.
- Fix: D10 states that the lymtemp root is opened after the uid drop.
- Evidence: decision-record.md:183, :200; pattern/PATTERN-lym-files.md:65.

Tool calls: none.
