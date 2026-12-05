Fixed: `TestClient/UnknownVerbIsRefused` in `internal/areaengine/client_linux_test.go`.
It used `window` as its unknown verb, but `window` is now a served verb.
It now sends `no-such-verb`, with the same assertions.
Committed as `fix: unknown-verb refusal test uses a verb the supervisor does not serve`.

Tier1 of `lym gate test --gate darn-write` now passes.

Left, not in the report and not caused by my edit: guard tier0 `internal/lymcwd` `TestEnforcement/tree-scan`
(`internal/lymcwd/enforcement_test.go:163`) reports banned tokens in `internal/areaengine/openbeneath_linux.go`.
I did not investigate it.
