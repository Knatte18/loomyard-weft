```yaml
lens: existing-paths
outcome: reported
```

Task: existing-paths lens over D2, D3, D7, D8 and D9 of the hubforge-pair-templates decision record.

**Paths traced, per decision**

- **D2 template build.** `buildTemplateIn` → `requireBoardAtUpstreamTip` reads `refs/heads/<branch>` (`internal/hubforge/template.go:252`). D2 changes it to follow the board's upstream, and the two-origin path is unchanged. **Survives.**
- **D2 copy.** `copyTemplate` → `commitRelocatedBinding` amends, then runs `push --force origin HEAD` (`template.go:478-479`). D2 redirects it to the board's upstream, and the Constraint pins why. **Survives.**
- **D2 refusals.** `CopyHub` and `SharedHub` go through `shapeRegistration`'s name lookup (`template.go:95-103`). A one-repository mark in the name is refused as outside `Shapes`. **Survives.**
- **D2 copy plumbing.** `hubAt` rebases `CodeBare` and `RecordsBare` separately (`template.go:533-534`). On a one-repository template both name the one origin, so the rebased values stay equal. **Survives.**
- **D2 packing and checks.** `packRepositories`, `gitDirsUnder`, `fingerprint` and `relocateHub` work on a root that holds one origin in place of two bares. **Survives.**
- **D2 origin source.** `NewOneRepoHub` takes its origin from `CopyCodeBare(tb, …)` and then `tb.TempDir()` (`internal/hubforge/hub.go:316-334`). A build TB refuses `TempDir`. D2 has the build copy the code bare into the template root instead, not call `NewOneRepoHub`. **Survives as stated.**
- **D3 with D2.** `CloneSecond` on a copy of a one-repository template passes `h.CodeBare` and `h.RecordsBare`, which are equal on such a copy. So it makes a one-URL clone of the copy's origin after the copy's fold (`hub.go:341-350`, `cloneHub`'s `weftBare != warpBare` test). **Survives** for the one-repository row of `internal/fabricengine/broadsquash_test.go:39`.
- **D8 helper inside a build.** A build function calls `addBroadPairWith` → `hubforge.AddPairWith` plus `lymcwd.ResolveWorktree` (`internal/fabricengine/broadrig_test.go:122-130`). Neither reaches a refused TB call. The resolve cache holds template paths only, and a copy never reads them. **Survives.**
- **D8 count read.** `RequireFixtureBuilderCap` counts call sites into hubforge and gitkit in the package's test files. It prints the total only when the total exceeds the cap (`internal/testkit/scankit/buildercalls.go:65-99`), so a run with the cap at 1 prints it. **Survives.**
- **D7 no-carry.** `--no-carry` sets `RunsLive` (`internal/gatecore/run.go:60-61`), so every run of the call starts its tests and no carried or partly-carried record supplies the cost. **Survives.**
- **D7 cost read.** `package_costs.latest` is the newest record per package and tier across every record the report reads. Nothing filters by slug or tree, and `measured` is that record's `Start` (`internal/gatecli/report.go:311-314`). **Breaks:** finding 1.
- **D7 host.** `latest` carries the host each record ran on, and the D7 command takes `--host` from `beam.gate_host`. **Breaks:** finding 2.
- **D9.** `researchOutcomeDisagreement` (`cmd/lym/researchpreamble_test.go:203-209`) passes an acted-on study whose index outcome opens with "acted-on", because `researchStatusWords` leaves it out. It passes each `open;` outcome that parts 1 to 3 write. **Survives.**

**Findings**

1. **MEDIUM, design, `_lym/discussion/decision-record.md#D7`.**
   D7 reads each figure as the `latest` entry of `lym gate report`'s `package_costs` right after the run. `latest` is the newest record of that package and tier across every slug and worktree whose gate records the report reads. Another run of the same package, from any worktree of the hub, that starts after the part's run replaces it.
   The `measured` time then shows only that some run executed, not that the part's own call did. The figure can come from another tree, and D7 names neither `lym gate report --slug <the part's slug>` nor a check of `measured` against the call's own start.
   Evidence: `internal/gatecli/report.go:311-314`. The `lym gate report --help` text says report reads the board's gate run directory inside a hub and that `--slug` keeps one slug's records.
   Fix: read each figure with `lym gate report --slug <the part's slug>`, and have the criterion state the call's start beside the `measured` time it matches.

2. **MEDIUM, design, `_lym/discussion/decision-record.md#D7`.**
   D7's command `lym gate test --tier 2 --no-carry <the part's packages>` names no `--host`, so each run goes where `beam.gate_host` sends it: auto, farm or farm-first. The before and after runs can land on different machines, whose `latest` records carry different hosts. Then the two runs differ by more than the part's own change, against D7's "differ only by the part's own change".
   The study's method pinned `--host local` (`docs/research/test-git-call-sources.md`, Method), and D7 claims to run "as the study's method ran".
   Evidence: `lym gate test --help` (`--host`, in place of `beam.gate_host`); the host field in each `package_costs.latest` entry.
   Fix: add `--host local` to D7's command and to both D7 criteria, and have the criterion state each run's `host`.

Throwaway repositories created: none.

Tool calls:
1. `internal/hubforge/hub.go` `CloneSecond`, `cloneHub`: whether a second clone works on a one-repository copy; the context had no `CloneSecond` body.
2. `internal/gatecli/report.go:280-320` and `internal/testkit/scankit/buildercalls.go`: how `latest` is chosen and how the builder cap counts and prints; the context had only grep hits.
3. `internal/hubforge/hub.go:290-335` `NewOneRepoHub` and `internal/fabricengine/broadrig_test.go:113-175` `addBroadPairWith`: whether D2's build and D8's widened helper reach a refused TB call; the context lacked both bodies.
4. Grep of `ReusedFrom` and no-carry in gatecli: whether `--no-carry` stops partial reuse; the context had only the pass-entry rule.
5. `internal/gatecore/run.go` `RunsLive`, and where partial reuse is set: to confirm that a no-carry call runs every test live.
