```yaml
lens: fix-affected-set
outcome: reported
```

Task: fix-affected-set lens on the F1 fix, checking that every member of its sets (sites to warn from, wording about the empty list) is covered.

Unchecked findings: none. F1 is the only finding, and I reran its search.

no findings

- The three surfaces the ruling names are covered: `begin-batch`, `recover-batch` (the paths after a spawn or attach) and Weaver's `runBatch`. The search shows no other caller of `CheckRenameTooling` or `renameToolRefusal`.
- `recover-batch`'s `rechecked` envelope carries no warning. That path starts no batch, so none is due.
- The wording sites F1 names (`template.yaml`, `doc.go`, `docs/python-hub.md`, `loom-plan-spec.md`) are all updated. No other tracked non-test, non-research site in the search says an empty `language.rename_checks` list runs no check without the warning.

Tool calls:
- One `git grep` for the rename-check key, the refusal and its callers, and the "runs no check" wording across tracked files. My context held only a truncated, narrower search.
