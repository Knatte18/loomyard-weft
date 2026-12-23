---
round: 1
focus:
  - "internal/gitexec (gitexec.go, repoconfig.go, doc.go, removed freeze.go and its tests): do the overrides of the hooks directory, core.fsmonitor and config-named programs still apply on every git invocation path, with the same argument, environment, error and process behaviour as outside a tent, and is each still covered by a test?"
  - "Each protection the record's Rules section keeps (the list in docs/research/llm-code-run-unconfined.md, including worktree config key refusal, GOTOOLCHAIN=local, -mod=readonly and VS Code opening with no trust recorded): did any removed code or removed test carry one of them?"
  - "lymnet/farmlisten (peer_linux.go, peer_other.go, socket.go, repin.go, the new socketmessages_test.go, the removed tentpeer tests) and internal/creelengine (server.go, peer_linux.go, machineinbound.go, crossmachine.go, receive.go, reply.go): after the tent checks went, are the peer-identity, sender-placement and refusal checks that apply outside a tent unchanged, and did tests of those behaviours go with the tent tests?"
  - "internal/githubclient (transport.go, credentialdir.go, token.go, githubclient.go), internal/gitrepo/merge.go, internal/fabricengine/spawn.go and internal/shuttleengine revival/transcriptread.go: does each command keep its outside-a-tent branch exactly, with no other behaviour change and no parameter, field, seam or helper left that existed only for the tent route?"
  - "Removed and edited tests across the diff: did a deleted case or a loosened assertion cover behaviour that survives, and does each edited test's name and comment still match what it checks?"
  - "Retired config keys (creel.tented_slack_daily_bytes, shuttle tenting): does a config in any layer that still sets them load, and is this pinned by a test where one existed before?"
  - "Docs, PATTERN entries, package docs, stencils and command help, searched beyond the words tent/tenter/tenting (for example sandbox, proxy, freeze, host git, unwrap, byte budget, container): does any passage still describe removed behaviour or name a removed symbol, file or pattern, and did the rewrites of overview.md, PATTERN-gitrepo-client-boundary.md, PATTERN-agent-addressing.md and PATTERN-cli-cobra.md drop a rule that holds without tenting?"
---

Seed focus for round 1. The diff is three commits, almost all deletion, so the main risks are a
protection or an outside-a-tent behaviour removed along with the tent code, and leftover prose or
plumbing. A first word search for tenter, tented and tenting outside the research records turned up
design drawings, the retired config keys and their test, and a docs-link test exemption.
`internal/autorunfiles` is still imported by `internal/landingshed`.
