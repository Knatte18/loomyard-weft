```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal. I challenged the reviewer's proposals the fixer carried out as proposed and found three cases where the proposal goes wrong.

**1. MEDIUM: dev mode refusing every POST breaks the path hand-off from `open` (from F2, against F11)**
- **Changed text:** D15 Bound says "A server in dev mode therefore refuses every POST". D3 says "`lym view open` hands its hub's path with a POST to the server's `/hubs` route".
- **The case:** while a dev-mode server runs, `lym view open --dev <dir>` in a hub the machine record lacks sends its POST to `/hubs`, and the server refuses it. That hub never reaches the picker, and `open` cannot land on it.
- **Why it matters:** D15 has `open --dev` "pass it on", and that hand-off has no working route.
- **What would close it:** an exception for `/hubs`, or a hand-off that is not a POST.

**2. MEDIUM: dropping a handed path that shares a recorded hub's shortname contradicts D4 (from F8)**
- **Changed text:** D3 says "its Bolt record reads a shortname no recorded hub holds; a path that fails is dropped". D3's acceptance says "a handed path whose shortname a recorded hub holds is dropped". D4 says "Two live hubs that read one shortname are both listed in the picker with their paths".
- **The case:** the operator works in clone B, whose creel daemon never ran here, of a hub whose clone A is recorded with the same shortname. `lym view open` in B hands B's path, and the check drops it. `/auth` then lands on `/h/<shortname>`, which serves A without any refusal. Every D9 action then runs in A's prime.
- **Why it matters:** D4 lists two same-shortname hubs and refuses the ambiguous URL, but this rule silently drops the second instead. That is the ambiguity F8 was raised to surface.
- **A smaller effect of the same wording:** a recorded hub's own path, handed by `open`, also fails the check. D1's fresh serve then never keeps it. That is harmless because the record lists it anyway, but the wording is wrong.

**3. MEDIUM: turning `gate.farm.enabled` off and on does more than the new D8 says (from F5)**
- **Changed text:** D8 says the farm switch writes `gate.farm.enabled`. Its rationale says "off keeps every run of the hub on this machine and on lifts a disabled farm".
- **Evidence:** `internal/gatecli/farmdoc.go:128` says a drain starts when "`gate.farm.enabled` turning false". Line 127 says the listener "refuses new leases and ends once its active runs have". Line 153 says "With the farm on, a `lym gate test` call in a hub starts the listener unless one is live".
- **Effect of off:** runs already on the farm finish there. The listener then exits, so D8's per-machine rows, the throttle switches and D6's farm rows disappear, because they are drawn only from a running listener's record.
- **Effect of on:** the switch shows on, but the farm stays down until some hub runs `lym gate test`.
- **Why it matters:** D8 and its acceptance bullet state neither effect, and the rationale overstates what the switch does.

**Tool calls:**
- Read `internal/gatecli/farmdoc.go:100-160` to see what `gate.farm.enabled` turning false or true does to the listener. My context had only grep hits for lines 10, 85, 106, 128 and 152.
- Grepped reedengine, reedcli, beamcli and `docs/design/gui/spec.md` for `gate_host` and `farm.enabled`, to check whether reed's bar has its own farm switch that the new key would split from. My context did not show reed's farm field or the spec's switch lines.
