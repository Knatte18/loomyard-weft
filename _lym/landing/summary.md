# Ship the agent tenter policy and hold it to tenter's lym-agent test data

tenter's escape tests run against its copy of the agent policy, `cli/testdata/lym-agent/grants.yaml`.
Until now that copy had nothing on this side to match:
the policy a task session runs under is the hand-written `_tenter/grants.yaml` in a hub's Bolt checkout, which the repository did not hold.
So a change to the agent policy could leave tenter's tests proving a different policy.

## What changes

- `internal/tenting/agentpolicy/grants.yaml` is the agent policy for a task session.
  An operator copies it into a hub's `_tenter/` and approves it with `lym tenter approve`.
  No code writes `_tenter/`.
- `internal/tenting/agentpolicy_test.go` (tier1) finds tenter's module directory with `go list -m` and parses both files with `tenter.ParsePolicy`.
  The version is whatever the build resolves, which is the `go.mod` version unless a replace directive overrides it.
  The test compares the parsed policies section by section and fails on any difference.
  A change to the agent policy therefore has to come with the same change in tenter, and a tenter bump that changes its copy has to come with the same change here.
- The `tenting` package doc and `docs/overview.md` name the shipped policy and the test.

## Design decisions

- **The repository ships the policy, and no code writes `_tenter/`.**
  lym had no generated grants to compare. The only policy tenter's tests can vouch for is one the repository ships.
  The operator still owns and approves a hub's `_tenter/`.
- **The files are compared as parsed policies, not as bytes.**
  Comments are ignored, so the header can describe lym's use of the file and differ from tenter's.
  The two `env` comments that differ:
  - tenter's copy says its caller sets `CLAUDE_CONFIG_DIR` in its copy of the file.
  - lym's copy says lym passes that variable to the started program itself, so the file sets none.
- **The test is tier1.** It runs `go list` to locate the module directory.
  tier0 tests spawn no processes.
  The tiers build with `-trimpath`, so the path can't be recovered from the source paths of compiled tenter functions.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
