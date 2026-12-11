```yaml
lens: code-affected-set
outcome: reported
```

Task: code-affected-set lens. For each change in the diff, find everything outside the changed lines that calls, reads, asserts or describes it, and report each item the diff leaves wrong.

**Per change, the set found, covered or not**
- **New key `gate.farm.transport`** (keynames.go, config.go, template.yaml):
  - `ConfigSpec` category and its doc: covered.
  - `gateslot/doc.go` machine-key list and key description: covered.
  - `docs/overview.md` gate key list: covered.
  - Test fixtures `templateDefaults` and `TestRereadListenerConfig`: covered.
  - Existing hubs with no key: the template default is filled in memory (`configengine/config.go` load doc). Covered.
  - template.yaml's own comment names `farm.ssh` in short form, while the other template comments name keys in full. **Not covered** (finding 1).
- **`farmCandidates`, `newFarmPairing` and `pickListenAddress` signatures:** callers in farm.go, farmssh.go and pair.go, and the tests `TestFarmCandidates`, `TestNewFarmPairing` and `TestPickListenAddress`, are all updated. Covered.
- **`listenerDrainCause` signature, and `DrainForwardMoved` / `ListenForwardUnset`:** the caller in `runFarmListen`, `TestListenerDrainCause`, the farmcore tests and farmdoc.go's drain and refusal lists are all updated. Covered.
- **New `forward` key in the state record and status:**
  - `farmStatusOf`, farmdoc.go's status paragraph, the farmlisten doc.go state-record paragraph, docs/gate-farm.md, `TestFarmStatusOfARecord` and `TestDownReason`: covered.
  - The `lym gate status` help text in internal/gatecli/status.go:31 lists the farm object's fields and omits `forward`. **Not covered** (finding 2).
- **Setup script authorize line** (`restrict` becomes `restrict,port-forwarding`, with an sshd keepalive):
  - docs/gate-farm.md setup list, farmdoc.go setup paragraph, the `farmSetupScript` doc, `TestRenderFarmSetupScript` and `TestWriteFarmMachineSetup`: covered.
  - No other doc still says "no forwarding". The one other hit, docs/research/gate/septim-farm-study.md:75, is a dated study, not a description of current behaviour.
- **New process-spawning loop `keepForward`** in internal/farmlisten/forward.go:
  - pattern/PATTERN-daemon-wakeups.md's "What counts" list names every farm loop but not this one. **Not covered** (finding 3).
  - The guard's declared list in cmd/lym/daemonwakeups_test.go:76-77 needs no entry: the loop has no ticker and no sub-second literal.
  - PATTERN-child-processes: spawn logged, waited on, count-capped, Warn once per episode. Covered.
- **Dial-out clause in PATTERN-gate-farm:** the background is updated; the PATTERN.md entry text still holds. Covered.
- **Declared PATTERN changes:** the directive declares none, so nothing to check.
- **Commit messages and departures:** neither commit carries a trailer, and none is needed. The message claims match the diff.

**Findings**

1. **BLOCKING · consistency** · internal/gateslot/template.yaml:89
   - The new `transport` comment names a config key as `farm.ssh` instead of in full as `gate.farm.ssh`, which violates PATTERN-config-key-names.
   - Evidence: template.yaml:89. The same file's other comments name keys in full, such as `gate.tiers.&lt;tier&gt;.diff_only` (line 18) and `gate.inert_paths` (line 27). Rule: PATTERN.md:23.
2. **LOW · consistency** · internal/gatecli/status.go:31
   - The `lym gate status` help lists the farm object's fields (address, live, bind_cause, socket_cause, farms) but not the new `forward` object that `farmStatusOf` now adds.
   - Evidence: status.go:31 against internal/gatecli/farm.go:446-453.
3. **LOW · consistency** · pattern/PATTERN-daemon-wakeups.md (the "What counts" list, beside the farm listener entries)
   - The farm listener's new unbounded, process-spawning loop `keepForward` (internal/farmlisten/forward.go) is not listed, while every other farm loop is (dial loop, accept loop, drain wait, handoff).
   - The background says such a loop is caught by review.
   - Evidence: PATTERN-daemon-wakeups.md, the farm entries around its lines 146-173, and the Guard/Bound section.

**Tool calls**
1. grep for stale "restrict"/"no forwarding" wording, the wakeups guard's farmlisten entries, status-field docs and dial-out wording: the manifest held none of these outside the diff.
2. grep for docs naming `farm.ssh`, other "forwarding" mentions in gatecli, and a read of the status.go help: the status help and other key lists were not in context.
3. grep for a PATTERN-config-key-names background and its scope: not in the manifest.
4. grep of template.yaml for how its comments name keys: the template's existing convention was not in context.

I created no throwaway repositories.
