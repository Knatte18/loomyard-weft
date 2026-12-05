```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find its callers, docs, rules and commit claims, and report any the diff leaves wrong.

**Per change, the set found, covered or not**

- **`slackcli` `c.ensure` now starts the hub's creel daemon inside an area** (`internal/slackcli/wiring.go:164-170`, `startCreelForAreaRelay`).
  - Callers of `c.ensure`:
    - `start` (`cli.go:589`): covered.
    - `away` (`cli.go:664`): covered.
    - The slack button's `forwardingOn` (`toggle.go:219`): covered by the code, but the package doc does not name it (finding 2).
  - Other in-area callers of `slackengine.EnsureRelay`/`EnsureRelayWhileAway` that reach the supervisor without the daemon start, so not covered (finding 1):
    - `orchcli/start.go:652` (`relayStarter`)
    - `fabriccli/anchordeps.go:287` (`StartRelay`)
    - `beamcli/dobbydeps.go:1276` (the dobby tick)
  - Docs:
    - `internal/slackcli/doc.go:54-55`: updated, but names an incomplete set (finding 2).
    - `internal/slackengine/doc.go:16-17` and `internal/areaengine/doc.go:80-82`: still true, not stale.
  - The rule `creelcli/doc.go:56`, "the daemon spawn refuses an area hub from a process outside its area", agrees with the change.
- **New `creelcli.StartHubDaemon`**
  - Its only caller is `startCreelForAreaRelay`.
  - `creelcli/doc.go` gains a line for it: covered.
  - No test file references it; that belongs to the code-tests lens.
- **New `creelengine.Client.Reach`**
  - Its only caller is `StartHubDaemon`.
  - The daemon's `serve` (`server.go:259-266`) answers a connection closed with no request through `fail`, and its write error is discarded. No other reader is affected: covered.
- **`TestArea` replaces `creel hubs` with `creel log`**
  - Other uses of `creel hubs` (`contracts/orchrole/orch-role.md:563`, `internal/consoletitle/doc.go:8`, `creelcli/hubsverb.go`) only list hubs and never claim it starts a daemon. Nothing is left stale: covered.
- **`TestArea` fixtures and probes** (git identity, Write grant on the bare origins, supervisor-socket bind path, creel-directory bind/write, config gate from a pane, `strandName` last line)
  - Every change is local to `internal/areacli/area_test.go`. No shared helper or other test reads these fixtures: covered.
- **Study preamble and research index** (`docs/research/platform/landlock-abi9-kernel-2026-11-30.md`, `docs/research/README.md`)
  - Both carry the same outcome text in one diff, as PATTERN-research-preamble asks: covered.
- **Declared PATTERN changes:** the directive declares none, and the diff touches neither `PATTERN.md` nor `pattern/`. Nothing to land.
- **Commit trailers:** no commit in the range carries `Pattern-Departure:`, so none needs judging.
- **Commit message claims:** one does not match the code (finding 3).

**Findings**

1. **LOW · design** — `internal/slackcli/wiring.go:164`
   - Only in-area relay starts that go through slackcli's `c.ensure` start the creel daemon first. Three other in-area paths still ask the supervisor for a relay with no daemon start:
     - orch start's `relayStarter`
     - the anchor change's `StartRelay`
     - the dobby's tick through `EnsureRelayWhileAway`
   - The relay's first read keeps retrying (`slackengine/relay.go:297, 319`), so these paths recover only once another in-area creel call starts the daemon.
   - Evidence: `internal/orchcli/start.go:652`, `internal/fabriccli/anchordeps.go:287`, `internal/beamcli/dobbydeps.go:1276`, `internal/slackengine/start.go:148-157`.
2. **NIT · consistency** — `internal/slackcli/doc.go:54-55`
   - The doc says inside an area `start` and `away` start the daemon. The slack button's switch-on (`forwardingOn`, `toggle.go:219`) does too, through the same `c.ensure`.
   - Its parallel paths outside slackcli (finding 1) do not, so the doc's account of which verbs start the daemon is incomplete.
   - Evidence: `internal/slackcli/toggle.go:219`, `internal/slackcli/wiring.go:164-170`.
3. **LOW · consistency** — commit `2f68a6f28` message
   - It says the relay's first creel read "was refused for good" when the daemon was down.
   - `firstRead` retries every refusal except a strand-pane claim, with backoff, while the lock is held. The read was refused only until some in-area process started the daemon.
   - The change description's "refused on every retry" is the accurate wording.
   - Evidence: `internal/slackengine/relay.go:296-321`.

**Tool calls**

1. `grep` over the docs and specs for claims about the creel daemon and relay in an area, for users of `creel hubs`, and for `slackengine/doc.go`'s area lines. My context did not hold the doc-side readers of the changed behaviour.
2. `grep` of `creel hubs` in `orch-role.md`, `consoletitle/doc.go` and `hubsverb.go`, and of the relay lines in `areaengine/doc.go` and `slackrelay.go`. I needed the wording at the sites the first search named.

I created no throwaway repositories.
