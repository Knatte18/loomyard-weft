# Record why tented .NET restores pass the 16384 session_bytes budget

The shipped agent policy caps what one tented start sends to untrusted hosts at `session_bytes: 16384`.
On 2026-12-18 tenter reported overruns of about 16.7 KB during a run on the C# sandbox hub, and the run kept going.
The proxy's event log shows that every such overrun is a tented .NET restore, never a Claude Code session:

- a restore opens 16 tunnels to `api.nuget.org` at once, and each sends about 1.9 KB,
  so it sends about 31 KB before its first package request;
- a tented Claude Code session sends about 2 KB to untrusted hosts, and at most 4.2 KB in the log's 52 sessions.

The overruns did no harm in that run, because the host's NuGet cache already held every package the restore needed.
A restore that has to download a package would fail under that budget.

This change records that basis:

- `docs/tenter-network.md` gains a bullet under "What the block bounds" giving those figures,
  and saying that a `session_bytes` below them cuts every restore;
- the preamble of `docs/research/trial-step3-rer-1b9c97-decisions.md`, the study that reported the overruns,
  and its entry in `docs/research/README.md` now name the restores as their cause.

## Design decisions

- The budget itself is not changed here.
  `TestAgentPolicy_MatchesTenterLymAgentTestData` requires `internal/tenting/agentpolicy/grants.yaml` to match tenter's lym-agent fixture
  at the tenter version `go.mod` requires.
  The first tenter release whose fixture sets `session_bytes: 1048576` is v0.16.0.
  That fixture also carries the per-hub agent cache policy, whose `${agent_cache}` placeholder needs lym code to fill and create it.
  The budget therefore reaches the policy with the change that moves `go.mod` to v0.16.0 and adds that code.
- This is a docs-only change, so it adds no test.

## Merge danger

**Door:** two-way
**Blast radius:** docs
