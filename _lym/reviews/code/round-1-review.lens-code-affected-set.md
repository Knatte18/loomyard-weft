```yaml
lens: code-affected-set
outcome: reported
```

Lens `code-affected-set`: I traced what the diff's changed signatures, messages and behaviour force on code and documents outside the changed lines.

**Per change, the set found**

| Change | Set | State |
|---|---|---|
| `Runner.Open` sends an ungated start with no prompt | `strandbroker` `checkSpecRequest`, `lym shuttle open`, D5/Scope "open" | **Not covered** (F1) |
| Ungated spec now carries refused fields | production setters of `Parent`, `Requires` and `AwaitedShellPrefixes`; master goes through the webster kind; tackler sets `Parent: ""` | Covered. `shuttle run --parent` is refused by design (D3). |
| Ungated output files must lie inside the worktree | intake report dir, gate fixer reply path, webster fixer reports | Not verified for the intake and gate fixer paths (call budget spent) |
| `creel: unknown verb` moved to a constant | client prefix match, dispatch | Covered |
| Gate verdict constants exported | `brokerrun.go`, client mapping | Covered |
| `ToParent`, `Receiver`, `ParentReceiver` | daemon options, test rig, doc | Covered |
| `orchroute.Live` reads files inside a tent | `orchcli.OrchLive` and its doc; decision, parent-review and notice callers | Doc stale (F4) |
| `parentReceiver` rule moved to `ParentOf` | both callers | Covered |
| New in-tent refusals (reed, orch, area) | orch `doc.go`, PATTERN background | PATTERN background names a wrong verb (F3) |
| New `lym shuttle join` | overview verb lists, command registration | Covered |
| Keep-warm cap exit on step and arbiter | in-process `runUntilStop` has no cap; driver stencil | Stencil not read (F5) |
| Seam-wired runners | file headers and doc comments describing the in-process build | Some stale (F6) |
| `PATTERN-strand-broker` declared entry | `PATTERN.md` line and background file; the named tests `TestTentReach`, `TestConfinement_CheckSockets` and `TestDecide` exist | Landed with the declared text |
| `Pattern-Departure:` trailer on commit 2 | `PATTERN-shuttle-provider-seam` | Holds |
| New literal config key in a message | `PATTERN-config-key-names` | Violated (F2) |

**Findings**

**F1. BLOCKING, design: every tented `lym shuttle open` is refused.**
- `openBrokered` (`internal/shuttleengine/brokered.go`, `openBrokered`) builds a `Spec` with no `Prompt` and sends it as an ungated start.
- `checkSpecRequest` refuses `spec == nil || req.Prompt == ""` with "an ungated start carries a spec and a prompt" (`internal/strandbroker/decidestart.go:79-81`).
- The `Open` row in `TestRunner_Brokered` uses `fakeBroker`, which accepts the empty prompt, so no test sees the refusal.
- D5 and the Scope require `open` to be served by an ungated `start`.
- Related, not verified: for a tented `shuttle agent`, the host runner calls `handle.Wait()` on an unawaited session (`internal/loomcli/brokerrun.go:396-406`), while `StartSession` never waits. The correctness lens or handler should check it.

**F2. BLOCKING, design: a config key is hard-coded in a message.**
- `Client.Broker`'s no-daemon reason writes `shuttle.tenting` as a string literal (`internal/creelengine/brokercall.go`, the `reason = fmt.Sprintf(...)` of the dial failure).
- `PATTERN-config-key-names` (`PATTERN.md:23`) requires the key to be rendered in Go by `configengine`'s key-name helper from named constants. The broker code already does this with `configengine.KeyName(...)` in `handlerfacts.go`.
- I did not check why the entry's guard test lets the literal pass.

**F3. LOW, consistency: the PATTERN background names a verb that does not exist.**
- `pattern/PATTERN-strand-broker.md`, "Verbs with no request", lists orch's `remote-control-on`.
- The verb is `rc-on` (`internal/reedengine/bar.go:62`), which `internal/orchcli/doc.go` uses.

**F4. LOW, consistency: `OrchLive`'s doc comment is now false inside a tent.**
- It says the orch is live only when reed tracks the strand and reports it live, and that a gone reed session is not live (`internal/orchcli/live.go:61-65`).
- Inside a tent, `orchroute.Live` now answers from files.

**F5. MEDIUM, design (the stencil side is unverified): the driver gets a new output shape at the cap.**
- The in-process `lym loom step --until-stop` waiter has no cap (`internal/shedverbs/loopwait.go`, `runUntilStop`).
- The tented branch (`internal/loomcli/tented.go`, `tentedStep`) returns at the keep-warm cap with `ok:false` and "join it again with `lym shuttle join <id>`".
- `shuttle join` prints the step envelope nested under `answer` (`internal/shuttlecli/join.go`), not as the step envelope the driver reads. The tented arbiter behaves the same way.
- The diff changes no driver stencil to cover this. I did not read `contracts/stencils/shed/shed-template-driver.md`, so it may already handle an error from `step`.

**F6. NIT, consistency: comments still describe the old wiring.**
- `internal/reedcli/cli.go` `strandEngine` says "returns the test seam when set", but `strands` is now also the tented adapter.
- `internal/loomcli/looparm.go` `pairShuttleRunner` says "serves a verb that only stops a strand", but it now also starts kinds and the tackler.
- The file header of `internal/shuttlecli/cli.go` still says the wiring builds a reed engine.

**Tool calls**
1. Grep for production setters of refused spec fields, fixer output paths and the `Unawaited` docs: these producers were not in the manifest.
2. Grep for `RemoteControlOnVerb`, the tests the PATTERN file names, stencil verb mentions and `OrchLive`'s doc: none had been read.
3. Grep for the `runUntilStop` cap, driver prompt error handling and `PATTERN-config-key-names`: the loop waiter and that entry's text were needed. Only the PATTERN line came back.
4. Read `cardFixerSpec` and grepped for the intake report dir: these are the output paths the broker's inside-worktree rule reads.
5. Grep for the `runUntilStop` definition and the intake dir: the previous grep missed them.
6. Read the waiter in `loopwait.go` and grepped `detachfixer.go` paths and stencils naming `until-stop`: the in-process cap behaviour was not in context.

I created no throwaway repository.
