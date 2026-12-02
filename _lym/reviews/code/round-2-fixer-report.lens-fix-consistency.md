```yaml
lens: fix-consistency
outcome: reported
```

No findings.

The change set agrees with its surroundings:
- `spec.RowName = r.name` in `internal/loomshed/samplersession.go` follows the `RowName` doc at `internal/shuttleengine/spec.go:126-129`. The producer's name is the row's name, and the new test row pins it as `NameSamplerSession`.
- The new Sampler-Session bullet and the `accountenv_test.go` sentence in `_lym/landing/summary.md` match the code and the review's fix text.
- `internal/samplerengine/doc.go` and its `SessionSpec` tests say nothing about the row name, so they hold. `SessionSpec` stays row-agnostic, as the review asked.
- I found no other row-spawned session that sets a role and no row name, apart from the ones the review already lists as not row-spawned.

Tool calls:
1. One `grep` over `internal/samplerengine`, `docs/reference/claude-accounts.md` and `internal/shuttleengine/spec.go`, plus a `sed` of `spec.go` lines 120-130. I needed it to see whether the sampler docs or the `RowName` field doc carry a twin of the change. My context did not hold those files.
