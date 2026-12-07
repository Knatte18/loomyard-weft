```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: what the diff's changes force outside the lines it touches.

**Per change, the set found and whether it is covered**

1. **`arm` resolves `fmt` and `lint-comments` through `lymcwd.ResolveWithin`** (`internal/loomcli/arm.go:210-238`)
   - Caller `resolvePersistentPreRun` (`internal/loomcli/cli.go:296-302`, `:312-317`): **not covered**. It still pre-resolves with the strict `lymcwd.Resolve` to reconcile the hub. Its comment says a cwd that does not resolve will be refused by the verb, which is now false for these two verbs. See F1 and F3.
   - `reportArmFailure` and `shedverbs.ReportArmError`: covered. They pass `ResolveWithin` errors through bare, as they did before.
   - `armAt` doc comment (`arm.go:256-257`): covered, updated.
   - `lymcwd.ResolveWithin` doc comment, `docs/overview.md:91`, `docs/shared-libs/lymcwd.md:87-94`: covered, all reworded together.
   - `pattern/PATTERN-cwd-resolution.md:9-11`: changed. Judged under rule 5 below.
   - The `PATTERN.md:15` entry line: unchanged, and its text does not mention read-only callers, so it is not stale.
   - No pattern test keeps an allowlist of `ResolveWithin` callers (searched `internal/pattern`).
   - Other `ResolveWithin` callers (`burlercli`, `shuttlecli`, `areacli`, `hubgeom`, the `loomcli` pusher): the diff does not touch them. The rewording neither tightens nor loosens anything for them.
2. **`c.cwd` is the caller's raw cwd for these two verbs** (`arm.go:226-228`)
   - Reader `planFormat` through `fmtCmd` (`fmtverb.go:156`): covered.
   - Field comment at `cli.go:44-48`: consistent.
   - `wire`'s `Env.Cwd` (`wiring.go:936`): takes the `cwd` parameter, not `c.cwd`, so it is unaffected.
   - `doc.go` states relative-path resolution: covered.
3. **`fmt` refusal message now names the worktree** (`fmtverb.go:158`)
   - `TestFmtCmd` refusal row (`fmtverb_test.go:259`): updated.
   - No other file holds the old text "inside this worktree" (searched the repository).
   - `docs/overview.md:1553` and `doc.go:152`: covered.
4. **Help text of `fmt` and `lint-comments`**
   - No generated CLI reference or golden repeats it (searched).
   - No stencil or spec under `internal/` names either verb (searched), so the rubric's "Stencil wording" check has nothing to apply to.
5. **Repository rules, declared PATTERN changes and commit messages**
   - Declared PATTERN changes: none are declared in the directive, so none is raised.
   - The background rewrite loosens a rule with no record of it. See F2.
   - Commits: `37aa26cee` carries a `Root-Cause:` trailer naming `loomCLI.arm`'s use of `lymcwd.Resolve`, which is the defect the diff removes. Neither commit carries a `Pattern-Departure:` trailer. Commit `60c0810a1` makes no claim that needs a trailer.

**Findings**

- **F1 — MEDIUM, design.** Location: `internal/loomcli/cli.go:296-302`.
  - The pre-run reconciles the hub only when the strict `lymcwd.Resolve(cwd)` succeeds.
  - From a directory below the anchor, or a subdirectory of the records sibling, that call fails, so no reconcile runs. `arm` then accepts the cwd through `ResolveWithin`, and `lint-comments` loads `gate.yaml` through `commentLintExtensionsSource` on an unreconciled hub after a binary change.
  - From the records sibling root, the strict call resolves the sibling as a worktree of its own, so the reconcile runs on the wrong `Location`. Both have the same hub path, so this case is likely harmless.
  - The comment at `:298`, "A cwd that does not resolve is left to the verb's own resolve, which refuses it", is now false for `fmt` and `lint-comments`.
  - Evidence: `cli.go:296-302`, `arm.go:211-215`, `wiring.go:411` (`CommentLintExtensions`), `hubgeom.go:33-37`.
  - Fix: pre-resolve with the same resolver `arm` picks for the verb, and correct the comment.
- **F2 — MEDIUM, decision.** Location: `pattern/PATTERN-cwd-resolution.md:9-11`.
  - At the review base, the background allowed only a read-only verb to call `ResolveWithin`. The diff rewrites that rule to admit `fmt`, a verb that writes files, in the same change that needs the admission.
  - The decision record has no `## PATTERN changes` section, no `Added after Discussion` entry and no ruling that approves loosening this constraint, and no commit carries a `Pattern-Departure:` trailer.
  - The board entry offered a route that needs no rule change: state in the prompt which directory each verb runs from.
  - Evidence: `005-pattern.diff:9-11`; `decision-record.md` (empty sections); `loom-discussion-spec.md` "The PATTERN changes section".
  - Fix: defer to the run's parent, who rules whether the rule may be loosened. The fixer leaves the code as it is.
- **F3 — NIT, consistency.** Location: `internal/loomcli/cli.go:314`.
  - The comment "The error arm returns from lymcwd.Resolve already says it is not a git repository" now also covers `ResolveWithin`'s errors, which include `ErrCwdOutsideAnchor`. The diff updated the matching comment in `arm.go:217-218` but not this one.
  - Evidence: `cli.go:314-316`, `arm.go:217-218`.

**Tool calls**

1. Grepped the repository for the old refusal text, other "read-only verb" and `ResolveWithin` mentions, and docs naming the verbs. The context lacked a repository-wide search.
2. Grepped `Env.Cwd`, stencils naming the verbs, and read `docs/overview.md:1526-1560` and `docs/shared-libs/lymcwd.md:80-96`. These were needed to check the doc context around the diff hunks.
3. Grepped `loomcli` tests and generated help docs pinning the changed outputs, and the `PATTERN.md` entry line. The context lacked the test and generated-doc sets.
4. Grepped `internal/pattern` for a `ResolveWithin` caller allowlist. This checks whether the `(test)` constraint pins the callers.

I created no throwaway repository.
