```yaml
lens: fix-proposal
outcome: reported
```

Lens fix-proposal: I challenged each reviewer proposal the fixer carried out (F1, F2, F4, F5, F6, F8, F9, plus the parts of F3 and F7 taken from their proposals).

Findings:

1. **MEDIUM.** D7's new sentence says the detached driver `loom resume` starts gets no `LYM_STRAND_NAME`, because `spawnDetachedDrive` in `internal/loomcli/drivewiring.go` sets its command's environment to its own minus that variable. This comes from F3's proposal.
   - **Summary:** the change is unconditional. It changes the driver of every `loom resume` on every hub, including the run's own orch resuming its own run. The record presents it as a sandbox-only measure and never says that.
   - **Case:** when an orch runs `lym loom resume &lt;slug&gt;` in its own hub today, the detached driver inherits the orch's strand name. `spawnDetachedDrive` is the only spawn path (`internal/loomcli/cli.go:236`). The driver then reads that name in two places:
     - `hubevents` stamps it on events (`internal/hubevents/event.go:139`).
     - `CodeRunConfinement` resolves the account for code the driver runs, such as gate tiers, by that strand's name (`internal/shuttleengine/tenter.go:79`). Its doc says code started from a session runs on that session's account, and code started outside every session takes a fresh launch's account.
   - **Effect:** after the change, every hub's resumed driver stamps no strand on its events and runs its code on a fresh launch's account instead of the resuming session's. Neither the Scope bullet nor D7 states this change outside the sandbox path.
   - **Way out:** either state the hub-wide effect and why it is harmless (a driver the operator's shell starts already runs without the variable), or strip the variable only for a child the broker started.

No other proposal broke under a case I built:
- **F2:** a slug is the worktree's directory name under the hub (`fabricengine.WorktreePath` joins `HubPath` and the slug), and `fabriclayout.WorktreeEntry` carries `Path`, so a plain-name check against the fabric's listing can be built. `sandboxhub` already imports `fabricengine`, so there is no import cycle.
- **F4:** I found no row whose positional order is broken by `--`.
- **F5:** `shuttle.tenting` is a Confinement key, not a Guard key, so D5's way forward still holds.

Tool calls beyond my context:
- I checked whether `fabricengine` and its neighbours import `sandboxhub`, read `sandboxhub`'s imports, and grepped the driver-side readers of `StrandNameEnv`. My context lacked the import graph and the readers.
- I read `parkwait.go`'s `KeepWarm` use and `KeepWarm`'s signature, to see whether the driver or the calling verb reads the strand name. My context lacked that code.
- I read `fabricengine.WorktreePath` and `fabriclayout.WorktreeEntry`, to check how a slug maps to a listed worktree. My context lacked their definitions.

I created no throwaway repository.
