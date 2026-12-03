```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each branch the diff adds or changes with one concrete input.

**Per function or branch: the case I ran, and the outcome**

- **`computeScope`, `request.all`, no `--tier0-base`, every changed file inert** (`scope.go:220-227`): `allScope` returns `{form: all}` and `whole` is false. `narrowDiffOnlyTiers` then finds no whole diff_only tier and returns sc unchanged. Correct; same as before.
- **`computeScope`, `--tier0-base`, `tier0BaseScope` falls back to whole**: returns `{all, whole}`, then the diff_only tiers are narrowed. Correct.
- **`computeScope`, `--tier0-base`, `allScope` empty (inert)**: the condition `request.tier0Base != "" && sc.whole` is false. The empty scope goes on to the narrowing, which does nothing with it. Matches the old behaviour.
- **`narrowDiffOnlyTiers`, no `--gate`, or scoper `none`/`dotnet`**: returns sc unchanged. Correct, and documented.
- **`narrowDiffOnlyTiers`, diff_only tier0 under `--tier0-base`**: `forTier(0).whole` is false, so tier0 is not narrowed a second time. Correct.
- **`narrowDiffOnlyTiers`, `parentMergeBase` returns an error**: prints "runs whole although it sets gate.tiers.<tier>.diff_only" and returns sc. Correct, and the reason is named.
- **`narrowDiffOnlyTiers`, prime with no parent branch (`ok == false`)**: prints and returns sc. Correct.
- **`narrowDiffOnlyTiers`, inert-only diff**: correct in effect but never reached. `allScope` already ran `allInertSince` against the same merge base, and on true it returned the empty scope, so no tier is whole here. No finding.
- **`narrowDiffOnlyTiers`, `DeriveTargets` returns a guard-scan error**: refuses with `guardScanRefusal`. Correct.
- **`narrowDiffOnlyTiers`, `DeriveTargets` returns another error**: refuses with "way forward: re-run". Correct.
- **`narrowDiffOnlyTiers`, `targets.Whole`**: prints the fallback and returns sc whole. Correct.
- **`narrowDiffOnlyTiers`, narrowed set (`./lib`, `./user`)**: the share replaces tier1 in a cloned map. `sc.whole` stays true and `sc.form` stays `all`. Every place that reads the runs goes through `forTier`, so tier1 runs narrowed and the other tiers run whole. The green record decides whole by the invocation's targets (`green.go:580`), not the scope form, so the narrowed pass records packages only and can never become whole-green. The guard step and the run label are not correct; see findings 1 and 2.
- **Narrowed share of a tier with `carry: false`** (`tiers.go:312`): the `case sc.whole, tier.NoCarry` branch runs whole. Not correct; see finding 3.
- **Narrowed share of a tier whose command holds no `{targets}`**: runs whole and prints the existing notice. Correct: the existing behaviour, and named.
- **Empty share of a tier whose command holds no `{targets}`**: makes no invocation. Correct.
- **`decodeTier` / `tierFile` with `diff_only` missing**: decodes to false. Correct.
- **`TestReview_RealGitHub` when the branch is gone**: `ls-remote` prints nothing, so `remoteTip` is empty and the test fails naming #2. Correct.
- **`TestReview_RealGitHub` when the PR is closed or merged**: `Review` returns "pull request #2 is closed/merged", and the test fails naming #2. Correct.
- **`TestReview_RealGitHub` with no token**: `github.NewClient(nil)`, bounded by the 30s timeout in `Head`. Correct.
- **`TestReview_RealGitHub` with a token**: `OriginHeads` parses the https origin and `githubclient.New` takes the env token first. Correct.
- **`TestReview_RealGitHub` on a failure before teardown**: the pair is left in the test's temp hub, which `t.TempDir` removes. Acceptable.

**Findings**

1. MEDIUM, design. `internal/gatecli/scope.go:658-711` (`narrowDiffOnlyTiers`).
   On a plain `--gate <all-key>` call with no `--tier0-base`, a narrowed diff_only tier loses its `//lym:guard` tests outside the impacted set.
   - The function drops `targets.Guards` and `targets.InsideGuards`, and leaves `sc.guardStep` false, as `allScope` set it (`scope.go:584`).
   - The guard scan runs only when `sc.guardStep` is set (`run.go:130`), so no guard step is planned.
   - Before this change the tier ran whole, so those tests ran. The computed form keeps them through `guards` and `guardStep` (`scope.go:365, 376-381`).
   - Under `--tier0-base`, `tier0BaseScope` sets `guardStep` (`scope.go:647`) and the module scan picks them up, so only the plain call loses them.
   - Evidence: `scope.go:584, 658-711`; `run.go:130`; `tiers.go:219-222`.
2. LOW, design. `internal/gatecli/tiers.go:173`, driven by `scope.go:703-710`.
   A narrowed diff_only tier keeps the scope form `all` (`sc.form` is unchanged), so its run record and summary line report a whole run.
   - `report.go:197` prints `record.ScopeForm` as the run's label.
   - `runlog.go:956` reads it too.
   - Nothing decides carry or green from the form, so the harm is a wrong label, not a wrong reuse.
   - Evidence: `scope.go:703-710`, `tiers.go:173`, `report.go:197`, `green.go:572-581`.
3. LOW, design. `internal/gatecli/tiers.go:312` against `scope.go:658-711`.
   A diff_only tier with `carry: false` runs whole under every non-target form, so narrowing it does nothing, its empty share included.
   - `narrowDiffOnlyTiers` still prints "diff scope from … for tierN", so the line claims a narrowing that does not happen.
   - The template text says the tier runs "never over the whole tree", and whole "only when that set cannot be derived" (`template.yaml` diff line 21).
   - The function does not check `NoCarry`, and no refusal rules the pair out.
   - Evidence: `tiers.go:297, 312`; `scope.go:664`.

**Tool calls**
1. grep of `scopeForm`/`scopeAll`, `tierKeyName` and the hermetic git env: to find who reads the scope form, since the manifest had no run-record consumers.
2. grep of the green record's `Whole` handling: to check whether a narrowed run could be recorded as whole-green, which the manifest did not cover.
3. grep of where green entries are set whole: to find the writer site.
4. Read of `green.go:560-600` (`recordPass`): how a pass is judged whole, which was not in context.
5. grep of `ScopeForm` readers outside the run writers: to judge what a wrong form label affects.

I created no throwaway repositories.
