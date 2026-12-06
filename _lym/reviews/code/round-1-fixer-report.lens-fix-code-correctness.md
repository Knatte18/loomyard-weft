```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the fix's code changes through the fix-code-correctness lens.

The fix changed only comment lines. It added no function, branch, signature or test, so there is nothing to run step by step. No caller can break, and no test was added that needs a red-check.

- `internal/areaengine/session.go`: the `SessionPlaces.Bolt` doc comment now says "the stencils" and splits into two sentences. The `Bolt string` field is untouched.
- `internal/areacli/session.go`: the `hubWideRoles` comment now gives the prime's current reason over two lines. The `hubWideRoles` slice is untouched.
- `lym loom lint-comments` and `go vet` on both packages passed after the last edit.

The fix needs no code or test correctness change, so I have no findings.

No further tool calls made; my context already held every changed text.
