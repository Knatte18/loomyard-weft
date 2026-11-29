```yaml
lens: fix-affected-set
outcome: reported
```

Task: check that the fix covers every member of each set-based finding (fix-affected-set lens).

Unchecked findings: none.

no findings

- **F1 (routes that outrank the neutral protocol keys):** I used the parent's repo-wide search and the fix diff already in context. `GIT_ALLOW_PROTOCOL`, `GIT_CONFIG_PARAMETERS` and the `GIT_CONFIG_COUNT` list are all handled. The one in-repo producer of a count list (`cmd/testtiming/census.go`) carries only `trace2.maxFiles`, which the filter keeps.
- **F2 (inherited overrides pinned by a test):** the re-executed child sets all three routes plus one non-protocol entry that must survive.
- **F3 (ways tests widen a transport):** every `ext::` and `127.0.0.1:1` site the search returned is consistent with the reworded bullet, as far as the matched lines and the earlier `protocol.*.allow` search show. The twin wording in `internal/gitkit/doc.go` does not contradict it.
- **F4 (claims in the change description):** both named claims are reworded.

Outside this fix: some test comments the fix did not touch still say git refuses the loopback URL with `connection refused`, for example `internal/fabricengine/landing_integration_test.go:58` and `internal/fabricengine/pushclasses_integration_test.go:30`.

Tool calls:
- `grep` for `ext::` and `127.0.0.1:1` in `.go` files: my context did not hold a fresh list of the origin sites for F3.
- `git diff` of `internal/gitkit/doc.go` and `gitkit.go`, plus a `grep` for `connection refused`, `GIT_ALLOW_PROTOCOL` and `file transport`: my context lacked the package doc text and the other places repeating these claims.
