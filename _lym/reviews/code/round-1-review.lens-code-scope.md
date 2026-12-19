```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the decision that asks for it, and each decision to the changes that build it.

**Changes and what each traces to**

- **C1** — `internal/tenting/agentpolicy/grants.yaml`: `network.local_tcp: deny` becomes `allow`, with the network comment and the new header bullet about the session's own `lo`.
  - Traces to the Goal (a tented start binds and connects on loopback so C# tests run).
  - Also traces to the entry "Bump to tenter v0.13.1 carrying only the local_tcp fixture change", which asks to copy that fixture into the file.
  - The copy holds: lym's policy and tenter v0.13.1's `cli/testdata/lym-agent/grants.yaml` show no difference outside comments. The added comment lines are the same text tenter v0.13.1 added to its fixture (the `diff -r` of the two module versions).
- **C2** — `go.mod` and `go.sum` move tenter from v0.13.0 to v0.13.1.
  - Traces to the v0.13.1 entry ("this task bumps go.mod to v0.13.1").
- **C3** — `internal/tenting/agentpolicy_test.go`: a new `ours.Network.LocalTCP != tenter.LocalTCPAllow` assertion in `TestAgentPolicy_MatchesTenterLymAgentTestData`, and a doc-comment line saying so.
  - Traces to the v0.13.1 entry ("adds the red-first assertion").
  - Also traces to the entry "No test seam: the fault is in policy data the red-first overlay never swaps" ("Land with the new local_tcp assertion in TestAgentPolicy_MatchesTenterLymAgentTestData … embed nothing"). The diff embeds nothing, which matches.
- **C4** — `docs/tenter-network.md`: the YAML block's `local_tcp: deny` becomes `allow`.
  - Forced by C1. Operators merge this block's `network` entries into the shipped policy, so leaving `deny` there would restore the denial on merge.

**Decisions and the changes that build them**

- **Goal**: the fix lets a tented start bind and connect on loopback for the language rows that need it, at least C#, without opening other local TCP. Built by C1, with C2 and C3 supporting it.
  - The opening covers the whole policy, not one language row. The parent's entry "Loopback through tenter's lym-agent fixture at v0.15.0" settles that: it says the fix is `network.local_tcp: allow` in the shipped agent policy, which under the namespaces layer opens only the tent's own loopback. That entry wins over the Goal's wording, so this is not a scope gap.
- **"Loopback through tenter's lym-agent fixture at v0.15.0"**: replaced by the v0.13.1 entry. The diff correctly makes no move to v0.15.0, and the policy-wide allow from this entry still holds.
- **"Bump to tenter v0.13.1 carrying only the local_tcp fixture change"**: built by C1, C2 and C3. The range is one commit (`0853e0ace`), as the entry asks.
- **"No test seam"**: built by C3. Nothing is embedded.

**Findings**

None. Every change traces to a decision or is forced by one, and every decision has a change that builds it.

Tool calls: none; everything needed was already in the inherited context. I created no throwaway repositories.
