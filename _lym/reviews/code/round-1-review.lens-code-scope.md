```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each diff change to the goal points of the decision record. The record has no `Added after Discussion` entries.

**Per change:**
1. `go.mod` and `go.sum` move tenter from v0.16.0 to v0.17.0. Traces to G1, the pin bump.
2. The `missinglayer.go` comment now cites v0.17.0's line. Traces to G1, which asks for every place that names the pinned version.
3. `restorebytes/measure.go` and `tenternetdoc_test.go` pass `""` to `NewEventWriter`. Forced by G1, since v0.17.0's signature takes the new argument.
4. The `cmd/lym/main_test.go` usage string gains `[--label &lt;text&gt;]`. Forced by G1: v0.17.0's `cli/command.go:233` usage changed.
5. `tenting/startlabel.go` (new file), plus `Confinement.Label` and `PaneStrand`, the `runArgs` label, `LineWithEnv` `labelWords`, and the package doc line. Traces to G2, labelling each start.
6. `paneline.go`: `cutTenterStart` reads past the label through `cutLabel`. Forced by G2, because `reviveLine` unwraps stored lines that now carry `--label`.
7. `shuttleengine/tenter.go`: `AgentConfinement` sets `Label`, and `reviveLine` and `checkTenterStart` set `PaneStrand`. Traces to G2.
   - Code run: `CodeRunConfinement` → `tentConfinement` → `AgentConfinement`. In a hub, the gate's root is the worktree root (`gatecli/run.go` `buildRoot`), so the label names the run's slug.
   - Launch: `checkTenterStart` → `launchInTenter`.
   - Revival: `reviveLine`.
8. `dobbyengine/tenterbudget.go` (`Label` field, `foreign`, the labelled alert line) and the `doc.go` bullets. Traces to G3.
9. `dobbyengine/seam_enforcement_test.go` adds `internal/tenting` to the import allowlist. Forced by 8, and it carries a `Loosened-Check:` trailer.
10. Commit `7d21f6dc` trims `doc.go`. Forced by 8: the file-length cap is 1000 lines, and the file is at 1000.
11. `docs/tenter-network.md` alert bullet. Forced by 5 and 8, whose old text the change makes stale.
12. Test edits in `shuttleengine/tenter_test.go`, `tenting/tenting_test.go`, `dobbyengine/tenterbudget_test.go` and `rig_test.go`. Forced by 5, 7 and 8.

Every change traces to a goal point or is forced by one that does. None is unrequested scope.

**Per decision:**
- **G1 (pin bump):** built by changes 1–4. The remaining `v0.16.0` mentions are historical records, not the pin: `docs/tenter-network.md:126` ("tenter v0.16.0's figure") and `docs/research/README.md:451` / `tent-grants-by-tool-query.md:9`.
- **G2 (label at each tented launch, revival and code run):** built by changes 5–7.
- **G3 (a prime alerts only on its own hub's starts, naming the run or strand):** built by changes 8–11, with one gap (F1 below).

**Findings:**
- **F1 — LOW, class `decision`, at `internal/dobbyengine/tenterbudget.go` (`foreign`, and the `alertTenterBudgets` doc line).**
  - Summary: G3 is built only in part. A budget event with no label is still sent by every hub's prime with the old "may be another hub's" wording, so a prime still alerts on other hubs' unlabelled starts.
  - Evidence: `foreign` returns `labelled &amp;&amp; hub != s.hub`, so an event with no label is never passed over (diff `tenterbudget.go` +182–186). The function's doc says "An event of a start that set no label is sent, since its hub cannot be told."
  - Why it needs a ruling: the goal's step 3 says "A prime dobby alerts only on its own hub's starts". The keep-alerting choice appears only in the change description's design decisions, as the writer's own call. The record has no `Added after Discussion` entry or ruling for it.
  - Fix: leave the code in place and defer to the run's parent, who rules whether alerting on unlabelled starts is accepted.

Tool calls:
1. `internal/gatecli/tenting.go` callers and `internal/tenting/hostgit.go`: to learn which root gate code runs pass to `CodeRunConfinement`, and whether host git children write the shared events file. The manifest did not cover either.
2. `resolveConfinement` callers in `internal/gatecli`: a further hop to find where the gate's root comes from.
3. `internal/gatecli/run.go:100-124`: to see where `root` is set before `resolveConfinement`.
4. An awk over `internal/gatecli/run.go:40-100`: to find the definition of `root`, which is `buildRoot`, the worktree root in a hub.

No throwaway repositories created.
