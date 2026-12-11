```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. For each changed symbol, message and behaviour, I traced what reads or asserts it and whether the diff left any of those wrong.

**Per change: the set I found, and whether it is covered**

- **gitkit rename** (`dropProtocolKeysFromConfigEnvList` → `dropTransportKeysFromConfigEnvList`, plus `transportKeyPrefixes`).
  - The function is referenced only in `internal/gitkit/hermetic.go` and `gitkit_test.go`, and both are updated.
  - `GIT_CONFIG_COUNT` also shows up in `internal/areaengine/env.go`, `areacli`, `cmd/testtiming` and `docs/benchmarks/fixture-copy.md`. None of them uses the function.
  - `pattern/PATTERN-test-isolation.md:10-18` describes the file-transport rule without naming the dropped entries, so it stays true.
  - Covered.
- **New `HaltTented` kind** (`handback.go`).
  - A search for the neighbouring kind, `HaltParentNotPulled`, finds it nowhere outside `handback.go` and `finalize*`. No other table, switch or doc lists the halt kinds.
  - `landingshed/doc.go` is updated, and `Transient` leaves it out by default.
  - Covered.
- **New `Deps.Tented` field.**
  - It is wired in `loomcli/landingdeps.go`, and `wiring_seams_test.go` `intentionallyNil` gains `Landing.Tented`.
  - That entry exempts a new field, not an existing assertion, so it loosens nothing. The commit's `Loosened-Check:` trailer is unneeded but harmless.
  - Covered.
- **Intake close refusal and import's skipped close** (`boardcli/intake.go` help text, `doc.go`, `intakestart.go`).
  - The intake stencil `contracts/stencils/beam/beam-template-intake.md:49-54` is updated.
  - `plugins/ly/skills/board/SKILL.md:244-266` (the Intake section) still says `import` "comments on the issue with a pointer and closes it", with no tent caveat. Not covered (LOW below).
- **`lym selfreport create` refusing inside a tent** (`selfreportcli/cli.go`).
  - Its callers in prose are `contracts/stencils/friction/friction-template-reflection.md:60-92`, `contracts/orchrole/orch-role.md:179`, `contracts/orchrole/role-findings.md:8`, `contracts/stencils/autonomy/autonomy-kind-run-notice.md:21` and `docs/overview.md:706`.
  - The friction stencil is not covered (MEDIUM below). The orch texts are not covered either, which matters wherever the orch runs tented (part of the MEDIUM below).
  - `docs/overview.md:769` and `docs/tenter-network.md:149` state the refusal. Covered.
- **New `docs/tenter-network.md` page and the `docs/overview.md` pointer.**
  - Nothing else references the page. The `tenternetdoc` test reads it.
  - Covered.
- **Declared PATTERN changes:** the directive declares none, so there is nothing to check.
- **Commit trailers:** there are no `Pattern-Departure:` or `Root-Cause:` trailers. The one `Loosened-Check:` trailer is assessed above.

**Findings**

1. **MEDIUM · consistency** — `contracts/stencils/friction/friction-template-reflection.md:64` (also :66, :92).
   - The reflection stencil tells its agent to file each issue with `lym selfreport create` itself. It also says: "If a `lym selfreport create` call fails, end your turn without writing the report."
   - The reflection agent is a shuttle-launched session (`internal/frictionengine/spec.go:1,42` builds a `shuttleengine.Spec`), so it runs tented while `shuttle.tenting` is on.
   - D9's refusal (`internal/selfreportcli/cli.go:44-47,120-122`) therefore makes every filing fail there. Each reflection then ends with no report and is classified failed, and the notes stay for the next reflection, which fails the same way.
   - This contradicts the refusal's own way forward, which is a board note for the operator to file from a host shell.
   - The orch texts that send the orch to `lym selfreport create` (`contracts/orchrole/orch-role.md:179`, `contracts/orchrole/role-findings.md:8`, `contracts/stencils/autonomy/autonomy-kind-run-notice.md:21`) give no tented way forward either.
   - Fix: the reflection stencil should say that inside a tent a refused create is filed as a board note (`lym board upsert` with `"kind":"note"`) and that the report is still written. The orch texts should name the same fallback.
2. **LOW · consistency** — `plugins/ly/skills/board/SKILL.md:262-266`.
   - The board skill's Intake section still says `import` "comments on the issue with a pointer and closes it", and its `close` example carries no tent caveat.
   - That no longer holds inside a tent (`internal/boardcli/intake.go:501-505`, `:537-539`).
   - Fix: add that inside a tent `close` refuses and `import` leaves the comment and close to a host shell, with the `close` payload in its error.

**Tool calls**

1. Grep for references to the renamed gitkit function, the halt-kind enumerations, and `selfreport create` / `intake close` in contracts, plugins, docs and pattern, because the manifest held no callers or prose readers for these.
2. Read `friction-template-reflection.md:50-95`, `PATTERN-test-isolation.md:8-20` and the board `SKILL.md` intake section, because the first call surfaced them and none were in context.
3. Grep `frictionengine` and `shuttleengine/tenter.go`, to settle whether the reflection agent runs through shuttle and so in a tent.

I created no throwaway repositories.
