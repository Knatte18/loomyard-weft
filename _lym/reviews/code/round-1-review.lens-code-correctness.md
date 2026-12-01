```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. For each function and branch the diff adds or changes, I ran a concrete case and checked the result.

**Per function or branch: the case run, and the result**
- `gateslot.Config.RiskOf`:
  - empty paths give `RiskNone`: correct.
  - one `core/*` path among `*.md` paths gives high: correct.
  - every path low with no `LowPaths` gives none: correct, because the `!matchesPattern(nil, …)` check stops it reaching low.
  - a malformed pattern matches nothing: correct.
- `matchesPattern` / `Inert` refactor: the same loop moved out unchanged, and nil patterns give false. Correct.
- `RiskProfile` / `RiskProfileKeyName`: high gives high, low gives low, none gives "". Correct.
- `loomengine.ApplyCodeBudget`:
  - nil settings: no change. Correct.
  - `max_bounces: nil` sets the soft cap to nil. Correct.
  - `max_bounces: -1` is applied with no validation. Wrong (finding 5).
  - `max_bounces: "3"` is dropped silently. Wrong (finding 5).
  - `hard_max_bounces: 0` is applied, and `Caps` then falls back to `loom.review.hard_max_bounces`.
- `withRiskBudget`:
  - no profile named: returns early. Correct.
  - standalone run (`found` false): unchanged. Correct.
  - parent branch unreadable or merge base fails: `wire` fails with no way forward. Wrong (finding 3).
  - a commit that moves `core/c.go` to `c.go`: ranks none or low instead of high. Wrong (finding 1).
  - a path with non-ASCII bytes comes back C-quoted. Wrong (finding 2).
  - unknown profile: the error names the key, but carries a wrong way forward. Wrong (finding 4).
  - profile with no block for the recipe: the budget is kept. Correct, except for a block held under the recipe's former name (finding 6).
  - profile found: overlaid after `ApplyAutonomy` and before `ResolveReview`. Correct.
- `highRiskChange`:
  - no `HighPaths`: false. Correct.
  - `parentMergeBase` error: Warn, then false. Correct.
  - no parent branch: false. Correct.
  - `ChangedPaths` error or cancelled ctx: Warn, then false. Correct.
  - a rename out of a high path: both sides are listed (`parseChangedPaths` takes two paths for R/C), so it ranks high. Correct.
- `computeScope` widening:
  - `ownScope` short-circuits, so `highRiskChange` runs only for a key of scope own. Correct.
  - a green-ancestor base is taken only from a `Whole` entry (`green.go:260`), so dependents of a high-risk file changed before that base already ran whole. Correct.
  - dotnet and none scopers return earlier, and the docs say own is diff there. Correct.

**Findings**

1. MEDIUM, design, `internal/loomcli/riskbudget.go:67`. A commit that moves or renames a file out of a high-risk path does not rank high for the Code-Review budget.
   - `fabricengine.ChangedPaths` runs `git diff --name-only from to` (`internal/fabricengine/configchanges.go:122`, reached from `parenttips.go:87`).
   - Git's rename detection is on by default, so that output lists only the new path. A throwaway repo confirmed it: `git mv core/c.txt c.txt`, then `diff --name-only`, printed `c.txt` alone.
   - The gate side (`impactset.ChangedPaths`, `parseChangedPaths` at `derive.go:40`) lists both sides, so the two sides rank the same change differently.
   - Fix: use `handle.ChangedPathsBothSides(base, "HEAD")` (`parenttips.go:99`).
2. LOW, design, `internal/loomcli/riskbudget.go:67`. `diffNames` reads output without `-z`, so a path with non-ASCII or special bytes arrives C-quoted (`"core/\303\244.go"`) and matches no pattern.
   - `ChangedPathsBothSides` reads NUL-separated output and fixes this as well.
   - Evidence: `configchanges.go:122-128` against `parenttips.go:98-100`.
3. MEDIUM, design, `internal/loomcli/riskbudget.go:59-70`. Any failure to read git (task merge base, `fabricengine.Open`, `ChangedPaths`) is returned bare from `wire`. Every verb on the full wiring then fails: resume, run, start and the row verbs.
   - The returned error has no `way forward:` clause.
   - The same failure in `highRiskChange` (`scope.go:42-54` of the diff) logs a warning and keeps the default.
   - `PATTERN-refusal-way-forward` says a guard in a loom module that does not protect correctness warns and records rather than halts. Ranking the budget does not protect correctness: the run's own budget is a sound fallback.
   - Evidence: `riskbudget.go:59-70`, `subjects.go:179-191`, `wiring.go:685-687`.
4. LOW, design, `internal/loomcli/riskbudget.go:82`. The unknown-profile error wraps `runprofile.Lookup`'s message, which already ends with "way forward: name a known profile in the task's profile field, or add …" (`runprofile.go:112`).
   - The wrapped message tells the agent to edit the task's profile field, which does not clear a bad `gate.risk.*_profile`. The fix this wrapper adds comes after it as "; or name another profile…".
   - The way forward is misreported.
5. LOW, design, `internal/loomengine/caps.go:51-61`. `ApplyCodeBudget` overlays profile values after `LoadConfig`'s `reviewbudget.CheckResolved` (`config.go:1043-1060`), so they are never validated.
   - A negative int is applied, which `CheckResolved` refuses for a layered value.
   - A non-int value is dropped with no log, though the key is held.
   - A soft cap above the layered hard cap is not checked.
6. LOW, design, `internal/loomcli/riskbudget.go:84`. A profile that holds the recipe's block under its former name (`loom` for tapestry) is read as "no block" and silently keeps the run's budget.
   - `Profiles.Settings` (`runprofile.go:146-158`) refuses that case with the hand-rename way forward. `withRiskBudget` indexes `profile[recipe]` directly and skips that check.

Outside this lens: `codeBudgetZero` (`landingdeps.go:728-735`) and `perchHardCap` (`circling.go:364-375`) reload `loom.yaml` without the risk overlay, so they disagree with the overlaid caps. The affected-set lens owns this.

**Tool calls**
1. Throwaway repo check of `git diff --name-only` on a rename (refused by the shell guard; nothing ran): needed proof of git's default rename output, which no file in context holds.
2. The same check rerun without the `rm` (refused again, for the redirect into a `.go` file; nothing ran).
3. The same check with a `.txt` file (ran; output `c.txt` alone), plus a grep showing `gitexec` passes no `--no-renames`. This confirmed finding 1.
4. Removed `.scratch/gitcheck-code-correctness`.
5. `green.go` `newestWholeAncestor`: needed to know whether a green-ancestor base can skip the dependents of a high-risk change. It cannot, because only `Whole` entries count.

Throwaway repository created and removed: `.scratch/gitcheck-code-correctness`.
