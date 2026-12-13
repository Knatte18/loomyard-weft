```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix round changed.

no findings

Traced:
- **`parsePiecerVerdict` fallback:** an empty `verb:` decodes to `""`, and `verb: |-` followed by `  respawn` yields `respawn`. A value with a colon and a space, or a `[...]` value, fails to decode and keeps its raw text. `verdict: null` or `~` becomes `""` and is still refused. A later unindented key line continues the current field. A file with no key line still returns the YAML error.
- **The new test row:** the parent's two red checks show it fails with the decode removed and with the key dedupe removed.
- **Comment, help and doc text changes:** no code behaviour changed. The `parked` kind matches `refuseByAct`, which writes `shedrun.StartParkedKind`.

One note outside my lens: the `resume.go` and `start.go` help texts dropped the earlier "cancelling or cancelled" example, and `parked` replaced it.

Tool calls:
- One grep for `StartParkedKind` in `ownercheck.go` and `shedrun`: my context did not show the code that writes the refusal, which the overview and help text describe.
