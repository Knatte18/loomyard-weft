```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F1–F3 change set agrees with its surroundings and covers each finding's full set.

Sets left unchecked: none.

**LOW**: `_lym/landing/summary.md`, Design decisions, "A fixer that was lost and retried counts too."
- The sentence is now too broad.
- A fixer whose spawn failed is also marked lost and replaced (`resumeFixers`: "A fixer with no live strand is lost"). It has no `Record`, so the new loop in `internal/weaverengine/run.go` does not count it.
- The bullet's first line ("whose strand was recorded as started") is correct. The last line needs the same qualifier, e.g. "A lost fixer whose strand had started counts too."

Checked and in agreement:
- **F1:** the `Full log: ` assertion in `requireSpentFixersStop` and the `spentFixersCause` doc comment agree with the change.
- **F2:** `internal/weaverengine/doc.go:65` ("how many fixers ran") still holds, and the expected counts 3 and 4 are unaffected.
- **F3:** the grep found no other comment carrying the old "who acts" wording.

Tool calls:
- grep for `spentFixersCause` and the fixer-count wording in `internal`, `docs`, `pattern` and `manual`: my context did not show the doc and caller mentions outside the edited files.
- grep for `RenderVerifyGateFailure`, "who acts", "spent ladder" and "log path" in `internal` and `docs`: my context did not show twins of the F1 and F3 wording elsewhere.
