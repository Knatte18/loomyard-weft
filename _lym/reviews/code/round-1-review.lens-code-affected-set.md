```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes require outside the lines it touches.

**Per change, the set found:**

- **Change 1: new `creel` branch in `hubWriteRefusal`.** It drops the `creel.sandbox_hubs` way forward when a creel write is refused and the session is not sandbox-permitted (`internal/configcli/hubwide.go:86-88`).
  - Caller `internal/configcli/configcli.go:889` (`sandboxhub.RunMayWrite`): the signature is unchanged, so it is covered.
  - Other guard paths that pass a module name are covered. `lym config preset` asks the guard per module. Reconcile passes an empty module, so the new branch is never reached for it (7506da0d2 design notes, `hubwide.go:73-74`).
  - Tests that assert the refusal text:
    - `configcli_test.go:1643-1649` asserts `creel.sandbox_hubs` for a `loom` write. That is the non-creel branch, unchanged and still correct.
    - `configcli_test.go:1656-1664` is the new row for the creel branch.
    - `configcli_test.go:1666-1673` covers the permitted-creel branch, which is unchanged.
    - No test in another package asserts this text. `boardengine` tests name the key, not this message.
  - The doc comment on `hubWriteRefusal` (`hubwide.go:65-78`) gains a line for the new branch. Covered.
  - `PATTERN-refusal-way-forward` binds only webster, shed and loom, not configcli (`pattern/PATTERN-refusal-way-forward.md:3`). The new message still ends with a `way forward:` clause and names no denied step. Covered.
  - `PATTERN-config-key-names`: the new message names no config key. Covered.
- **Change 2: `docs/overview.md:427`, the `internal/sandboxhub/` row**, now names the creel exception. Other places that describe the permit:
  - `docs/overview.md:1163-1165`, which states the exception.
  - `internal/configcli/doc.go:40-41`, which states it.
  - `internal/sandboxhub/sandboxhub.go:4`, the package doc, which states it.
  - `plugins/ly/skills/board/SKILL.md:152-154`, which states it.
  - Stencils that state it:
    - `contracts/stencils/loom/loom-template-discussion.md:123-127`
    - `contracts/stencils/loom/loom-template-plan.md:56-59`
    - `contracts/stencils/loom/loom-rubric-plan-review.md:82-87`
    - `contracts/stencils/loom/loom-rubric-discussion-review.md:78-82`
    - `contracts/stencils/burler/burler-review-format.md:58-61`
  - `loom-template-discussion.md:122` is about task creation, which the creel exception does not touch.
  - Commit 7506da0d2 named the overview row as the one stale place, and this diff fixes it. Covered.
- **Commit messages and departures:** the one commit, bb28e692, carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer. None is needed: the diff loosens no check, and it fixes a misleading message rather than a bug with a defect to name.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to check.
- **Stencil wording:** the diff changes no stencil, so this does not apply.

**Findings:** none.

**Tool calls:**
1. Grep for other readers of the refusal text, and read of `pattern/PATTERN-refusal-way-forward.md`: the manifest did not cover readers outside configcli or that pattern file.
2. Grep for tests, docs and stencils naming `creel.sandbox_hubs`: the manifest did not cover stencils or tests in other packages.
3. Read of the stencil passages that grep named: needed to check whether each states the creel exception.
4. Read of `loom-rubric-plan-review.md:86-88`, and `git show --stat 7506da0d2`: to finish one stencil passage, and to get the list of places the earlier change updated.

I created no throwaway repositories.
