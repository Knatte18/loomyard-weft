```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each change in the diff, I list what else reads or asserts it and whether that is still right.

**What each change reaches**

1. `gitInvocationMutates`, `case "config"`: a git config call whose key holds `$` or a backquote now sets `rulePushAfterRedirectKey`.
   - The rule text `rulePushAfterRedirectKey` (`cluster.go:129`) still fits. Covered.
   - The `mutatingGitCommands` doc comment gains a sentence (`cluster.go:198`). Covered.
   - The package doc in `doc.go:296-298` gains a sentence. Covered, though its wording ("built from a variable the command did not set, or substituted") is narrower than the code, which counts any `$` or backquote left in the key.
   - `TestFirstMutatingGitCommandScopesToForkRepositories` gains rows; `TestMutatingGitCommandsNameTheBrokenRule` needs none because no rule was added. Covered.
   - The fork rules in `contracts/stencils/burler/burler-cluster-fan.md:22` and `contracts/stencils/burler/burler-fix-self-check.md:53-58` only list the literal key prefixes as making later pushes break the rule. A git config *read* through an unresolved key (`git config --get $k`) now makes every later push count, and the stencils don't say so. **Not covered** (F1).
2. `case "clone"` now calls `settingMayRedirectPush` on `cloneConfigValues`. Only caller is `gitInvocationMutates`; there is a test row for the `--config=$k=` spelling. Covered.
3. `parseGitInvocation`'s `-c` and `--config-env` branches now call `settingMayRedirectPush`.
   - The `gitInvocation.redirectsPush` field comment (`cluster.go:672`) still says the option "named a config key that can change where a push goes". It now also holds for an unresolved key. Slightly stale but not false ("may change" holds). Not raised.
   - There is a test row for `-c $k=`. Covered.
4. New symbols `gitConfigValuedOptions`, `gitConfigSubcommands`, `gitConfigKeys`, `settingMayRedirectPush` and `isUnexpandedShellWord` are all called from production code. PATTERN-test-only-code holds.
5. Repository rules:
   - PATTERN-file-length: `cluster.go` is 972 lines, under the 1000 cap, and is not on the ratchet. Holds.
   - PATTERN-test-speed: the new cases are rows in an existing table, not new tests. Holds.
   - PATTERN-config-key-names is about lym config keys, not git config keys. Not applicable.
   - The diff declares no PATTERN changes. Nothing to land.
6. Commit message and change description:
   - The `Root-Cause:` trailer names the defect the diff removes. There is no `Pattern-Departure:` trailer. Holds.
   - `_lym/landing/summary.md:25` names the wrong test function. **Not covered** (F2).

**Findings**

- **F1 — LOW, consistency.** Location: `contracts/stencils/burler/burler-cluster-fan.md:22` and `contracts/stencils/burler/burler-fix-self-check.md:53`.
  - Summary: the fork rules list only the literal `remote.`/`url.`/`branch.`/`include.`/`includeif.` keys as making every later push break the rule. The audit now does the same for any git config, `-c`, `--config-env` or clone `--config` key it cannot resolve, reads included. The stencils do warn against a git *write* through an unresolved variable (`burler-fix-self-check.md:57-58`), but not against a read such as `git config --get $k` or a `-c $k=…` on a non-push call. A fork following the rules can still get a later push refused.
  - Evidence: `cluster.go:310-312`; `_lym/landing/summary.md:19`, which says unresolved-key reads count; `burler-fix-self-check.md:53`.
- **F2 — LOW, consistency.** Location: `_lym/landing/summary.md:25`.
  - Summary: the change description says the rows were added to `TestMutatingGitCommands`. No such test exists; the rows are in `TestFirstMutatingGitCommandScopesToForkRepositories`.
  - Evidence: `internal/burlerengine/cluster_test.go:578` and the rows at lines 701-735; the only test functions are at lines 35, 416, 578 and 824.

Tool calls:
1. Grep for docs and stencils that describe the push-redirect keys, plus `doc.go` lines 280-305 — to find the set beyond the package, which my context lacked.
2. Grep of the two burler stencils and `gitexec/repoconfig.go` for redirect and variable wording — to read the stencil sentences my context lacked.
3. Grep for a ratchet entry for `cluster.go` and `shellwords.go`, plus the ratchet wording in `PATTERN-file-length.md` — my context did not show the ratchet.

I created no throwaway repositories.
