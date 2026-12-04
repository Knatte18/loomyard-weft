---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: _lym/landing/summary.md:49
    summary: "The record's first added entry says a run whose measurement shows no real gain reports that and changes no code, yet the code landed while the description claims no package-level gain, only two subtest gains."
    fix: "Leave the code and the description in place and defer this finding to the run's parent. The parent rules whether the subtest gains (0.54 s against 4.56 s, and 0.73 s against 3.95 s) and the dropped one-pair template meet the entry's no-real-gain condition, or whether the change is withdrawn. Its second added entry anticipates a pair that does not compare but does not say whether code may land then. The fixer changes nothing for this finding."
  - id: F2
    severity: LOW
    class: scope
    origin: lens:code-scope
    location: _lym/landing/summary.md:50
    summary: "The board entry and the first added entry ask for internal/hubreconcile measured before and after; the description gives its base figure (20.6 s) only."
    fix: "Run 'lym gate test --tier 2 --host local ./internal/hubreconcile' once on this branch's HEAD, in the foreground, as the first added entry grants. Then extend line 50 of _lym/landing/summary.md to give that after-change figure with the load average at the run beside the 20.6 s base figure. Keep the note that the package's code is unchanged. Whether the leave still holds for this one call is unverified: the record grants four calls and does not say how many were spent."
---

### [MEDIUM] Code landed although the measurement shows no package-level gain

**Location:** `_lym/landing/summary.md:49`

**Issue:** The first `Added after Discussion` entry, at `_lym/discussion/decision-record.md:23`, says: "If the measurement shows no real gain, the run reports that and changes no code."
The description reports the package totals as not comparable, with change 55.3 s at load 39–53 against base 42.6 s at load 28–37.
It states "No package-level gain is claimed".
Its case for landing rests on two subtests that now take a copy instead of building a hub.
Only the parent can rule whether subtest gains count as the "real gain" the entry asks for.
The fixer cannot settle this by changing the diff.

### [LOW] No after-change figure for `internal/hubreconcile`

**Location:** `_lym/landing/summary.md:50`

**Issue:** The board entry's Idea asks to "measure each package before and after on the same machine and put both numbers in the change description".
The first added entry names four calls, including `./internal/hubreconcile` on the base and after the change.
The description gives only "`internal/hubreconcile`, unchanged, took 20.6 s on the base".
The package's code is untouched, so the figure cannot show a gain, but the record asks for it.

## Rejected

- The base first run's load average is "not recorded": only the second added entry asks for loads, and it covers the second pair alone, which carries them.
- The worktree-seam test's own timing is not given before and after: the description makes no figure claim about it. Its numeric gain claims cover only the two missing-Bolt subtests, and the subtest names in the `-v` output show that the measured run reached them.
- Behavioural equivalence of the copies: all four lenses and the handler traced each copy against the `NewHub` or one-pair template it replaces. The checks covered paths, bares, unpushed weft prime commits, pair push order, independence of the copies and seam ordering. They found the state each assertion reads unchanged. The three tests pass at tier 1 (`ok internal/fabriccli 6.421s`).
- The commit message says the binary builds no one-pair template. That holds: no other `internal/fabriccli` test passes `Pairs`. The comment "Every hub is copied before the seam is installed" also holds: all three `CopyHub` calls come before `fabricengine.InstallWorktreeSeam`.
