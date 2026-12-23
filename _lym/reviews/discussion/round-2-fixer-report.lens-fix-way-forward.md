```yaml
lens: fix-way-forward
outcome: reported
```

Task: check that each way forward the fix introduced can be reached from the state it names and makes progress.

**Checked, and they hold**
- D15, "end that `lym farm peer-service` process and run `lym machine start`": `startPeerService` in `internal/machinecli/farmserver.go` starts it anew when the record holds a start.
- D15, the own-user server's first process restarts the service before it enters its namespaces. `lymnet/farmserve/modesownuser.go` replaces that first process with the installed `lym` after an install, so the new code does run there.
- D3, D4 acceptance: a relay between the two test services can produce both added cases.
- D7, a refused release: a newer release and `lym peer start` both still lead on.

**Findings**

1. **MEDIUM. D15: "A machine that starts neither after such an install keeps today's peer service until its next gate call, `lym peer join` or boot."**
   - Summary: "its next gate call" is too wide, since not every gate call starts a listener.
   - Evidence: the listener's start refuses inside a tent (`internal/gatecli/pair.go`, `startFarmListener`, through `hubgeom.RefuseHubDaemonInTent`). A hub with `gate.farm.enabled` false has no use for a listener either. A gate call that finds a live listener of the new build starts none (the doc of `startFarmListener`: "It starts none when one is live").
   - Effect: on such a machine the named step can pass without the restart, and gate runs stay stopped. A sentence that says "the next start of its farm listener", with `lym peer join` as the sure step, holds.

2. **LOW. D7: "A release is kept only when … the farm user's server has reported running that release … Otherwise the earlier copy stays."**
   - Summary: the new condition adds a state with no kept copy after the first upgrade, and no bullet covers it.
   - Evidence: suppose the first new-build release never reports running, and a second release is then installed and fails. No earlier copy exists. The next bullet has the peer service put in "none but the kept copy". The bullet for a farm with nothing to go back to, where nothing is recorded as refused, opens with "At the first upgrade" and does not cover this later install.
   - Effect: the reader cannot tell which of the two behaviors applies. Extending the "nothing to go back to" case to any farm with no kept copy settles it.

**Tool calls**
- One read of `internal/gatecli/farmchoice.go`, `internal/gatecli/pair.go` and `internal/hubgeom/hubdaemontent.go`, to learn when a gate call starts a farm listener. My context held only grep hits of it.

I created no throwaway repository.
