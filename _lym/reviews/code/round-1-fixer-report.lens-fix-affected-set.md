```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set check of the fix's change set.

Unchecked or partly checked:
- F2: I did not rerun the search for share-producing sites. My context shows `scopeInvocations` as the one setter, and all failing rows were updated.
- F4: partly checked. I did not read the vitest section of `countersdoc.go` to see whether it states the one-invocation farm rule that line 43 states for `pytest`.

Findings:

1. **MEDIUM**: F8's change to `PATTERN.md:6` left its twin stale.
   - `pattern/PATTERN-language-table.md:3` still reads "code only behind a kind a row names, one registry per concern", the exact wording the index line had before.
   - Line 22 of the same file reads "Rule: Code that a row cannot say as data sits behind a kind the row names."
   - The index line now says a counter kind is named by a tier, so the index and its background disagree.
   - The review said the background already covered counter kinds a tier names. It may do so further down, but these two statements do not.

2. **LOW**: F3 left one base assertion removed and unrecorded.
   - The base row "results trx on a command with no {args}" is still absent from `TestLoadConfig`.
   - The F3 summary names "the trx no-{args} refusal", and the fix restored only the three loading rows.
   - The declarations test always uses `command: "run {args}"`, so it does not cover that row.
   - The same `checkTierCounter` branch is still pinned by the junit no-`{args}` row, so no behaviour is uncaught.
   - No `Loosened-Check:` trailer or fixer commit records the drop.

F1, F5, F9: no further members found by the searches I ran.

Tool calls (no throwaway repositories created):
- `git diff` of `config_test.go` against base: my context held only fragments of the base rows.
- `git grep` for counter name lists with an `:!_lym` exclusion: failed on the pathspec.
- `git grep` for row-named-kind wording with the same exclusion: failed the same way.
- `git grep` for counter name lists, rerun: my context lacked the repo-wide sites.
- `git grep` for row-named-kind wording, rerun: my context lacked the `PATTERN` background.
- `sed` of the background's head plus a grep for pytest-only tier wording: neither was in my context.
