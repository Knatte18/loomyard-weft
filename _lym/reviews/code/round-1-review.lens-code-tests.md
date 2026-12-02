```yaml
lens: code-tests
outcome: reported
```

Task: code-tests lens. For each behaviour the diff adds or changes, name the test row that would fail if it broke.

**Per behaviour, the test that pins it**

- `PATTERN.md` index lines for `PATTERN-refusal-way-forward` and `PATTERN-test-speed`: static prose, exempt. None.
- `pattern/PATTERN-refusal-way-forward.md` refusal-testing bullets: static prose, exempt. None.
- `pattern/PATTERN-test-speed.md` test economy section: static prose, exempt. None.
- `contracts/specs/refusal-spec.md` status block and "Reaching tests" section: static prose, exempt. None. The spec is plain markdown and is not registered in `contracts/specs/specs.go` (spec line 12).
- `contracts/stencils/burler/burler-fix-check-rubric.md`, two new bullets: static prose, exempt. None. The changed lines add no marker and no value Go fills.
- `contracts/stencils/harden/harden-rubric-review.md`, the new "No finding for a missing test alone" bullet and the reworded re-seed residual line: static prose, exempt. None. No marker was added.
- `contracts/stencils/loom/loom-block-plan-cards.md` refusal-card paragraph: static prose, exempt. None. The `{{.specs_dir}}` marker sits on an unchanged line (line 34) outside the hunk.
- `contracts/stencils/loom/loom-rubric-code-review.md` Test economy bullet: static prose, exempt. None.
- `contracts/stencils/loom/loom-rubric-discussion-review.md`, the new do-not-flag bullet and the new "A test asked per case" bullet: static prose, exempt. None.
- `contracts/stencils/loom/loom-rubric-plan-review.md` Test economy and Reachability bullets: static prose, exempt. None.

The diff changes no Go code, no Go-filled marker, no marker set and no value Go reads. Every behaviour is static prose of a pattern, spec or stencil, which this lens exempts. Under `PATTERN-test-speed`, "No test pins a stencil's static prose", so a missing test here is correct.

**Findings**

None.

**Tool calls**

None made. The six diff pieces and the reading manifest in my inherited context held every changed hunk, enough to confirm that no Go-read marker or value is touched.

**Throwaway repositories**

None created.
