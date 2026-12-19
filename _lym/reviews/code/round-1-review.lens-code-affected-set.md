```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find what reads, asserts or describes it, and flag any of those the diff leaves wrong.

**Per change, the set I found:**

1. **`network.local_tcp` goes from deny to allow in `internal/tenting/agentpolicy/grants.yaml`.**
   - Covered: tenter v0.13.1's `cli/testdata/lym-agent/grants.yaml`. Its non-comment content is identical to lym's copy, so the pin test `TestAgentPolicy_MatchesTenterLymAgentTestData` holds.
   - Covered: the header list "What a session can still reach" gains its TCP bullet (lines 35-36).
   - Covered: the comment above `local_tcp` matches tenter `cli/command.go:580-583`, which refuses allow without the namespaces layer.
   - Covered: header lines 52-53 say a start without namespaces has no writable temp directory. They do not go stale. tenter already refused such a start through the `pts` grant (`cli/command.go:810`, policy line 327), so allow adds no new refusal.
   - Covered: the start paths in `shuttleengine/tenter.go` and `gatecli/redfirstcheckout.go` (`report.NotEnforced` warnings). A missing namespaces layer was already refused there, so nothing changes. A nested start shares the session's own network namespace and runs under the same policy, so it reaches nothing new across a trust boundary.
   - Covered: `internal/tenting/hostgitpolicy/grants.yaml` keeps deny. It is a separate policy, and the summary names that choice.
   - Covered: `pattern/PATTERN-tent-exits.md`, `PATTERN-strand-broker.md` and `PATTERN.md` say nothing about local TCP or the Landlock TCP layer. No PATTERN changes were declared, and none are needed.
   - **Not covered:** `docs/tenter-network.md:135` says "A tented program reaches no loopback, LAN or metadata address, since tenter's proxy vets every address." Under allow, a tented program binds and connects TCP on its own `lo`, so it does reach loopback addresses. Only the host's loopback stays closed, and the network namespace closes it, not the proxy. The diff edits the YAML block on this page and leaves this sentence wrong.
   - **Not covered:** `docs/hub-view.md:55` says "Only tenting keeps a run's agent from the server, since a tented program reaches no loopback address". The conclusion still holds, because the namespace keeps the host's `127.0.0.1` out. The reason it gives is now false.

2. **The network block in `docs/tenter-network.md` (line 41) changes to allow.**
   - Covered: `internal/tenternetdoc/tenternetdoc_test.go` parses the block with tenter's parser. It asserts the proxy and routes, not `local_tcp`, so nothing it checks breaks. The block now matches the shipped policy, as the page's merge instruction (lines 5-6) requires.

3. **`go.mod` and `go.sum` move tenter from v0.13.0 to v0.13.1.**
   - Covered: the module-cache diff of v0.13.0 against v0.13.1 shows only test files, the lym-agent test data, `docs/overview.md` and `tenter.Version`. That matches the decision record's "only the lym-agent fixture's network.local_tcp: allow and its escape test".
   - Covered: no code or doc outside `docs/research` names v0.13.0. The research reports record past runs on v0.13.0 and stay true as history.

4. **The test adds an assertion and a doc line in `internal/tenting/agentpolicy_test.go`.**
   - Covered: `tenter.LocalTCPAllow` exists in v0.13.1 (`tenter/facade.go:251`). The doc line states the new assertion.

5. **Commit message.**
   - Covered: there is no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed. The `Root-Cause:` trailer names the defect the diff removes: `local_tcp: deny` in the policy.

**Findings**

- **severity: LOW · class: consistency · location: `docs/tenter-network.md:135`**
  - Summary: the "What the block bounds" prose says a tented program reaches no loopback address. The block above it now sets `local_tcp: allow`, which opens the program's own namespace `lo`, and the namespace, not the proxy, is what keeps the host's loopback out.
  - Evidence: `docs/tenter-network.md:41` and `:135`; tenter v0.13.1 `internal/contract/contract.go:43-44` ("may bind and connect TCP ports on that interface").
  - Fix: say the program reaches no host loopback, LAN or metadata address, and name both fences: the proxy vets every address, and the program's own `lo` lies in its own namespace.

- **severity: LOW · class: consistency · location: `docs/hub-view.md:55`**
  - Summary: this gives "a tented program reaches no loopback address" as the reason tenting keeps an agent from the view server. Under allow the program reaches its own `lo`. The reason that still holds is that the host's `127.0.0.1` lies outside the program's network namespace.
  - Evidence: `docs/hub-view.md:55-56`; `internal/tenting/agentpolicy/grants.yaml:35-36`.
  - Fix: say a tented program reaches no host loopback address, since its `lo` lies in a network namespace of its own.

Tool calls:
1. grep of `pattern/PATTERN-tent-exits.md`, `PATTERN-strand-broker.md`, `PATTERN-hub-view.md`, the `tenternetdoc` test, the stencils, and a repo-wide search for "no loopback": I had not yet checked those PATTERN backgrounds or what the doc test asserts.
2. grep for prose saying a tent binds no TCP port or connects only to the proxy port: to find other text that depends on deny, which my context had not searched.

I created no throwaway repository.
