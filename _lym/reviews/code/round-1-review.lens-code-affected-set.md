```yaml
lens: code-affected-set
outcome: reported
```

Task: lens code-affected-set, covering what the diff forces outside the lines it touches.

**Affected set, per change**

1. **`processLiveness` reads a foreign-namespace entry as unproven**
   - Interface contract, `sessionsignal.go:111-113` ("every doubt reads unproven"): covered, and the diff now matches it.
   - `readSessionFacts` and `SessionFold.settle`: covered. Unproven settles nothing, so the derived turn state stands.
   - `judgeReadiness`, the send path and `conditionedsend`: covered. A confined idle session is no longer held as "process is gone".
   - `wait.go` `sessionGone`: covered.
     - The dead proof needs an earlier alive reading, which a confined session never had from outside, so that proof is unchanged.
     - The session-end proof needs only "not alive", so it still fires.
   - `waitshadow.go`: covered. It only logs. A confined run being waited on no longer warns `running` against `dead`. A died confined run whose newest signal is no session end can now warn `died` against its turn state, and no decision follows from that.
   - `hibernateengine` `settledSession`, `seatengine` `outstanding`, `viewcli` `askingSessions`: covered. Each now sees the turn state instead of a false dead.
   - Tender status and revive: covered. Both render or match the folded state.
   - `codexengine` prober: unaffected, since it always reads unproven.
   - Existing `TestProcessLiveness` rows have no `pidDomain`, so they keep their meaning. Covered.
   - Package doc, `claudeengine/doc.go:499-505`: covered for the prober.
2. **`registryEntry` gains `PIDDomain`**
   - `processLiveness`: covered.
   - `checkResumable`, `sessionHolder`, `registryHoldsLiveEntry`, all through `liveHolder`: not covered, see finding 1.
   - Holder and resume docs, `claudeengine/doc.go:492-497`: not covered, see finding 1.
   - Callers of `registryHoldsLiveEntry` (`sessionProjectDir`, used by usage, audit, background, remote control and session name): a foreign entry falls through to the worktree's resolved directory, then the newest transcript. This is existing behaviour the diff does not change.
   - Fixtures without the field: covered, since an empty value reads as before.
3. **New `proc.PIDNamespace`**
   - Both platform files define it, `proc/doc.go` describes it, and its one production caller is the prober. Covered.
4. **Rule documents and stencils**
   - The directive declares no PATTERN changes.
   - No stencil or `pattern/` text I found describes registry liveness. `PATTERN-shuttle-provider-seam` holds, since the format stays inside `claudeengine`.
   - `docs/research/loom/lym-state-map-2026-11-15.md:191` is a dated study, so it is not stale by this change.
5. **Commit message and trailers**
   - `Root-Cause:` names the defect the diff removes. There is no departure or loosened check to declare. Covered.

**Findings**

1. **MEDIUM, design, `internal/shuttleengine/claudeengine/resume.go:327` (`liveHolder`)**
   - **Summary:** The other readers of the same entry still look a foreign pid up in the reader's namespace. They report "no live holder" for a confined session that is alive, with no warning and no error.
   - **Evidence:**
     - `resume.go:328` returns not held when `alive(entry.PID)` fails, and `resume.go:270-273` and `:315` pass that on silently.
     - `relaunch.go:40-46` and `:63` rely on the holder, the error or the warning so that "a writer still working in a pane reed lost is never run twice".
     - `stepstop.go:187-188` relies on the same answer to list a run as held.
     - `resume.go:326` states the intent: "so two processes never drive one session".
     - `doc.go:492-497` describes the resume check and `SessionHolder` with no mention of this bound, while `doc.go:504` now says such a pid "means nothing to the reader".
   - **Weight:** The gap predates the diff, and the change description discloses it under `## Design decisions`. Its reason holds on this machine: the registries keep entries of confined sessions that have no running `claude` process, so refusing on every foreign entry would block valid resumes.
   - **Fix:** At least state the bound in `doc.go` beside the holder rule and in the `liveHolder` comment. A code fix needs a rule that tells a live foreign process from a leftover entry, such as matching `NSpid` and `procStart` in the host's `/proc`.

No other member of the set is left wrong.

**Tool calls (4)**
- Searched markdown, stencils, specs and package docs for the liveness and registry contract: the manifest held no docs beyond `claudeengine` and `proc`.
- Listed `internal/proc`, searched for other readers of the registry fields, and read `remotecontrol.go`: I needed the build variants and the `sessionProjectDir` callers.
- Read the `sessionProjectDir` caller in `background.go`, the orch registration in `orchcli/start.go`, and the `launchConfined` callers: each is one hop past the manifest.
- Read the rest of `waitshadow.go` and the session-state section of `shuttleengine/doc.go`: I needed what a state disagreement triggers.

I created no throwaway repository.
