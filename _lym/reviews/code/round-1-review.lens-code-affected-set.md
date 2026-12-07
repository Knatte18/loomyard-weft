```yaml
lens: code-affected-set
outcome: reported
```

Task: review the diff's affected set (callers, docs, rules and the comments the change makes stale) under the code-affected-set lens.

**Affected set, per change**
- **`activityStamp.atWork` and `atWorkRuns`:** written in `runNotice` and read only in `readRunningStalls`. Both run on probe ticks only (`loop.go:865-866`). This part is covered.
- **`AgentRun.SessionState` now decides something:** its doc comment is updated at `runnotice.go:59`. Two neighbouring comments still say no decision reads it: `logSessionStatesAtNotice` (`runnotice.go:402`) and `readSessionStatesByStrand` with its Warn message (`internal/battencli/wire.go:797,801`). These are not covered; see findings 1 and 2.
- **When the row-overrun stall opens:**
  - Covered: the package doc (`doc.go`), the `stallKindOverrun` comment and the `readRunningStalls` doc.
  - Checked, still true: the other overrun mentions in `knockoff.go` (lines 7, 9, 179, 226, 229, 239, 242, 605, 710), `state.go:65` and `battencli/dobbynotice.go:136`.
  - No spec, stencil or Markdown doc describes the overrun stall. The only matches are two `docs/research` reports about other topics.
  - Not covered: the chase line's way forward, `overrunWayForward` at `knockoff.go:74`; see finding 3.
- **New `shuttleengine` import in dobbyengine:** it uses only the provider-neutral `SessionBusy` constant. That is no `PATTERN-shuttle-provider-seam` breach, and dobbyengine is not a leaf package. Covered.
- **PATTERN declared changes:** the directive declares none. Nothing to check.
- **Commits:** no `Pattern-Departure:` or `Loosened-Check:` trailer is present. `Root-Cause:` is on `f00287b6d`. Nothing in scope for this lens.

**Findings**

1. **LOW, consistency.** `internal/battencli/wire.go:797` (and the Warn text at `:801`): `readSessionStatesByStrand`'s doc still says "The states are only logged beside run notices, so a failed read is logged at Warn once and yields none". The Warn message still says "the notice logs carry none". A busy state now holds the row-overrun stall off. A failed read now quietly makes every agent read as not at work, so the comment's reason for yielding none is false and the message misstates the effect. Evidence: `wire.go:797-801`, `runnotice.go:376`, `runstall.go:190`.
2. **LOW, consistency.** `internal/dobbyengine/runnotice.go:402`: `logSessionStatesAtNotice` still says "It is shadow logging: no notice, stamp or finding depends on the state fields". The activity stamp's `atWork` now depends on `SessionState` (`runnotice.go:376`). The comment is false as it stands.
3. **NIT, consistency.** `internal/dobbyengine/knockoff.go:74`: `overrunWayForward` reads "nudge the one at work through creel". After this change an overrun stall opens only when no agent is mid-turn and no wait is live (`runstall.go:190`). The way forward still points the chaser at an agent "at work", a run state the stall now rules out.

Tool calls:
1. grep for the overrun stall and stale session-state claims across the repo. My context lacked the readers outside the files I had read.
2. grep for "overrun" in `state.go`, `piecer.go`, `dobbynotice.go`, `knockoff.go` and the specs. This checked each remaining description of the stall.
3. grep of Markdown and stencils for "overrun". This ruled out prose docs and stencils that describe the stall.

No throwaway repositories were created.
