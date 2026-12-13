```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the fix change set (F1–F5) agrees with its surroundings and covers each finding's full set.

Findings whose set I left unchecked: none.

no findings

What I checked:
- **F1:** `docs` and `_lym/landing` hold no remaining `aab74a8da`, "tip of main" or "main's tip".
- **F2:** the preamble outcome and the index outcome are identical and open with `open`. None of the old wording remains.
- **F3:** both "separate trial" sites now say "user note". The note `kwinplace-retile-trial` exists and has kind `note` with label `user`.
- **F4:** "written requirements" no longer appears in `_lym/landing`.
- **F5:** the reed section is in alphabetical order, and the index entry no longer names the host.

Extra tool calls:
- `grep` of `docs` and `_lym/landing` for commit mentions: my context did not show the whole tree.
- `grep` for the old trial wording, plus `git log -1`: my context did not show the whole tree or the commit message.
- `grep` for `Neve` and references to the report in `docs`, `internal` and `cmd`: casing and cross-references elsewhere were not in my context.
- `lym board get kwinplace-retile-trial`: my context did not show that the referenced note exists.

I created no throwaway repositories.
