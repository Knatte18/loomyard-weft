```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, tracing the diff's changes to the goal points in the decision record.

**Decisions.** The record has no plan, no `Added after Discussion` entries and no Rulings. Its goal points:
- **G1.** The SSH transport is an option beside the direct dial, never a replacement. A machine that takes inbound connections keeps the direct dial as today.
- **G2.** The caller keeps an SSH session to the farm machine with a reverse forward (`ssh -R`) of a port on the farm's loopback to the listener, so the caller needs only outbound SSH.
- **G3.** The farm server is told to dial that loopback port.
- **G4.** A hub opts in per machine with `gate.farm.transport: ssh` on the machine layer, and the direct dial stays the default.
- **G5.** The SSH session's life follows the listener's.
- **G6.** A dropped session reconnects as the farm's dial loop does today.

**Per change**
- **C1.** The `gate.farm.transport` key: `FarmTransportKey`, `FarmTransportDirect`/`FarmTransportSSH`, `OverSSH`, the decode check, Machine category, `template.yaml` `transport: direct`, `gateslot/doc.go`, `config_test` rows (`internal/gateslot/*`). Traces to G4 and G1.
- **C2.** `Forward`, `keepForward`, `runForward`, `setForward` and the `ForwardState` record (`internal/farmlisten/forward.go`, `run.go:92-93,128-136`). Traces to G2, G5 (it is started once bound and ends with ctx) and G6 (it waits from a second, doubling to `RedialBackoffCeiling`, and resets after a session that held, as `farmserve/dial.go:118-128` does).
- **C3.** The give-up after `forwardAttempts` and the drain through `drainingWithForward`. This is forced by a repository rule, not by the goal: PATTERN-child-processes says "A retry loop around a real spawn caps attempt COUNT". It departs from G6, whose dial loop never gives up. The constraint wins over the answer key, and `forward.go:82-84` and `docs/gate-farm.md` state the departure, so it is no finding.
- **C4.** `ssh -R` built by `farmForwardCommand` (`farmssh.go:340-358`), with `ExitOnForwardFailure` and the `ServerAlive*` keepalive. Traces to G2 and G6.
- **C5.** Under ssh, `farmCandidates` returns the farm machine's loopback port (`farm.go:355-357`), and `newFarmPairing` takes the `FarmConfig`. Traces to G3.
- **C6.** `awaitFarmForward` in `startFarmOverSSH` (`farmssh.go:474-478`). Forced by C5/G3, since the start script fetches from the candidates (`pair.go:798` `candidates=(...)`).
- **C7.** `ListenForwardUnset` refusal, `DrainForwardMoved`, `listenerDrainCause` forward argument, `startFarmListener` `ForwardDestination` comparison (`farmcore/listener.go`, `farm.go:118,181,321-323`, `pair.go:550-551`). Forced by G4 and G5: switching the per-machine key must restart the listener and its session.
- **C8.** Under ssh, a first pairing binds the listener to the caller's loopback (`pair.go:264-268`, `pickListenAddress` fallback). Traces to G2: the listener under ssh is reached only through the session, so it needs no network address.
- **C9.** The `forward` object in `lym gate status`, and the `DownReason` cases (`farm.go:446-453`, `state.go:137-141`). Forced by C2: PATTERN-refusal-way-forward needs a failing session's cause and way forward to be visible.
- **C10.** The setup script authorizes keys with `restrict,port-forwarding`, replaces an earlier line, and sets `GatewayPorts no`, `ClientAliveInterval` and `ClientAliveCountMax` (`farmssh.go:258-262,293-305`). Forced by G2: `restrict` refuses the `-R` forward, and the line is replaced so already-set-up farms gain forwarding. The farm machine's loopback binding comes from G2; the keepalive comes from G6, since a dropped session must free the port before the next one can bind. Forwarding applies to every key because one script serves every hub on the farm machine.
- **C11.** `docs/gate-farm.md`, `docs/overview.md`, `pattern/PATTERN-gate-farm.md`, the gatecli help and `farmdoc.go`, `farmlisten/doc.go`. Docs these changes make stale; forced.
- **C12.** Tests: `farmcore` rows, `forward_integration_linux_test.go`, `state_test` rows, gatecli `farm_test` rows, `TestFarmForwardCommand`. Forced by the changes they cover.

**Per decision**
- G1: C1 (default `direct`); the direct path is untouched apart from C10's shared script.
- G2: C2, C4, C8, C10.
- G3: C5, C6.
- G4: C1, C7.
- G5: C2, C7.
- G6: C2, C4, C10; C3 caps it under a repository rule.

**Findings:** none. Every change traces to a goal point or is forced by one, or by a repository rule. Every goal point is built.

Tool calls: none.
