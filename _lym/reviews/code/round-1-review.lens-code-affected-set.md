```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I traced what calls, reads, asserts or describes it, and checked whether that set still holds.

**Per-change affected set**

1. **`fixScopeRules` source text** (`internal/burlerengine/prompt.go`: the green definition, the pathspec commit rule and the ban on bare commit).
   - Callers: `composeFixPrompt` puts it into the `fix_scope_rules` marker of `contracts/stencils/burler/burler-step-fix.md:125`. `internal/burlerengine/fix_test.go:208` builds the marker value from it. Covered.
   - `burler-step-fix.md` Red-check rule, steps 3–4 and the restore-point paragraph: it commits "under its final message" and checks with `git diff`. This agrees with a pathspec commit, and nothing in it names a bare or `-a` commit. Covered.
   - `burler-template-fixer.md:45-52`, the no-gate and refusal paragraph: a non-`go` scoper refuses `--guards` with `configRefusal` (`internal/gatecli/tiers.go` guard planning). The new sentence "Under a scoper that refuses `--guards`, run the call without it" falls under that paragraph's rule that a refusal you can clear by changing your own call is not a no-gate case. Covered.
   - `burler-fix-self-check.md` step 4: fixes made there obey "the same write surface and git discipline", so they inherit the new rule. Covered.
   - `burler-fix-check-rubric.md`: names no gate call or commit form. Nothing stale.
   - Shell guard rows (`internal/shellguard/rows.go:852`, `amend.go`): they deny only `git commit --amend`, so the prescribed `git commit -m <message> -- <paths>` and `git add -- <path>` are not refused. Covered.
   - Gate behaviour behind the green definition:
     - `internal/gatecli/only.go` `withOnlyTests` holds nothing back for a call without `--gate`.
     - `pattern/PATTERN-test-speed.md:170-172` says a call without `--gate` runs every `//lym:only` test.
     - So `TestFileLength_ProductionFilesKeepToTheCapAndTheRatchet` (`cmd/lym/filelength_test.go:104-106`, `//lym:guard` and `//lym:only darn-guards parent-align finalize`) does run in the fixer's call.
     - The explicit-targets scope still gets a guard scan (`run.go:163`, `guardscan.go` `scanGuards`).
     - Every `//lym:guard` test file is untagged tier0, so no manual or billed tier is pulled in.
     - The prompt's claim and the summary's "a call without `--gate` holds none of them back" both hold.
   - Recipe sites that render this text: `contracts/recipes/darn-recipe.yaml:245,283` and `hardener-recipe.yaml:113,159` (fix-scope source), and `internal/shedrecipe/entries_harden.go:64`. They consume the prose as-is, so nothing else needs to change.
   - The Go re-run gate keys `code-burler-fix` and `harden-burler-fix` (`pattern/PATTERN-gate-slot.md:124-133`) are separate sites. The diff leaves them alone, and the decision record allows the fix to live in the instructions instead. Nothing stale.
2. **Package doc FixScope section** (`internal/burlerengine/doc.go:215-216`): it agrees with the new prose. `doc.go:125` ("each fix is its own commit on the code branch, never pushed") still holds. Covered.
3. **`fixScopeRules` doc comment** (`prompt.go:349-350`): it agrees with the function body. Covered.
4. **`TestComposePrompt_FixScope`** (`prompt_test.go:384,397-398`): the comment and assertions agree with the source text. Test economy belongs to the handler, so this lens raises nothing on it.
5. **PATTERN and rule documents**:
   - `PATTERN-test-speed`: lines 43-48 bind Go sites, not agent prompts. Line 172 allows a hand run without a key.
   - `PATTERN-gate-slot`: lines 124-133 cover the Go re-run only.
   - `PATTERN-shell-guard-table` and `PATTERN-refusal-way-forward`: no denied step is named.
   - No PATTERN changes are declared, so nothing has to land.
6. **Commit message**: a single commit with a `Root-Cause:` trailer that names the missing commit-path and gate rule in `fixScopeRules`. That is the defect the diff removes. There is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed.

**Findings:** none.

**Tool calls:**
1. Searched for other users of `fixScopeRules` and the "once green" wording, for shell-guard git rows and for stencils naming `--guards`: the manifest did not cover tests or guard rows outside the target.
2. Read `pattern/PATTERN-gate-slot.md:100-150`: needed to see which gate keys the burler fix sites run.
3. Grepped `pattern/PATTERN-test-speed.md` for gate-key and agent rules: needed to check whether an agent's keyless gate call conflicts with a rule.
4. Read `PATTERN-test-speed.md:36-50,166-175`: the gate-key rule and the `//lym:only` rule for keyless calls.
5. Checked the build tags of every `//lym:guard` test file: needed to rule out a manual or billed-tier guard being pulled into the fixer's guard step.

I created no throwaway repository.
