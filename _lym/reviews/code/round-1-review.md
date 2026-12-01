---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: lens:code-correctness
    location: contracts/stencils/burler/burler-fix-self-check.md:24
    summary: Under the overlay fix scope the fixer's write surface is the targets, the lens reports and the fixer-report with nothing else, yet the self-check now orders it to rm -r leftover fork repositories without naming that as an exception, so the two rules contradict and an obedient fixer leaves the litter.
    fix: "In contracts/stencils/burler/burler-fix-self-check.md, step 3, replace the line `Then remove each throwaway repository a fork's report names that is still on disk, with `rm -r` on its literal path.` with two sentences that mirror burler-cluster-fan.md:30-31: say the lens reports and this removal are the two exceptions to the \"nothing else\" of the write surface above, then order the removal with `rm -r` on each repository's literal path. Leave internal/burlerengine/prompt.go unchanged."
  - id: F2
    severity: MEDIUM
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md
    summary: The change description says a fork removes its throwaway repository with rm -rf on the literal path, but commit 57f53dffe changed every stencil to rm -r, so the claim does not match the diff.
    fix: "In _lym/landing/summary.md, in the bullet headed \"Throwaway repositories for forks\", change `with `rm -rf` on the literal path` to `with `rm -r` on the literal path`."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: contracts/stencils/burler/burler-fix-self-check.md:24
    summary: Leftover removal covers only repositories a fork's report names, so a fork that dies, times out or returns no report leaves its throwaway repository under .scratch with nobody told to remove it, the litter the entry asks to end.
    fix: "In contracts/stencils/burler/burler-fix-self-check.md (the fork lines at 47-48 and 52-53) and in the boilerplate of contracts/stencils/burler/burler-cluster-fan.md:22, make the path required rather than an example: a fork's throwaway repository is `.scratch/gitcheck-<lens>` or, for a second one, `.scratch/gitcheck-<lens>-<n>`. Then at burler-fix-self-check.md:24 and burler-cluster-fan.md:31 extend the removal to each lens whose fork returned no report: remove any `.scratch/gitcheck-<that lens>` path still on disk with `rm -r` on its literal path."
---

### [MEDIUM] Self-check removal contradicts the overlay fixer's write surface

**Location:** `contracts/stencils/burler/burler-fix-self-check.md:24`

**Issue:** `fixScopeRules` in `internal/burlerengine/prompt.go:378-380` renders the overlay write surface as "exactly the target paths … plus the fixer-report … and the self-check's lens reports — nothing else".
The new step 3 line orders the fixer to `rm -r` each leftover fork repository, and nowhere names that as an exception.
The handler's stencil does name its removal as the second exception to its "nothing else" (`burler-cluster-fan.md:30-31`).
The fixer's stencil does not, so an overlay fixer gets two contradicting rules, and the entry's "let the fork, or the fixer after it, remove what the fork created" is met only where the fixer reads the newer rule as winning.

### [MEDIUM] Change description says rm -rf where the stencils say rm -r

**Location:** `_lym/landing/summary.md`

**Issue:** The "Throwaway repositories for forks" bullet says the fork removes its repository "with `rm -rf` on the literal path".
Commit `57f53dffe` switched every stencil to `rm -r` (`burler-fix-self-check.md:52`, `burler-cluster-fan.md:22` and `:31`), so the description's claim is stale.

### [LOW] A fork that returns no report leaves its repository behind

**Location:** `contracts/stencils/burler/burler-fix-self-check.md:24`

**Issue:** The fork removes its own repository before it returns, and the fixer and handler remove only what "a fork's report names".
A fork that dies or times out after `git init` names nothing, and `doc.go` treats a missing report as a warning only, so its repository stays under `.scratch`.
The fork's path is given only as an example ("such as `.scratch/gitcheck-<lens>`"), so the fixer cannot find it by a literal path either.

## Rejected

- `contracts/orchrole/orch-role.md:567` keeping "never create a git worktree, clone or checkout there" without "of a project": the line governs the orch's own actions, the orch makes no throwaway repository, and the stricter wording contradicts nothing a fork or fixer is told.
- `internal/burlerengine/doc.go:272` reading as if the audit enforces `.scratch`: the sentence states what a fork may do, as the replaced "in its scratchpad" did, and the next lines say what the audit refuses; the location matches the stencils.
- Kept checkout versus "the fixer makes no second checkout": the checkout serves the parent, which takes a merge-base figure through the `decision`-class route the diff adds, so the two rules agree.

## Focus departures

None. Every focus entry was driven:
the red-check order and the never-pushed restore method are in `burler-step-fix.md` steps 3-4 and in `hardener-recipe.yaml`, the only other stencil that asks for a hand-made break;
the `_lym` rule allows only history-reading git, and no other stencil or shellguard row it contradicts governs the fixer;
the throwaway-repository wording agrees across the four files on `.scratch/`, `rm -r` and who removes leftovers, apart from F1 and F3;
the merge-base rules are covered for both reviewer and fixer;
the checkout rule is consistent across orch and implementer, with no earlier release rule;
the state-writer bullet requires reading every writer and writer-produced test rows;
`doc.go`'s change is licensed, the record's No test seam entry holds, no prose assertion was added, and the commit messages match the diff apart from `e9e41f266`'s `rm -rf`, which `57f53dffe` corrects.
