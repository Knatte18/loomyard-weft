```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens, tracing each change in the diff to the board entry's goal points and the one added entry.

**Changes, each with the decision it traces to**

| # | Change | Traces to |
|---|---|---|
| C1 | `farmSharedDir.fill`, `linkInstalledGo`, `farmToolchains` using it, and the new imports (`farmrun_integration_linux_test.go:81-116`) | G1 |
| C2 | `farmRig.ownToolchains`, the new `sharedFarmFlags` parameter, its use in `startServer`, and its setting in `TestFarmWorktreeFlowsOnOneLiveFarm` | G2 |
| C3 | The extra argument at the `sharedFarmFlags` call in `farm_integration_linux_test.go:88` | forced by C2 |
| C4 | Reworded comments on `path`, `farmToolchains`, `sharedFarmFlags` and `startServer`, and the removed "paid once" comment in `TestFarmLeaseFlowsOnOneLiveFarm` | forced by C1 and C2, which made them stale |
| C5 | `w.exits.Wait()` and its comment in `TestUntilStop_EnvelopeCurrency` (`loopwait_test.go:352-353`) | G5 |
| C6 | The outcome in the study's preamble and in its `docs/research/README.md` entry | forced by C1 and C5 through `PATTERN-research-preamble` |

**Decisions, each with the changes that build it**

| Decision | Built by |
|---|---|
| G1: a toolchain directory filled before the first farm starts, with real files and no stand-in | C1. The fill runs inside `path`, before any server gets the flag, and links the real installed Go. |
| G2: one test still sends a toolchain for real | C2. Without the flag, the server uses `<test root>/toolchains` (`lymnet/farmserve/modes.go:482`), which starts empty. |
| G3: the 12 units and the one-second policy reread stay as they are | Held: the diff touches neither `heavytree_test.go` nor `lymnet`. |
| G4: the change description gives the `internal/gatecli` times before and after | `_lym/landing/summary.md`, outside the diff: 27.6 s before, 44.5 s and 24.4 s after. |
| G5: confirm the race, then wait for the loop's end with no fixed sleep | C5. `loop.go:430-434` writes the envelope and then removes the pid file. |
| G6: fix the loop if the loop itself is wrong | No change needed: its condition is not met. The summary says the loop is right and gives the reason. |
| A1 (added entry): one repeat of the after call, both after figures, what shared the farm, and a saving claimed only if the repeat ran alone and is faster | `_lym/landing/summary.md`, outside the diff. It gives all of these, and the repeat ran alone and was faster. |

**Findings**

None. Every change traces to a decision or is forced by one that does, and no decision is left unbuilt.

**Tool calls**

None. No throwaway repository was created.
