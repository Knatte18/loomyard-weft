```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced each function and branch the diff changes with a concrete input.

**Branches traced:**
- **The new `local_tcp` assertion in `TestAgentPolicy_MatchesTenterLymAgentTestData`** (`internal/tenting/agentpolicy_test.go:46-48`):
  - With `allow` at HEAD, the check passes and the test moves on to the whole-policy `reflect.DeepEqual`. Ours and tenter v0.13.1's data parse equal once comments are stripped, so the test returns with no error. Correct.
  - On the base tree, the value is `deny` against tenter v0.13.0's `deny`. The assertion's `Errorf` fires once, the DeepEqual still matches, and no section error stacks on top. The failure is reported once and named. Correct.
  - With `local_tcp` empty or unset, `tenter.ParsePolicy` refuses first (`internal/grants/sections.go:263-269`), so `parsePolicyFile` stops on `Fatalf` before the new branch runs. No silent pass. Correct.
  - If tenter's data were `allow` and ours `deny`, both the new assertion and the network-section error would fire. That is two messages for one cause, but each names the cause, so nothing is misreported. Correct.
- **The policy value `network.local_tcp: allow`** (`internal/tenting/agentpolicy/grants.yaml:472`):
  - A start that is not nested and lacks the namespaces layer is refused with exit-refused and a way forward (tenter `cli/command.go:580-583`). Before that, the `pts` grant already refused such a start (`command.go:810`). Lym's `checkOf` maps that refusal to `ErrRefused` with tenter's output (`internal/tenting/tenting.go`, `checkOf`). No swallowed error. Correct.
  - A nested start counts namespaces as provided, so it passes and gets `TCPUnfenced` (`internal/grants/sections.go:152`). Its program shares the outer session's `lo`, which is the same session's loopback. This matches the policy header's new bullet. Correct.
  - A full start gets its own network namespace with `TCPUnfenced`: it can bind and connect on its own `lo`, the proxy port included. The host's `127.0.0.1` stays unreachable, as tenter's escape test pins with `ECONNREFUSED`. Correct.
- **The docs block's `local_tcp: allow`** (`docs/tenter-network.md:41`): `tenternetdoc_test`'s `loadDocPolicy` parses it with tenter's parser, and `allow` is a valid value. Correct.
- **The `go.mod` and `go.sum` bump** to v0.13.1: the `/go.mod` hash in `go.sum` equals v0.13.0's. That fits the module diff, which shows tenter's `go.mod` unchanged and only test code, test data, docs and the `Version` constant changed. Correct.

**Findings:** none.

**Tool calls:** none; my inherited context held everything the procedure needed. I created no throwaway repositories.
