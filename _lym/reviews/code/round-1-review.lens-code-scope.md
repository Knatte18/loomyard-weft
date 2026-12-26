```yaml
lens: code-scope
outcome: reported
```

Task: trace the diff to the decisions, and the decisions to the diff (lens code-scope).

**Decisions** (G = goal point, A = `Added after Discussion` entry)

| Decision | Built by |
|---|---|
| G1 Levels, a level per program, start in automatic | Replaced by A1. Correctly none |
| G2 Earlier `cpus` and `slots` keep their meaning | C4: `GamingSettings` unchanged. C9 also keeps the earlier host report form |
| G3 A pick takes effect in seconds, on Windows and in Linux, also for runs already going | C5, C6 |
| G4 The keys work with an empty program list | C5: 5 s rounds and a `limits` flag that no longer needs a program |
| G5 Only the person at the window picks | C2: no keys under a strand. C3: the verb refuses a strand. C9: a host report changes no count |
| G6 The share read back from Windows and Linux, and the CPUs left to the rest | C6, C7 |
| G7 Says plainly when it differs or cannot be read | C7: `THIS DIFFERS`, `cannot be read` |
| G8 Why it is so | C7: `gamingLine` |
| G9 Threads in use, slots in use out of those offered | C7: `useLine`, `SliceMeter` |
| G10 The keys with their counts, the current one marked | C7: `keyLines` |
| G11 The view follows a change in seconds | C8 |
| G12 Hand checks on Windows stated | `_lym/landing/summary.md`, "To check by hand on a Windows farm machine" |
| A1 One remembered count; a/t/h/q and a typed count; stored; the verb sets it too | C1, C2, C3 |
| A2 lym picks by whole cache and whole core; the order can be set; no CPU model in the code | C1 (`pickCPUs`, `coresInOrder`), C3 (`--cpu-order`), C6 (cores and caches reported) |
| A3 Gaming mode only lowers; a pick wins until the program ends and is remembered; the window says so | C4, C7 |

**Changes**

| Change | Traces to |
|---|---|
| C1 `ShareSettings`, `pickCPUs`, `wholeThreads`, `Record.Share` | A1, A2 |
| C2 `farmkeys_*.go`, `farmshare.go`, `ShareKeys` | A1, G5 |
| C3 `--threads`, `--cpu-order`, `threads` and `cpu_order` in the output, `ThreadsNote` | A1, A2 |
| C4 `cpusInForce`, `GamingState.Overridden`, `Get-Playing` staying with one program | A3; the last serves "until that program ends" |
| C4b `policyOf` drops gaming mode's slot limit after a pick | None clearly: see finding 1 |
| C5 `gaming-follow`, `Start-Follower`, `Wait-Round`, the fixed 5 s round | G3, G4 |
| C6 `Read-Share`, `Update-Share`, `CpuPreference.Get` and `Machine`, `HostShare`, `host-cpus.json` | G6, A2 |
| C7 `ReadShareView`, `ShareLines`, `SliceMeter`; the old gaming line and `PeerStatus.Gaming` removed | G6 to G10, A3; the removal is forced, since `gamingLine` replaces the line |
| C8 `statuspane.Pane.Wake` and the file watch in `farmshare.go` | G11 |
| C9 `-report`, with the bare `lym farm gaming [<program>]` form kept | G6; keeping the old form is forced, since an earlier host script stays on Windows |
| C10 Script revision 9 and the fourth `lymscript` variable | Forced by C5 and C6 |
| C11 Docs, package docs, `PATTERN-peer-join`, `PATTERN-daemon-wakeups`, the `unboundedWaitFiles` row | Forced |
| C12 Tests and `farmkit/hostcpus.go` | Forced |

No change is wholly without a decision, and no decision is left unbuilt.

**Findings**

1. **LOW, scope, `lymnet/peerengine/policy.go:165`**
   - **Summary:** a thread count picked while a listed program runs also lifts gaming mode's run-slot limit, which no decision asks for.
   - **What the record says:** A3 says "A count picked in the window while a listed program runs is in force at once and wins until that program ends". That speaks of the count, not of the slots.
   - **Effect:** with `--cpus 16-31 --slots 1`, an operator who presses `q` during a game to hold the farm back further gets the full slot pool back. The farm then takes more runs at once while they play.
   - **Evidence:** `policyOf` copies `record.Gaming.Slots` only when `Overridden` is false (`policy.go:163-168`). `docs/gate-farm.md` documents it as "with all the farm's slots". `internal/peercli/cli_test.go` pins it in the row `--threads 0` with `game.exe` running, which wants 4 slots. The change description lists it as the writer's own design decision.
   - **Note for the judge:** A3 also calls gaming mode's setting "its one limit", which can be read as CPUs and slots together. That reading would license the change, so I rate it LOW.

Tool calls: none. Throwaway repositories: none.
