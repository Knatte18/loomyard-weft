```yaml
lens: code-affected-set
outcome: reported
```

Task: review what the diff forces outside its own lines (lens code-affected-set).

**List: per change, the affected set, covered or not**

1. **`push` row and `SwitchDenyPush`**
   - Covered:
     - the install and announce maps of both engines
     - both `Prepare` paths
     - `docs/overview.md:922`, `claudeengine/doc.go`, `shellguard/doc.go`
     - the count, notice and manifest tests
     - `guards_test.go` and `prepare_test.go` of the Codex engine
   - The Codex `manifest_test.go` has no `AllowPush` row. The exemption is pinned there by `guards_test.go` (`PushAllowed`) and `prepare_test.go` (`PushExemption`), so this is no gap.
2. **`publish` row narrowed to `gh`**
   - Covered: the steer, the pattern comment, `spec.go`, `doc.go`, the row's own comment, and the rows moved in `rows_integration_test.go`.
   - The two production specs with `DenyPublish` (`landingshed/prsession.go:166`, `samplerengine/spec.go:94`) do not set `AllowPush`, so they get the push row as well.
   - `landing-template-pr-review.md:48` ("your settings deny them too") stays true.
3. **`gitSubcommandIn` extracted**
   - Covered: the amend and LLM-credit rows still go through `gitCommitCommandIn`, which yields the same pattern text as before.
4. **`buildSettings` and `buildDenyNotice` signatures**
   - Covered: all callers the diff shows are updated.
5. **`Spec.AllowPush`**
   - Covered: `orchSpec` serves both the fresh orch launch and the resume (`start.go:894`, `:911`). The relaunch paths copy `run.spec`.
   - Not covered: the user-facing text of `lym shuttle run` (F2).
6. **Denied form `git push` in the recovery scan**
   - Covered: `PATTERN-refusal-way-forward.md` and the scan's self-check. The remaining mentions in stencils and specs are prohibitions.
   - The unbound fabric refusals still offer `git push`. One of them now reaches the driver (F1).
   - The other offers found (`failedpush.go:73`, `:151`, `:167`, `parentseams.go:212`, `readoptstop.go:198`, `role-beams.md:184`) read as orch or operator steps. I did not trace every reader.
7. **Both `edit-directive.md` files**
   - Covered: `editdirective/doc.go`, `landing-template-ahead-align.md` and `landing-template-fixer.md`, which referred to the old permission.
   - The orch stencil does not render the directive, so the orch is not told "never push".
   - The other roles' stencils already say never to push, or say nothing about it.
8. **Fork boilerplate (cluster fan and fix self-check)**
   - Covered: both copies say the same.
   - The fork audit in `internal/burlerengine/cluster.go`, its doc and its tests still admit a push between created repositories. That describes the audit correctly and contradicts nothing, because the guard now refuses first.
9. **Driver guide and the stranded-branch exception**
   - Covered: `PATTERN-fabric-boundary.md` now says local only. The driver role passes `roleguard.go`, so it may run `cleanup --apply`.
   - Not covered: the text the named verb prints (F1).
10. **Declared PATTERN changes and commit messages**
    - The directive declares no PATTERN changes, and no commit carries a `Pattern-Departure:` trailer. The background edits match the code.

**Findings**

- **F1. LOW, consistency, `internal/fabricengine/destroy.go:683`**
  - Summary: the driver guide now sends the driver to `lym fabric cleanup --remote`, whose report can tell it to run a command its guard refuses.
  - For a branch with unlanded commits, the kept reason ends "if the work is disposable, delete it by hand with: git push … --delete …".
  - That text reaches the report through `unlandedReason` and `Unlanded`, then `remoteWarpKeptReason`.
  - The guide says to escalate in that case, so the driver holds two conflicting instructions. The scan does not see it, since it covers only the weaver, shed and loom modules.
  - Fix direction: have the guide say that a by-hand `git push` the report names is the operator's step and goes into the escalation. The scan admits `git push` in a stencil only directly after "never", so the guide must word it without the literal command.
  - Evidence: `destroy.go:683`, `cleanupremotewarp.go` (`unlandedReason`, `readUnlanded`), `remotewarp.go:96-117`, `shed-template-driver-guide.md:27-28`.

- **F2. NIT, consistency, `docs/overview.md:2866` and `internal/shuttlecli/run.go` (Long help)**
  - Summary: a session started with `lym shuttle run` may push raw, with no secret-file check, and neither the verb's help nor the overview says so.
  - In the text I read, the exemption is stated only in code comments and `pattern/PATTERN-fabric-boundary.md`.
  - Evidence: the Long text and spec literal in `run.go`, and the `lym shuttle run` lines found in `docs/overview.md`.

**Tool calls (4)**
1. Grep for descriptions of the changed guards and the stranded-branch exception, plus `claudeengine/doc.go:530-560`. My context lacked the full set of docs naming them.
2. Grep for agent-facing push wording in stencils, specs, orch roles and the overview. My context had only a partial list.
3. Grep of tests and fixtures naming push or publish, plus `tmuxrec/session.go`, `dobbypushsummary.go` and the readers of `PushStep`. My context lacked the asserting tests and those readers.
4. Grep for the stencils and Go files that render the edit directive. My context did not show whether the orch renders it.

I created no throwaway repository.
