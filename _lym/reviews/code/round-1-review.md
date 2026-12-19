---
verdict: APPROVED
findings:
  - id: F1
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/tenter-network.md:135
    summary: The page's prose says a tented program reaches no loopback address, though its own block now sets local_tcp allow, which opens the program's own namespace lo
    fix: "In docs/tenter-network.md, replace line 135 with two lines: \"A tented program reaches no host loopback, LAN or metadata address through the proxy, since tenter's proxy vets every address.\" and \"`local_tcp: allow` opens TCP on the program's own `lo` alone, which lies in its network namespace and holds none of the host's loopback services.\""
  - id: F2
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/hub-view.md:55
    summary: The page gives a tented program reaching no loopback address as the reason tenting keeps an agent from the view server; under local_tcp allow it reaches its own lo, and the network namespace is what keeps the host's 127.0.0.1 out
    fix: "In docs/hub-view.md line 55, replace \"since a tented program reaches no loopback address\" with \"since a tented program reaches no host loopback address: its own `lo` lies in a network namespace of its own\", keeping the link on line 56."
---

The diff does what the amended entry asks.
`internal/tenting/agentpolicy/grants.yaml` parses equal to tenter v0.13.1's `cli/testdata/lym-agent/grants.yaml`, and its added comment lines are tenter's own text.
tenter v0.13.1 differs from v0.13.0 only in test code, that fixture, `docs/overview.md` and `tenter.Version`, as the v0.13.1 entry says.
The new assertion sits in `TestAgentPolicy_MatchesTenterLymAgentTestData` and nothing is embedded, as the "No test seam" entry says.

The claims in the policy comments hold against tenter v0.13.1's source.
`cli/command.go:580-583` refuses `allow` on a start without the namespaces layer.
A start that is neither nested nor namespaced was already refused through the `pts` grant (`cli/command.go:810`), so lym's start paths that tolerate a missing layer with a warning (`internal/shuttleengine/tenter.go`, `internal/gatecli/redfirstcheckout.go`) lose nothing they could start before.
A nested start counts the namespaces as provided and shares the outer session's network namespace under the same policy, so it reaches nothing across a trust boundary.
tenter's escape test pins the host's `127.0.0.1` refused with `ECONNREFUSED`.

The change description's claims hold against the diff.
The `two-way` door fits: the policy reaches a hub only through the operator's copy and approval, and a revert restores `deny`.

### [LOW] docs/tenter-network.md still says a tented program reaches no loopback address

**Location:** `docs/tenter-network.md:135`

**Issue:** The page's block now sets `local_tcp: allow`, which lets the program bind and connect TCP on its own `lo` (tenter v0.13.1 `internal/contract/contract.go:43-44`).
The closing sentence of "What the block bounds" still says it reaches no loopback address and credits the proxy alone, while the network namespace is the fence that keeps the host's loopback out.

### [LOW] docs/hub-view.md gives a reason that is no longer true

**Location:** `docs/hub-view.md:55`

**Issue:** The bound on the view server rests on "a tented program reaches no loopback address".
Its conclusion still holds, since the host's `127.0.0.1` lies outside the program's network namespace, but the reason it states is false under `allow`.

## Rejected

- Header lines 52-53 of `internal/tenting/agentpolicy/grants.yaml`, on a start without the namespaces layer: such a start was already refused through the `pts` grant, so the change makes the lines no less true.
- A nested start under `allow` reaching every port on the session's `lo`: it shares the outer session's namespace and policy, which the new header bullet names, so no trust boundary is crossed.
- Research reports naming tenter v0.13.0: they record past runs and stay true as history.
