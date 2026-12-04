```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that were fixed as proposed (F1, F3, F4).

**Findings**

- **LOW** — `internal/farmwire/pairing.go`, the new `TestToolchainsFlag` const (F1's proposal).
  - `farmwire` holds the cross-build contract: `pairing.go`'s header says it declares what a start script relies on, and `doc.go:104-105` and `pairing_test.go:141` freeze `SwappedFlag` and `SlotsFlag` because builds pass them to each other.
  - `TestToolchainsFlag` is a test-only flag, passed between a test binary and the same build's server, and no frozen-flag row covers it. A reader of `farmwire` may take it for a frozen contract, and the file header's wording is now slightly off.
  - Its doc comment is accurate, and the other `-test-` flags stay literals as the review said. No breakage follows, only a stale framing in the file header.

- **LOW** — the new `TestStoreToolchainWaitsForAnotherServersKeepOnTheSameParent` in `internal/farmserve/toolchainstore_test.go` (F4's proposal).
  - The proposal asks for an assertion that nothing happened. It does that with a fixed `time.After(200 * time.Millisecond)` grace, which `testing`'s "never a fixed real-time wait" rule flags.
  - The pass path is deterministic: while the lock is held, the staging file stays and `done` never fires. A broken lock fails fast, as the red-check showed.
  - The broken-lock failure surfaces as the poll deadline ("did not unpack within the deadline", 10s), not as the "returned while lock held" message. That is because storeToolchain finishes and removes staging before the poll sees the file. It is slow but still red.
  - The goroutine calls `distributionStream(t, …)`, whose `mustDo` may call `t.Fatal` off the test goroutine, though only if the in-memory tar fails.

No finding on F3's proposal. `options` sets `ToolchainParent` to `dir`, so the serving `Run` holds `dir`'s live lock shared. The red-check broke the hold and the row failed at `serve_test.go:422`, and the post-`Run` `TryAcquireWriteLock` correctly expects the lock to be released.

**Throwaway repositories created:** none.

**Tool calls**
1. `sed` on `internal/farmwire/doc.go:92-112` and `internal/farmwire/pairing_test.go:136-150`: to see whether `farmwire` documents its flags as frozen. My context lacked both.
