---
round: 1
focus:
  - "`pattern/PATTERN-tent-exits.md` (Network section and both `Held by` lines) against `internal/tenting/agentpolicy/grants.yaml` and its tests: the `deny_body` bullet and the `TestDocPolicyLoads` and `TestAnthropicRouteBodyGuard` citations are gone. Does every rule that describes something the tree still ships remain stated, does each remaining rule still have a test that holds it, and is each rewritten claim about the trusted routes true of the shipped policy and of a hub's policy?"
  - "Passages that pointed to `docs/tenter-network.md` for content: the `ErrNoTentRoute` message in `internal/githubclient/transport.go`, the Network rule of `PATTERN-tent-exits`, the tent paragraph of `docs/overview.md`, `docs/hub-view.md`. With the document gone, can a reader still tell what \"the policy's `network` section\" and its GitHub API route are and how to carry out the way forward, and are the rewritten sentences true?"
  - "Commit 459652443 (`fix: write test executables with no fork holding them open`, no body): check it against the record's scope and the commit-message and departure rules, whether it fixes the root cause of the failure it names, and whether other sites of the same kind are left."
  - "The sandbox tent gate removal (`internal/sandboxhub`, `internal/sandboxcli`, `internal/strandbroker`): does the cut stop at the tent judge the record names, with the permit, flag checks and config write rules unchanged (including the rows on the tenting key in `TestJudge`)? Do any help text, doc comments, docs, PATTERN entries, contracts or stencil passages still say or imply that a sandbox write depends on the sandbox's tenting?"
  - "Completeness and over-deletion around `internal/tenting`, `internal/machinesetup` and `internal/testkit`: is any symbol, helper, dependency or doc sentence now used only by the removed parts (restore measurement, kernel items, network document) still present, and was every deleted export free of users outside tenting? The record asks the change description to name what was kept because something else uses it."
  - "The new `docsLinkAllowlist` entry in `internal/lymcwd/docslink_test.go`: check it against the allowlist's own comment (every entry names its owning task; entries are breaks to fix) and the Loosened-Check line that records it."
---

Seed for round 1. The diff is mostly deletion, so the entries point at what survives the cut.
The `tenter` module and tenting itself stay in the tree; this task removes the machine side only.
