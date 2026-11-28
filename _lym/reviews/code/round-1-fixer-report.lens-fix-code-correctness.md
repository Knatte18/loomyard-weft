```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checking the correctness of the code the fix changed (lens fix-code-correctness).

One finding:

- **LOW**, `internal/webstercli/acceptaudit.go`, accept-audit `Long`: "An edited friction note there clears as written; never restore it." is narrower than what the code does.
  - **Evidence:** `isKeptFrictionNote` keeps every changed records-side path that exists under the friction directory. That includes a new note the base commit lacks (test row `UncommittedFrictionNote`, `_lym/loom/friction/webster-master.md`, `write: "new"`, accepted).
  - **Effect:** the new note is the case where the restore step's "rm a path that commit does not hold" would delete it. A reader of "edited" after "clears when it is unchanged, absence included" could conclude a new note does not clear and remove it. The previous wording, "A changed friction note", covered it. The fix needs wording that covers new and edited notes, excludes deleted ones and fits the 2000-byte cap.

No other findings. What I traced in the shown code:

- **Deleted committed note:** it is not clean, `Lstat` returns not-exist, so it lands in `changed` and gets the restore step. `DeletedFrictionNote` would fail with the old code.
- **Mixed set:** only the record is restored and the note is named as kept. `MixedFrictionAndRecord` would fail without the refusal's kept-note part.
- **Callers:** both uses of the renamed function and the one caller of the four-value `splitRecordsSidePaths`, per the earlier grep, are updated.
- **Hub geometry:** the `FrictionDir` assertion would fail if the field were dropped. `TestWebsterGeometry` passed in tier 0.
- **`Lstat` failures:** an error other than not-exist is returned to both callers.

I made no further tool calls.
