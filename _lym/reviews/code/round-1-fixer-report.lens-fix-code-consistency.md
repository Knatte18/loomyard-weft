```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the F1–F5 change set against its siblings and the sets each finding covers.

Sets left unchecked: none. I reran the searches for F2, F4 and F5, and for the `OutsideTenter` / "outside tenter" key behind F1 and F3. No caller, test, doc or cross-reference was missed.

no findings

Calls made, each a repository-wide search my context lacked:
1. `git grep` for switch-change and `TentingChanged` wording (F5 set): the context held searches over docs and `doc.go` only.
2. `git grep` for revival and replay "inside tenter" wording (F4 set): same gap.
3. `git grep` for `AllowRawTmux`, `strandbroker.Spec` and `TranscriptCopied` (F2 field-mirroring sites): the context searched only `internal/strandbroker`.
4. `git grep` for "kept outside" and `OutsideTenter` (F1/F3 set): no repository-wide search was in context.
5. `git grep` for a reflection or field-coverage test over the broker's `Spec`, and for `shuttleSpecOf` in `loomcli`: context lacked that file. No such test exists, and the host mapping leaves `OutsideTenter` out, as F2 asked.

No throwaway repository was created.
