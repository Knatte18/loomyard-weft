```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covered every member of each set-shaped finding (fix-affected-set lens).

Unchecked findings: none. F2 is a single line, not a set.

no findings

- **F1** (the set is the fields of `alphabetCode`): the test checks `displayName`, all six function fields and the conditional `rejectedBodyWay`. The remaining field, `namesRejectedBodies`, is a bool whose false value is valid.
- **F3** (the set is the sites printing a raw alphabet id in a finding): `handle.go:465` was the only such `Detail`. The other hit in a message is the registry-gap panic in `alphabet.go`, which is not a finding and rightly prints the id.

Tool calls:
- One grep of non-test `planglyph` and `planparser` code for language values formatted into messages, because my context did not show all the message sites.
