```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change the diff makes, find what reads, asserts or describes it, and report anything the diff leaves wrong.

**Affected set, per change**

- **`hubWriteRefusal` gains a third parameter (`internal/configcli/hubwide.go:72`).** Covered.
  - Every caller was updated: `configcli.go:888`, `configcli_test.go:1638`, `:1648` and `:1892`.
  - `preset.go:60`, `reconcile.go:52` and `runMenu` reach it through `realHubWriteGuard`.
- **The refusal message now names `creel.sandbox_hubs`.** Covered.
  - The test asserts it (`configcli_test.go`, the `assertJSONErrContains` call).
  - The key is rendered through `creelconfig.KeyName`, which meets PATTERN-config-key-names.
  - `driftengine/steprun.go:371` describes an own-hub write, so it is still correct.
- **`checkTaskCreation` signature and the new `Config.SandboxOwnerRun`.** Covered.
  - The only caller is `board.go:261`.
  - The other places that build a board config (`retrocli/cli.go:258`, `beamcli/dobbyautonomy.go:174`) open their own hub's board, where the sandbox rule never permits, so leaving the field nil there is correct.
- **New key `creel.sandbox_hubs`.**
  - Covered: template, `Categories` entry (guard, which fits PATTERN-config-layers' "hollows a guard"), creelconfig `doc.go`, and `TestLoadConfig`.
  - Not covered: the `internal/creelconfig/` row of the overview's module map (finding 3).
- **New package `internal/sandboxhub`.**
  - Covered: `docs/overview.md:1157` prose.
  - Not covered: the overview's module map, which lists the packages one row each, has no row for it (finding 3).
- **New behaviour: a run of the owning hub may write a sandbox hub's hub-wide config and create tasks on its board.** These texts still state the old blanket refusal:
  - Not covered: `internal/boardengine/outsidesteps.go` (the steps warning and its patterns), `internal/boardengine/doc.go:515`, `plugins/ly/skills/board/SKILL.md:149-152` and `internal/boardcli/doc.go:53-55` (finding 1).
  - Not covered: the loom stencils' hub-wide-config rule and `burler-review-format.md:58` (finding 2).
  - Covered: `internal/configcli/doc.go:40`, `internal/boardcli/doc.go:51` and `internal/boardengine/doc.go:371`.
- **Commit messages and departures.**
  - Neither commit carries a `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer.
  - None is needed: the change is a feature, not a bug fix, and the fixture change in e26eb565c loosens no assertion.
  - The directive declares no PATTERN changes, so nothing is owed there.

**Findings**

1. **MEDIUM, consistency.** The steps warning and the docs beside it still say a run's session is refused hub-wide config writes and task creation on another hub, and tell the reader to move those steps to the operator or the orch.
   - Location: `internal/boardengine/outsidesteps.go:1-3, 47-77`.
   - The same claim sits in `internal/boardengine/doc.go:515-520`, `plugins/ly/skills/board/SKILL.md:149-152` and `internal/boardcli/doc.go:53-55`.
   - After this diff, a run of the owning hub passes both guards on a listed sandbox hub.
   - `otherHubPattern` (`outsidesteps.go:16`) even matches the word "sandbox hub". A task asking a loomyard run to configure `lyt` is therefore warned to hand the step to the orch, which is exactly what the Goal removes.
   - The change description lists the warning as deliberately left as it was, but these are the same two steps the diff lifts.
   - The text needs the sandbox exception.
2. **MEDIUM, consistency.** The loom stencils still state without exception that a task session's write to a hub-wide config module is refused. They steer decisions and plans to hand such writes to the orch or the operator, and the review rubrics flag a run that makes one.
   - `contracts/stencils/loom/loom-template-discussion.md:123-125`
   - `contracts/stencils/loom/loom-template-plan.md:57`
   - `contracts/stencils/loom/loom-rubric-discussion-review.md:77-78`
   - `contracts/stencils/loom/loom-rubric-plan-review.md:82-84`
   - `contracts/stencils/burler/burler-review-format.md:58`
   - For a write to a sandbox hub the owning hub lists, this now contradicts the code and would block the run the Goal asks for. The rule should be limited to the run's own hub, or name the sandbox exception.
3. **LOW, consistency.** `docs/overview.md`'s module map (the tree around lines 380-460) is missing two things:
   - It has no row for the new `internal/sandboxhub`, while every neighbouring package has one.
   - The `internal/creelconfig/` row still describes `creel.yaml` as only the trusted-hub list and the Slack byte budget, with no mention of `creel.sandbox_hubs`.

Tool calls:
1. grep for the callers of `hubWriteRefusal` and `checkTaskCreation`, the other places that build a board config with a strand name, and text quoting the old refusal. My context held only the non-test callers.
2. grep of `contracts/`, `plugins/` and the docs for creel keys and the old-rule prose. The stencils and contracts were not in the manifest.
3. Read of the overview's module-map span. I needed to check whether the map lists every package, which the manifest did not settle.
4. Read of the `driftengine` message, `retrocli`'s `openBoard`, `beamcli`'s `moduleBoard` and the stencil lines. I needed their exact text to judge them as members of the affected set.

I created no throwaway repository.
