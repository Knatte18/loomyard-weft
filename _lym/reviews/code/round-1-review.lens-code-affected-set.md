```yaml
lens: code-affected-set
outcome: reported
```

**Lens: code-affected-set.** Every change in the diff mapped to what calls, reads or asserts it, and whether the diff covers each.

**Changes and the set each one affects**
- **`renderStartScript`, `renderInstallProgram` and `renderFarmStartProgram` take `slots`.** Callers are `pair.go:617`, `farmssh.go:213` and `farmssh.go:304`, plus tests at `pair_integration_linux_test.go:46` and `:356`. All are covered.
- **`-test-slots` becomes `-slots` (`farmwire.SlotsFlag`).**
  - Covered: `cmd/lymfarm/main.go` (code and doc), `farmkit.go`, `update_integration_linux_test.go` and `farmrun_integration_linux_test.go`. No `test-slots` is left anywhere in the tree.
  - Not covered: the restart path, `farmserve/restart_linux.go:18`, re-execs another build with the server's args, `-slots` included. The `SlotsFlag` doc does not carry the cross-build stability that `SwappedFlag`'s doc carries (finding 3).
- **`gate.farm.slots` key.** `keynames.go`, `ConfigSpec` (machine category), `decodeConfig`, `template.yaml`, `gateslot/doc.go`, `docs/overview.md:1064`, `docs/gate-farm.md:163`, `gatecli/doc.go:433` and the `config_test.go` rows are all covered.
- **`DefaultSlots` doc** is covered: `serve.go`, `cmd/lymfarm` and `gate-farm.md`.
- **Pre-verify and landing on a pre-verified pass.**
  - Covered: `landingshed/doc.go:74-85`, the `finalize.go` `Call` doc, the `gateAndFix` doc and `pattern/PATTERN-landing.md`.
  - Not covered: `docs/overview.md:1527-1537` (finding 1) and `landingshed/doc.go:91` and `:103` (finding 2).
  - The `PATTERN.md` rule line for `PATTERN-landing` needs no change, since pre-verify moves nothing on the parent. The directive declares no PATTERN changes, so there is nothing to check under "Declared PATTERN changes landed".
- **Dirty-parent move.** `DirtyParentRefusal`, `dirtyPathList` and the other moved symbols are in the same package, so their callers are unchanged. Covered; the text is identical.
- **File-length ratchet.** `finalize.go` is 1756 lines, matching the ratchet entry. Covered.
- **Commit messages.** They carry no `Pattern-Departure`, `Loosened-Check` or `Root-Cause` trailer, and none is needed.

**Findings**

1. **MEDIUM, consistency, `docs/overview.md:1527-1537`.** The Finalize paragraph still says every run "waits in the parent lock's queue, and the lock's holder gates and lands up to `landing.batch_max` queued runs together" and "Under the lock it merges the parent again, then runs the `finalize` gate key". The diff adds a pre-verify with no lock held, and a pre-verified run now leads no batch and runs no gate under the lock. The diff edits this same file (line 1064) but leaves the landing description wrong.
   - Evidence: `docs/overview.md:1532`, `:1533` and `:1537`; `finalize.go:645`; `finalize_preverify.go:846`.
   - Fix: add the pre-verify, and the pre-verified landing alone with no locked gate, to that paragraph.
2. **LOW, consistency, `internal/landingshed/doc.go:91` and `:103`.** Line 103 says "A run that lands alone merges the parent again and gates the merged tree under the lock", and line 91 says a holder with no outcome "leads a batch". Both contradict the diff's new lines 82-83 (leads no batch, gates nothing) and were left unqualified.
   - Evidence: `internal/landingshed/doc.go:82`, `:91` and `:103`.
   - Fix: qualify lines 91 and 103 with the pre-verified exception.
3. **LOW, consistency, `internal/farmwire/pairing.go:32-34`.** `SlotsFlag` now travels across builds: `restartAs` re-execs the updated binary with the server's own args, and `farmserve/doc.go:45` runs the probe mode with them. A later build that renames or drops the flag exits 2 on the restart. `SwappedFlag`'s doc states that invariant ("never changes in a later build"); `SlotsFlag`'s does not.
   - Evidence: `internal/farmserve/restart_linux.go:18`; `internal/farmwire/pairing.go:29-30`.
   - Fix: state on `SlotsFlag` that a server of one build passes it to a server of another, so it never changes.

**Tool calls**
- Grepped callers of the render functions, any remaining `test-slots`, and docs on slot counts and `farm.tier_parallel`: the context had only the diff hunks.
- Grepped the machine-override key lists, the farm docs' slot mentions and the `PATTERN-landing` entry and header: none of these were in the manifest.
- Grepped the landingshed doc and the docs for statements about gating under the lock, and the farmserve doc on server flags: these were outside the manifest.

I created no throwaway repository.
