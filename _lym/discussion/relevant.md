# Relevant files

- `pattern/PATTERN-test-speed.md` — tiers, test count, cost baseline and redundancy report rules the cut must hold
- `pattern/PATTERN-test-stand-ins.md` — which stand-ins go and which stay as standing fakes
- `pattern/PATTERN-fabric-core.md` — fabric rules live in `fabriccore`, the engine holds broad flows only
- `pattern/PATTERN-landing.md` — the landing queue rules Finalize's moved choices follow, and the one PR resolver
- `pattern/PATTERN-leaf-packages.md` — where the `landingcore` leaf section goes
- `pattern/PATTERN-loom-core.md` — the core-plus-builder-cap model a sibling package follows
- `docs/research/no-fake-other-modules/loom-landing.md` — inventory rows of `landingshed`'s and `pairteardown`'s stand-ins
- `docs/research/no-fake-other-modules/fabric-batten.md` — inventory rows of `fabriccli`'s and `gitrepo`'s stand-ins
- `internal/landingshed/pullrequestmode.go` `ResolvePullRequest` — the PR resolver that stays in `landingshed`
- `internal/landingshed/finalize.go` — Finalize's choices to move; on the file-length ratchet
- `internal/fabricengine/builderbudget_test.go` — the builder cap model
- `internal/testkit/scankit/buildercalls.go` `RequireFixtureBuilderCap` — counts `hubforge` and `gitkit` call sites only
- `cmd/lym/filelength_test.go` — the file-length ratchet listing `finalize.go`, `destroy.go` and `pushclassified.go`
- `internal/hubforge/hub.go` — imports `fabriccli` and `gitrepo`; with its deps it reaches `landingshed` and `pairteardown` too, so their hub rigs are external test packages
- `internal/gitrepo/pushdestination.go` — the push-remote choice and tracking ref D3 moves into a pure function
- `internal/gitrepo/push.go` — the push error classifiers D3 moves into pure functions
- `internal/parentlock/store.go` `ProcessAlive` — a queue member's liveness, which the batch flow meets with the test process as owner
