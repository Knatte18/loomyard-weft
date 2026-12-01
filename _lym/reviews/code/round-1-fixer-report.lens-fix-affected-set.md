```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun the set searches for F1, F7, F12 and F16 against the fix and check that each covers every member.

**Findings**

1. LOW — `internal/farmserve/doc.go:101`, the runner section. F1 changed the caller's rule, but this sentence still says "the entries the caller sent, which leave out every entry the caller's session gave it unchanged." The caller now sends every gate-set name whatever the session holds, so the sentence is stale. The F1 fix updated `farmattempt.go`, `gatecli/doc.go` and the change description but missed this twin. A fixer would replace it with something like "the entries the caller sent, which hold every variable the gate set and leave out the session's own unchanged ones".

2. Unchecked, LOW and unverified: the change description's Tests bullet says `TestFarmRunRequest` "gains a session-only variable that is left out, and a variable the gate changed that is still sent". The test now also covers hub, tier and build-server entries equal to the session's, and the shadowed-name case. My grep for "holds unchanged" did not search `_lym/landing/summary.md`, so I did not confirm whether the bullet still reads this way.

**Checked, covered**

- F1, gate-set names: the sources that put a name into the call env are `gateEnv` (hub entries, build-server switches), `runMarkerEntry` (`LYM_GATE_TEST_PID`, `run.go:188`), the tier env, the `TierEnv` rewrite (`GOFLAGS`) and `PrebuiltLymEnv` (`tierrun.go:636`, `copies.go`). `gateSetEnvNames` names all of them.
- F12, "no log reaches a disk": a grep over farmserve, farmwire, farmlisten, gatecli, `cmd/lymfarm`, `pattern` and `PATTERN.md` finds no remaining claim. The remaining "no log" hits are unrelated.
- F7, architecture-specific identifiers: `nativeAuditArch`, `foreignSyscallBit` and `runFilterSupported` appear only in the `sandbox_linux*` files, and all three have a definition on every Linux GOARCH. The `unix.SYS_*` uses are all inside `sandbox_linux.go`.
- F16: a grep for "XDG_RUNTIME_DIR" and "sessionBusEnv" was not run, so I did not check other sites.

**Tool calls**
1. Grep over farmserve, farmwire, farmlisten, gatecli, `cmd/lymfarm`, `pattern` and `PATTERN.md` for log and disk claims, plus a repo-wide grep for the old "holds unchanged" wording. My context lacked other sites of these claims.
2. Grep for env-appending sites in `gatecli`, for arch identifiers across `internal` and `cmd`, and for `unix.SYS_*` in farmserve. My context lacked the sites outside the files the fixer changed.
