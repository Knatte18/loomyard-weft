```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the decision record.

**Decisions** (the decision record holds only a Goal and has no `Added after Discussion` entries):
- G1, "What was seen": a resume or relaunch replays the stored `cmd`/`resumeCmd` from `reed.json` outside every tent, so a tented agent can drop its own wrap.
- G2, "Idea": at every revival or relaunch, rebuild the tenter wrap from `shuttle.tenting` and the hub's `_tenter/`, and never trust a stored wrap. The alternative was to store the unwrapped line and wrap it at start.

**Changes → decision:**
- C1 `tenting.Unwrap`, `skipQuoted`, `cutQuoted`, `TestUnwrap`, the package doc line (`internal/tenting/tenting.go`, `tenting_test.go`) → G2. Removing a stored wrap before wrapping again needs it.
- C2 the `pattern/PATTERN-sole-parsers.md` entry → forced by C1. A new on-disk format parser joins that list.
- C3 `shuttleengine.RevivalWrap`, `revivalLine`, `TestRevivalLine`, the `shuttleengine/doc.go` paragraph → G2. It rebuilds the wrap from the switch and policy read at each revival.
- C4 `loadTentingConfig` split out of `CodeRunConfinement` → forced by C3, which shares the config read.
- C5 `tenterSeams.look` replaces `Runner.findTenter`, with the edits in `launchWithTenter` and `tentingrestart.go` → forced by C3, since `revivalLine` needs the tenter lookup without a `Runner`. One helper now serves both callers.
- C6 `reedengine.SetRevival` replaces `SetRevivalFilter`; `revivalCmd` now returns an error; `launchRevivedLocked` is new; `Resume` and the `AddStrandUnless` relaunch now call it; doc paragraph; `TestRevivalCmd` → G1 and G2. These are the two replay paths the goal names.
- C7 the three callers (`reedcli/cli.go`, `areacli/inside.go`, `battencli/wire.go`) install `SetRevival` with the wrap → G2. They are the only engines that reach `Resume` or the `IfAbsent` relaunch.

**Decision → changes:**
- G1: built by C6 and C7.
- G2: built by C1, C3, C6 and C7, with C2, C4 and C5 forced. It takes the first alternative, rebuilding at each revival.
- No change traces to nothing, and no decision is left unbuilt.

**Findings**

1. MEDIUM · decision · `internal/shuttleengine/tenter.go:314-335` (`revivalLine`). The diff wraps every revived line in tenter, including strands whose fresh launch ran outside tenter. The goal only asks for "rebuilds the tenter wrap", and does not decide whether such strands should be confined on revival.
   - Strands affected: lym-program strands (the status strand from `loomcli/sharedbootstrap.go:405-440`, the runs strand from `orchcli/runs.go:80-125`), plain shells, and any other line a fresh launch did not confine.
   - Why it lasts: once revived, the owners keep the strand rather than replace it, because `statuspane.StrandCurrent` (`internal/statuspane/build.go:81-82`) keeps any live strand whose GUID and build match the sidecar. A resume keeps the GUID, so these strands stay inside tenter until the lym build changes. That contradicts the change description's "until their owners replace them".
   - The same choice moves the end-of-session steps an opened session runs after the provider exits into tenter: the marker write and `lym reed remove --detach` (`internal/shuttleengine/open.go:61-66`). A fresh launch keeps those outside.
   - No ruling or `Added after Discussion` entry settles this trade-off.
   - Fix: leave the code in place and defer to the run's parent. The parent rules whether non-session strands may be confined on revival, which would need a source of the "tented" fact outside `reed.json`, or accepts the behaviour.

Tool calls: none; the inherited context held everything this lens needed. Throwaway repositories created: none.
