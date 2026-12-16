```yaml
lens: interactions
outcome: reported
```

Lens: interactions. I checked the pairs of decisions that act on the same state, ran the failure and restart paths, and checked each acceptance criterion and constraint against the decisions it touches.

Pairs checked:
- D8 × D9 (policy directory written by approval; root step makes it once and installs the approved packages): held.
- D8 × D14 (pool read from the policy at every lease): held.
- D8 × D6 acceptance (keys command reaching `lym farm entry` in the container while D5 builds no `lym`): held only if the forced command is the re-executed helper; LOW, see F5.
- D9 × D10 (logon task runs the root step and installs packages accepted at approval): held.
- D9 × D16 (root step runs the operator's own `lym`, which D16 replaces by verified releases): held.
- D9 × D8 (wrapper runs the farm user's `lym` as the keys-command user, not as root): held.
- D11 × D8 and the Constraints (`peer start` under a strand records the serving mode): broken, F2.
- D11 × D12 (start makes keys; discovery makes per-peer keys under a cap): held.
- D12 × D13 (pending offer then approve; expiry may drop it between `join` and `approve`): held, named bound.
- D12 × D17 (no tailscale means the token flow): held.
- D12 × D10 (boot restart before tailscaled is up): broken, F4.
- D12 × D2/D3 route test (peer service speaks `farmwire`): F6.
- D13 × D16 and the existing `MakeOffer` (pin on the yes; offers carry the trusted key): broken, F1.
- D13 × D14 (later hub approval; caps per peer): held.
- D14 × throttle, D14 × handoff removal: held.
- D3 × D5 (moved farm-run tests need a job implementation without `gaterun`): broken, F3.
- D4 × D7 (scans cover the module, applying counterparts): held.
- D5 × D7 (tier variable, gate runs the module): held.
- D1 × D7 (replace and per-module `go.sum` provisioning): held.
- D15 × D11/D12: held.

Findings:

F1 — BLOCKING — D13 with D12, D16 and `lymrelease` today: the pin condition "pins no release key" clashes with lym's own-key default and with `MakeOffer`.
Evidence: the exploration found that `MakeOffer` refuses on a machine that trusts no release key, and that a machine with a key and no pin trusts its own key.
- A fresh farm machine with no key cannot make the offer D12 exchanges. D13 means its pin to arrive with the yes, which comes after the offer.
- A hub machine that holds the release key and pins none would, by D13's wording, pin the peer's key on the yes. That replaces its own trust root.

The record does not say which machine's key wins, nor that an offer may carry no trusted key before the yes.

F2 — MEDIUM — D11 against the Constraints and D8: under a strand, `lym peer start` records the serving mode, which today only the operator's `lym peer serve` sets.
Evidence: `refuseGrant` in `peercli/verbs.go` refuses `serve on|off` under a strand. The serving switch is in the record, and in farm-user mode in the policy that D8 now has written directly. The Constraints say no strand writes the policy. D11's bound ("grants nothing") does not cover switching a machine to serving, or to own-user mode.

F3 — MEDIUM — D3 × D5: the moved `tier1` farm-run tests cannot run lym's `gaterun`-backed job, and the record names no job implementation for module tests.
Evidence:
- D3's acceptance criterion says the existing `tier1` farm run tests pass unchanged in what they assert.
- D5 moves them into the module, which imports no lym package and builds no `lym`.
- A stand-in job in module tests would stand in for a repository module's output, which PATTERN-test-stand-ins bars. The record is silent on both.

F4 — MEDIUM — D12 × D10: after a reboot, the peer service may start before tailscaled has addresses, and D12 binds only the addresses it read at start.
Evidence: D10's user unit and logon task start it at boot or logon. D12 says it "listens on … tailnet addresses alone, read from `tailscale status --json`", with no re-read or retry, so the restart path can leave discovery bound to nothing.

F5 — LOW — D6 acceptance × D5: the D6 criterion reaches "`lym farm entry`'s word `forward`", but module tests build no `lym`. The criterion should name the module's entry point run as a re-executed helper.

F6 — LOW — D12 × the D2/D3 route-test criterion: the peer service is a new `farmwire` speaker outside `farmlisten` to `farmserve`. The route test's allowed list in the D2/D3 criterion names only the moved packages, so the test would either flag the peer service or need it admitted. PATTERN-gate-farm's "only via" clause covers tier runs, so the admission should be stated.

Tool calls: none.
