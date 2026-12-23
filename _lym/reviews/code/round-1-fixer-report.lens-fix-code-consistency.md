```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set (sibling sites, docs and the sets each finding covers).

**Sets left unchecked**
- F4, F5, F10, F14: checked only the docs that describe them, not every code reader of `RiseOrigin`.
- F7: the change description's other claims were not re-checked against the code.
- F9, F11, F1/F2: the searches covered `internal`, `contracts`, `pattern` and `docs`; no other directories.

**Findings**

1. **MEDIUM (F6)**: the stencils that got a timeout may not be the whole set of places that tell an agent to run `validate-plan`.
   - `internal/loomcli/gatefixer.go:38-39` defines `planCheckCommand` and `planLensReviewCheckCommand`.
   - `gatefixer.go:132-135` picks one as the gate fixer's `recheck` command.
   - I did not see the text that renders `recheck`, and had no tool calls left to read it. If that prompt gives the command with no timeout, the fixer's re-check runs on the default Bash timeout while it can wait 250s for a slot plus up to 3 minutes of type load.
   - The commit changed only the self-check fragment, the part writer, the parts chair and the plan review rubric.

2. **LOW (F13 twin)**: the part writer and parts chair are plan writers too, and neither is told to read a passing envelope.
   - `loom-template-part-writer.md:66` still says "fix every finding until it passes".
   - `loom-template-parts-chair.md:79` still says "fix what it reports until it passes".
   - Neither renders `loom-fragment-self-check-plan`, so a `reference-scan-only` finding on an ok envelope gets no cue there.

3. **LOW (F9)**: the pinned spec was left behind the change.
   - `contracts/specs/loom-plan-checks-spec.md:184-186` says `reference-scan-only` is raised when "the `go/packages` load failed, or no gate slot freed within its wait".
   - The fix also raises it for a load that returns no error and no type information. `internal/planglyph/doc.go` was updated to say so; the spec was not.

**Tool calls**
1. Grep for `validate-plan` and `join-parts` across `contracts`, `internal` and `cmd`: my context had only the stencil hits.
2. Grep for slot-wait wording: docs outside the edited files were not in context.
3. Grep for type-load failure wording: the same reason.
4. Grep for the baseline source keys and the wording on targets: docs and `pattern` hits were not in context.
5. Grep for the check-command constants and stencil markers: the gate fixer's use of the command was not in context.
6. Read `pattern/PATTERN-test-speed.md:395-402` and `internal/gatecli/budgetdoc.go:98-106`: neither was in context. Both still agree with the change.

I created no throwaway repositories.
