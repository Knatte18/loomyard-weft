```yaml
lens: fix-consistency
outcome: reported
```

No findings.

The change set agrees with its surroundings:
- The preamble outcome and the index outcome in `docs/research/README.md` read the same, and neither names a task slug.
- The `doc.go` sentence about a root-mode start and a kept-version send matches the repair in `serve.go:448` and the `storeToolchain` kept branch.
- The `storeToolchain` doc comment now matches the fallthrough code.
- The `openToEveryUser` symlink skip applies to the `serve.go:448` start repair too, since it shares the function.
- No test or other text expects the old `storeToolchain` error return or the old "could not be kept" refusal for a kept copy.

Observation, not a finding: `doc.go:160` and the line after `doc.go:163` do not say that a kept copy that cannot be opened is replaced by the sent one. The rubric does not count a further improvement the review never asked for.

Tool calls:
1. `grep` for `openToEveryUser` and the refusal wording across `internal/`. I used it to find other callers and twin text, which my context lacked beyond `provision.go`.

Throwaway repositories created: none.
