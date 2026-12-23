```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals the fix carried out (fix-proposal lens).

1. **MEDIUM. D15, "So the start of a farm listener and the start of an own-user farm server, each by the new build, also restart a peer service that has recorded no build."**
   - **Summary:** the proposal does not require the new build to be the installed `lym`, so a dev build restarts the production peer service at each start, to no effect.
   - **Case:**
     - The machine runs an installed `lym` and peer service of today's build. A dev build of the new code runs a gate call there, as when this design is being built.
     - That call starts the hub's listener as its own binary: `startFarmListenerUnderStartLock` in `internal/gatecli/pair.go` runs `selfexec.LymBinary()`, not the installed `lym`.
     - The start finds a peer service with no recorded build and restarts it.
     - The unit runs the installed `lym` (`PeerServiceUnit`, `lymnet/farmserve/units.go:85`), so today's build comes back and still records no build.
     - Every later listener start by that dev build repeats this and cuts the open links each time.
   - **What it breaks:** the restart serves only when the installed `lym` is the new build, which D7 already has as its condition ("when the installed `lym` is another build than the one it runs"). It also sits badly with the Constraint that the run that builds the design changes no peer setting on a real machine.
   - **What the text lacks:** a condition that the starting `lym` is the installed production one. `lym peer join` run from a dev build has the same gap, in text that predates this fix.

F1's signed exchange and F3's keep rule: no finding.
- **F1:** I tried a first contact, a dropped learned key, a forgotten or blocked peer, a rename, a proxy-hidden caller and a session opened over SSH.
- **F3:** I tried two installs in a row, a failed release gate followed by a new deploy, and an install after a swap back.

Tool calls:
- Read `startFarmListener` in `internal/gatecli/pair.go`, with the uses of the build channel. My context showed that `lym` starts the listener, but not which binary it runs.

No throwaway repository was created.
