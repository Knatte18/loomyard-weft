```yaml
lens: interactions
outcome: reported
```

Interactions lens: I checked each pair of decisions that act on the same state, key, verb or ordering, then checked the criteria and constraints against them.

**Pairs checked**
- D9 × D10 (autonomy switch): broken. D9 says every action is one child verb, while D10 calls a moved setter in process that resolves the cwd. (F1)
- D3 × D10 (lymcwd): broken. The setter calls `lymcwd.ResolveWorktree`, but D3 and its PATTERN-cwd-resolution constraint say the engine never imports `lymcwd`. (F1)
- D8 × D10 (locked setting path): broken. "D10's locked setting path" exists only for `beam.autonomy`, and D10's own tenting write is a plain child with no lock. (F2)
- D8 × D9 (throttle as a child verb in the prime): held.
- D1 × D9 (re-exec or idle exit while a child verb runs): broken. (F3)
- D1 × D2 (re-exec keeps token, cookie stays valid; a new token makes old tabs 401 and D1's script marks them): held.
- D1 × D3 (handed hub paths after an idle exit and a fresh serve): unstated. (F7)
- D1 × D15 (`open --dev` against a running server that is not in dev mode): unstated. (F4)
- D4 × D15 (where layouts come from in dev mode): broken. (F4)
- D3 × D4 (handed paths and machine record both keyed by shortname in the URL): broken. (F5)
- D2 × D9 and D2 × D12 (refusal shown under the item, 409 with the fresh entry, versus htmx config only through the two named meta keys): broken. (F6)
- D2 × D4 (generated stylesheet per layout, so per hub): held.
- D2 × D14 (SVG presentation attributes, no `style` attribute): held.
- D9 × D11 (A1, A3 and A5 actions as children; an item leaves only when its record changes): held.
- D9 × D12 (who the write acts as: children drop the strand, the board server sets `boardengine.Config.StrandName = ""`): held, provided D12's "as the board server's writes do now" carries that over (`internal/boardcli/serveopen.go:111`).
- D10 × D11 (root `beam.autonomy` written, A1 judged at the run's beam level): held.
- D3 × D11, D3 × D14 (owner machine disables actions): held.
- D6 × D7 (Waiter and Holder carry tier and gate key for the median): held.
- D6 × D8 (another hub's farm holder left out or shown nameless): held.
- D12 × D16 (board server stays until part 3, runproc role kept): held.
- D12 × D1 (run-agent refusal of `lym board open` kept): held.
- D13 × D14 × D16 (renderer lands in part 2 and part 3 reuses it; `board.html` keeps its own script): held.
- D4 × D16 (shipped template per part, H1 links once Runs exists): held.
- D10 × Open risks (F2 note's tenting layer): held, with the risk recorded.
- Criteria:
  - The D8 criterion rests on F2's path, which does not exist.
  - The D1 criteria do not cover a child in flight across a re-exec (F3).
  - The D10 criterion needs the setter to take a `--why`, but it is fixed to reed's (F2).
  - Constraint PATTERN-cwd-resolution conflicts with D10 (F1).

**Findings**

**F1 — MEDIUM, design — `decision-record.md` D10 (line 187), with D9 (line 164) and D3 (line 84).**
The autonomy switch runs in process through the setter moved out of `beamcli`, which breaks D9's rule that every action is one child verb. That setter resolves its worktree with `lymcwd.ResolveWorktree(dir)`, so moving it as it stands puts a `lymcwd` call in the view's path. D3 and the PATTERN-cwd-resolution constraint forbid that. D10 neither excepts itself from D9 nor says the moved setter takes a told location.
Evidence: `internal/beamcli/autonomytoggle.go` `setAutonomy` (calls `lymcwd.ResolveWorktree`, then runs `config beam --set` as a child); `decision-record.md:164`, `:84`, `:260`.

**F2 — MEDIUM, design — `decision-record.md` D8 (line 156), with D10 (lines 187–191).**
D8 routes the farm switch's `beam.gate_host` writes "through D10's locked setting path". The only locked path D10 names is the autonomy setter, which is fixed to `beamsetting.AutonomyKey`. It reads back through `hubgeom.AutonomyWithRefusal` and writes the fixed `autonomySetWhy`, which names reed's bar. D10's other write, tenting, is a bare `lym config shuttle --layer default --set` child with no lock. So no locked path for `gate_host` exists, and the setter as it stands cannot carry the hub view's `--why` that the D10 criterion asserts.
Evidence: `internal/beamcli/autonomytoggle.go` (`autonomySetWhy`, `setting := beamsetting.AutonomyKey + ...`); `decision-record.md:156`, `:189–190`, `:303`, `:307`.

**F3 — MEDIUM, design — `decision-record.md` D1 (lines 47–49), with D9 (line 173).**
D1 re-execs the server on binary replacement and exits on idle. D9 runs each action as a child that the server waits on with a bound and whose refusal it shows under the item. The record does not say how either meets a child in flight:
- The new image keeps the child but loses the goroutine waiting on it, and PATTERN-child-processes requires `proc.ReapInheritedChildren` before the next child starts.
- The HTTP request waiting for the child dies, so the refusal is never shown, and the item stays with no word of the outcome.
- No ordering is stated between the child's wait bound and the idle exit's shutdown. Should the re-exec hold off while a child runs, as the dobby's `holdReexec` does?

Evidence: `internal/selfexec/doc.go` (the new image keeps children, not their waiting goroutines); PATTERN-child-processes "Reap children"; `internal/beamcli/dobbydeps.go:1055` `holdReexec`.

**F4 — MEDIUM, consistency — `decision-record.md` D15 (lines 233–235), with D4 (lines 99–101) and D1 (lines 40–45).**
D15 reads "the layouts" from the `--dev` directory. D4 reads each page's layouts from that hub's `view.layouts` config module on every request, so in dev mode it is unclear which wins and for which hub. D1's server is one per machine and single-instance, but D15 does not say what `lym view open --dev <dir>` does when a server without dev mode is already running. It could restart that server, refuse, or silently ignore the flag. D15 also does not say whether a re-exec keeps the flag.
Evidence: `decision-record.md:99–101`, `:233–235`, `:40–46`.

**F5 — MEDIUM, design — `decision-record.md` D3 (lines 81–82), with D4 (line 96).**
D3 takes hubs from two sources: the machine record and the paths `open` handed the server. Each is checked only against its own Bolt shortname record. D4 keys every URL by shortname alone. Nothing stops a handed hub from carrying a shortname the machine record maps to another path, and the hubregistry doc notes a shortname may be taken again. `/h/<shortname>` then names two hubs, and the record says neither which wins nor that a duplicate is refused.
Evidence: `internal/hubregistry/doc.go` (a shortname "resolves per machine and may be taken again"); `decision-record.md:81–82`, `:96`.

**F6 — MEDIUM, design — `decision-record.md` D2 (line 70), with D9 (line 173) and D12 (line 208).**
D9 shows a verb's refusal under its item, and D12 answers a stale write with 409 and the fresh entry beside the edit. By default htmx 2 does not swap a 4xx or 5xx answer into the page; its `responseHandling` config decides that. D2 sets htmx config only through the meta tag and names only `includeIndicatorStyles` and `allowEval`. The record does not say whether refusals answer 2xx or whether the meta tag also sets `responseHandling`, so the two decisions' displays do not work as written. This rests on the htmx 2 configuration reference (`responseHandling` defaults) from memory; I did not run a browser.
Evidence: `decision-record.md:70`, `:173`, `:208`.

**F7 — LOW, design — `decision-record.md` D1 (lines 43–48), with D3 (line 81).**
D1 keeps the state file's port, token and handed hub paths only across a re-exec. After an idle exit, today's board server pattern deletes the old state when a new serve starts. A hub reached only through `open` would then drop from the hub picker, `hubs` and `gate-runs` in every tab until `open` runs in it again. The record does not say whether a fresh serve carries the handed paths over.
Evidence: `internal/boardserve/run.go` `Run` (`os.Remove(opts.Paths.State)`); `decision-record.md:43–48`, `:81`.

**Tool calls**
1. `grep StrandNameEnv` in boardengine and `boardcli/serveopen.go` `spawnServer`: to see whether in-process board writes take a strand identity from the server's environment; my context had only the write paths.
2. `grep StrandName` in `boardengine` and `boardcli`: to find how `Config.StrandName` is set for the board server; this settled the D9 × D12 pair as held.

I created no throwaway repositories.
