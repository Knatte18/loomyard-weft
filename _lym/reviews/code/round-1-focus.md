---
round: 1
focus:
  - "Scope against the answer key: the decision record says the fix is the go.mod and go.sum bump alone with no loomyard code changes, yet the diff also touches internal/gitexec/runner.go, internal/tenting/missinglayer.go, internal/tenting/tenting.go, internal/tenting/hostgit_test.go and internal/fabricengine/broadhostgit_linux_test.go. Settle whether each non-module change is required by the v0.11.0 API or behaviour, or is scope beyond the record."
  - "internal/tenting/missinglayer.go and tenting.go lose about 50 lines: check that the removed code is really made redundant by tenter v0.11.0, and that no caller, error path or doc comment still depends on it."
  - "internal/fabricengine/broadhostgit_linux_test.go: check that the edited test still checks what its name says, that no assertion was loosened, and that the flipped subtest AnUnlinkedOrReplacedBinaryStartsWithEveryLayer named in the record exists and proves the replaced-binary start."
  - "internal/tenting/hostgit_test.go adds 41 lines: check test economy and whether it duplicates coverage that already exists, and whether it exercises the Confinement.Argv path in internal/claudecli/machine.go."
  - "go.mod and go.sum: check that the tenter version is v0.11.0, that go.sum has matching entries, and that no other module changed by accident."
  - "Commit messages and departures: check that any departure from the record's no-code-change decision is stated in a commit message."
---

Round 1 focus. The record's main risk is scope drift: it promises a go.mod/go.sum-only change, but the diff has code and test edits.
