```yaml
lens: code-scope
outcome: reported
```

Lens code-scope — per change, the decision it traces to; per decision, the changes that build it.

Decisions (record's board entry under `## Goal`; no `Added after Discussion` entries in the record):
- G1: Provide a test seam that points tenter's approval store at a temporary directory without letting a sandboxed process redirect it in production.
- G2: Failing that, have the test remove the entry it wrote.

Changes → decision:
- C1: cleanup removing the entry (`os.RemoveAll(entry)`), `approvalEntryPath`, `crypto/sha256` + `encoding/hex` imports (`internal/creelcli/smoke_broker_test.go:243-249`, `:270-280`, `:10-11`) → G2.
- C2: constant `brokerApprovalStoreBeneathHome` and `MkdirAll(filepath.Dir(store))` replacing the old literal path (`smoke_broker_test.go:69-70`, `:231-232`) → forced by C1 (C1 needs the store path to compute the entry).
- C3: doc-comment line on `approveTenter` and widened inline comment on the environment variable (`smoke_broker_test.go:222`, `:225-226`) → forced by C1 / C3's own reasoning (doc text only).

Decision → changes:
- G1: none.
- G2: C1 (with C2, C3).

Findings:

1. **MEDIUM, class `scope`** — `internal/creelcli/smoke_broker_test.go#approveTenter`: G1 (the preferred test seam) is not built, and G2 is licensed only "failing that", but the stated reason for falling back does not hold against the pinned tenter.
   Evidence: the commit message (e0b6c229) and `_lym/landing/summary.md` claim the store override is unexported so no seam can point the store elsewhere. Both overrides in the pinned tenter are package-level string variables that `go build -ldflags -X` can set even though unexported: `cli.approvalStoreForTests` (tenter `cli/command.go:160`, read by `approvalStore()` at `cli/command.go:901`, called from the approval `cli/approve.go:72` and the start paths `cli/command.go:500`, `:783`) and `approval.StoreForTests` (tenter `internal/approval/store.go:26`, read by the `CheckApproval` facade, `tenter/facade.go:295`). Every process in this test that reaches the store runs the binary `lymbin.Build(t)` builds (the pane-typed approve and the host runner's tented starts). lym already supports stamped test builds: `lymbin.BuildWithLDFlags` (`internal/testkit/lymbin/lymbin.go:333`), used with `-X` at `internal/reedcli/smoke_switchseed_test.go:35`. A stamped binary exists only in the test; a production binary has no environment variable or flag that redirects the store — matching G1's condition.
   Unverified: whether the store directory can sit under a temp root the fitted policy grants read-only so that tenter's `CheckApprovalStore` accepts it, and whether the stamped build's cache key and build time fit the test budget.
   Fix: build lym in `newBrokerHub` via `lymbin.BuildWithLDFlags` stamping `github.com/Knatte18/tenter/cli.approvalStoreForTests` and `github.com/Knatte18/tenter/internal/approval.StoreForTests` to a directory from `t.TempDir()`, point `approveTenter` at that store, and drop the home-store entry removal; if that proves infeasible, correct the commit message's/summary's "no seam" claim to the true reason the fallback was taken.

Tool calls:
1. Grep of tenter's `cli/` and `tenter/` for the store override's readers and of `lymbin` for `BuildWithLDFlags` — to confirm an ldflags seam reaches every store lookup; inherited context had the variables but not all their readers or the helper's signature.

No throwaway repositories created.
