Fixed both failures; `lym loom validate-plan --lens-review` now answers `ok: true`.

- `dependency-undeclared/4-tent-settings`: added `3-operator-refusals` under card 4's **After:**.
- `doc-go-unlisted/2-agent-cache-policy`: listed `internal/claudecli/doc.go` under card 2's **Uses:**.
  The card only has `operatorLaunchInTenter` pass a nil `home`, which changes nothing the package comment says, and no later card targets the file.

No failure left open.
