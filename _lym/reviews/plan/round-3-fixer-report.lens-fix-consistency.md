```yaml
lens: fix-consistency
outcome: reported
```

fix-consistency: whether the change set agrees with its sibling cards, the overview and the subtests it moves.

**[MEDIUM] Card 3, the new sentence "For the clone subtests, the code origin commits a file under `CLAUDE.local.md/`, so the cloned prime holds a directory at the claude-file target's path."**

The sentence puts the failing state on the code origin for every clone subtest. The clone-verb subtest also has a healthy row that clones the same origin.

- `worktreeseam_integration_test.go:325-345`: the `FailingSeam` and `HealthySeam` rows both clone `hub.CodeBare`. Only the failing row sets `failWithin(container)`.
- Card 3 line 86 moves the made-before-the-walk assertion "onto the made event of the healthy-seam clone the clone-verb subtest runs".
- Under heddle's real seam, a shared origin that holds the `CLAUDE.local.md/` directory also fails the healthy row. The `""` it expects for `seam_warning` then breaks, and so does the moved assertion that rides on that row.
- The card never says that only the failing-seam clones use an origin carrying the directory, or that the healthy row clones one without it.

**[LOW] Card 2 line 185: "`checkPrimeSettingsReadFailure` (it wants the spawn to fail on the planted `settings.json` directory and write no file) install it too."**

The new line 191 text says `seed` fails at `vscode.WriteConfig` before it regenerates, and that `CheckPrimeSettings` is never reached. So the builder this check installs never runs, and the reason line 185 gives for installing it no longer explains anything. This is harmless but stale.

No other twins: a grep of `_lym/plan` for the changed tests, the removed card 3 fallback and the build-wrap bound finds them only in cards 2 and 3 and in a lens report. Card 11 line 106 keeps `TestCloneOneURL_JoinsTheNamespacedHub`, which agrees with card 2 editing its row. `_lym/landing/summary.md` does not exist, so no change description holds the removed card 3 bound.

Tool calls:
1. Grepped `_lym/plan` and `_lym/landing` for the changed text's identifiers, to find twins outside cards 2 and 3. My context did not hold the other plan files.
2. Listed the plan files and grepped the overview and summary for bounds, to find where "the change description names" bounds live.
3. Grepped the overview and cards 10-12 for references to the changed tests and the seam, to find siblings.
4. Grepped `worktreeseam_integration_test.go` for `moved.txt`, `CLAUDE.local.md` and `failWithin`, to see how the moved subtests make the seam fail and heal.
5. Read the clone-walk and pull subtests, to check that the new heddle-state setup fits their steps.
6. Read the clone-verb subtest's rows, to check how the healthy and failing rows share an origin.
