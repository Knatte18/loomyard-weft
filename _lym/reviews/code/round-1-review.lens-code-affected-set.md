```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change the diff makes, I looked for every member outside the changed lines that describes, asserts or depends on it.

**List, per change:**

1. **Red-check restore order** (`burler-step-fix.md` steps 3–4 and the restore-point paragraph).
   - No test or doc asserts the old wording; the grep found no hits.
   - Other stencils asking for a hand-made break:
     - `hardener-recipe.yaml` is covered by the diff.
     - `harden-rubric-review.md:71-75` judges a sabotage proof and gives no restore instruction, so it is not affected.
     - `bouncer-template-judge.md:127` uses "breaks" in an unrelated sense.
   - Covered.
2. **Read-only git on `_lym`** (`burler-step-fix.md`: section heading, body and header comment).
   - The header comment at line 4 is updated.
   - No test asserts the old heading.
   - `webster-template-master.md:49,326` and `webster-body-implementer.md:80` still forbid any git on `_lym`, but they govern other roles, so they are not affected.
   - `internal/shellguard` has no `_lym` row to update.
   - Covered.
3. **Throwaway repositories under `.scratch`** (`burler-fix-self-check.md`, `burler-cluster-fan.md`, both edit directives, `doc.go`).
   - Both engines' edit directives change identically, which satisfies `PATTERN-engine-parity`.
   - The audit counts only write/edit tool calls and git-mutating commands (`cluster.go:904-926`), so `rm -r` passes it.
   - Under `PATTERN-refusal-way-forward`, `rm -r` on a literal path is not denied, since only the computed-path `rm` is (`pattern/PATTERN-refusal-way-forward.md:33`).
   - Not covered:
     - the overlay fix scope's write surface (`prompt.go:378-380`);
     - the change description (`summary.md`);
     - `orch-role.md:567`;
     - the location claim in `doc.go:272` against `cluster.go:153`.
4. **Merge-base figures** (`burler-review-format.md`, `burler-step-fix.md`).
   - Uses the existing `deferred` disposition with a `reason`, and needs no format or validator change.
   - Covered.
5. **Reading a state's writer** (`burler-review-format.md`).
   - No other member found.
   - Covered.
6. **Keep the before checkout** (`orch-role.md:328`, `webster-body-implementer.md:168-170`).
   - The only other checkout rule found is `loom-plan-spec.md:164`, which concerns an input file and does not conflict.
   - Covered.
7. **Commit messages.**
   - The body of `e9e41f266` says `rm -rf`; `57f53dffe` supersedes it.
   - Commit history is not editable here, and the later commit states the correction.
   - No `Pattern-Departure:` or `Loosened-Check:` trailers are present.
   - No PATTERN changes are declared.

**Findings**

- **MEDIUM, consistency.**
  - Location: `contracts/stencils/burler/burler-fix-self-check.md:24`.
  - The self-check tells the fixer to remove leftover throwaway repositories with `rm -r`. Under the overlay fix scope, the fixer's write surface is "exactly the target paths… plus the fixer-report… and the self-check's lens reports — nothing else".
  - Unlike `burler-cluster-fan.md:30-31`, the self-check does not declare the removal an exception to that "nothing else", so the two rules contradict each other for an overlay fixer.
  - Evidence: `internal/burlerengine/prompt.go:378-380`, `burler-fix-self-check.md:23-24`.
- **MEDIUM, consistency.**
  - Location: `_lym/landing/summary.md`, "Throwaway repositories for forks".
  - The change description says the fork removes its repository "with `rm -rf` on the literal path". Commit `57f53dffe` changed every stencil to `rm -r`, so the claim no longer matches the diff.
  - Evidence: `burler-fix-self-check.md:52`, `burler-cluster-fan.md:22,31`.
- **LOW, consistency.**
  - Location: `contracts/orchrole/orch-role.md:567`.
  - The orch rules still say "never create a git worktree, clone or checkout there" without the edit directives' new "of a project" qualifier. They also do not admit a throwaway repository under `.scratch`, so the same rule now reads differently in two places.
  - The orch spawns no burler forks, so the impact is low.
  - Evidence: `contracts/stencils/engine/claude/edit-directive.md:19-20`.
- **LOW, consistency.**
  - Location: `internal/burlerengine/doc.go:272`.
  - The doc now says a fork "may experiment on a throwaway repository under `.scratch`", inside a paragraph that describes what the audit lets pass. The audit does not check location: any repository the fork created passes.
  - The matching comment in `cluster.go:153` still says only "a throwaway repository". The location belongs to the stencil's policy, not the audit's behaviour, so the package doc now reads as if the audit enforces it.
  - Evidence: `internal/burlerengine/doc.go:268-272`, `internal/burlerengine/cluster.go:153`.

**Tool calls**

1. Grep for the old stencil wording across `.go`, `.md` and `.yaml` files, to find tests or docs that assert it; the manifest had no such search.
2. Grep for `_lym` in `burlerengine/doc.go`, and for throwaway/red-check mentions across the repo, to find other docs that describe the changed rules.
3. Grep for throwaway/scratchpad in `cluster.go` and `doc.go`, and for the settings-deny lines in `pattern/PATTERN-refusal-way-forward.md`, to check the audit comment and whether `rm -r` is a denied step; neither was in the manifest.
