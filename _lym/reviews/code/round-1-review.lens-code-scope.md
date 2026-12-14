```yaml
lens: code-scope
outcome: reported
```

The code-scope lens traced every change in `d9c0253a0f76392a3d08777852d448bfb1adb851..HEAD` to the goal's Build list in `_lym/discussion/decision-record.md` and found no scope finding. No change lacks a goal point and no goal point lacks a change.

The record holds only `## Goal`, with no `Added after Discussion` entries, so the five Build points are the whole answer key:

- **G1** — the `rust` row of `internal/langtable/languages.yaml` gets a farm block.
- **G2** — a rustup toolchain kind, on the caller side and the farm side.
- **G3** — a `cargo-lock` dependency kind, on the caller side and the farm side.
- **G4** — a `nextest` tier may go to the farm, and the farm run reads the gate's nextest tool config.
- **G5** — `docs/rust-hub.md` is updated.

**Per change:**

| Change | Traces to |
|---|---|
| C1. `languages.yaml` rust farm block; `langtable_test.go` changes to `FarmLanguage: "rust"`, the farm-block facts and the version-pattern table (commit `7eea3b670` included) | G1 |
| C2. `langtable.go` adds `ToolchainRustup` and `rustup`, `DependenciesCargoLock` and `cargo-lock` | G2, G3 |
| C3. farmlisten: `rust.go`, the `hubToolchains` entry, `export_test.go`, `rust_test.go`, the `doc.go` toolchain lines | G2, caller side |
| C4. farmserve: `rustupToolchain` in `rust.go`, the `serverToolchains` entry, the `doc.go` rustup lines | G2, farm side |
| C5. farmlisten: `cargolock.go`, `cargolock_test.go`, the `hubDependencyKinds` entry, the `doc.go` dependency lines; the `literalscan_enforcement_test.go` exemption | G3, caller side; the exemption is forced by C5 |
| C6. farmwire: the `dependency.go` cargo-lock layout (`CrateDir`, `CrateChecksumName`, `crateHeldFiles`, `isCrateFile`, `isCrateMarker`) and its `dependency_test.go` rows | G3, both ends |
| C7. farmserve: `cargoLockDependencies` and `prepareRun` in `rust.go`, `rust_test.go`, the `serverDependencyKinds` entry, the `doc.go` cargo-lock lines | G3, farm side |
| C8. farmwire: `ResultsConfig`, `ResultsConfigEnv` and `JUnitFilePlaceholder` in `runmessages.go`; `ProtocolVersion` 13 to 14; the `doc.go` lines; the `pairing_test.go` field list | G4; the version bump and the field-list test are forced by the new wire field |
| C9. farmserve: `writeResultsConfig` in `runsession.go`, the call in `runner.go`, the `doc.go` runner lines, the `runner_integration_linux_test.go` additions | G4, farm side |
| C10. gatecli: `farmResults` in `counterkinds.go`, `nextestFarmResults` and `nextestConfigWords` in `nextest.go`, the `farmattempt.go` switch, the `farmattempt_test.go` case, `countersdoc.go`, `farmdoc.go` | G4, caller side |
| C11. `langtable/counters.go` drops `ResultsFileStaysLocal` from `CounterNextest` | G4; this lifts the placement bar |
| C12. `docs/rust-hub.md` | G5 |
| C13. `docs/gate-farm.md` and `docs/languages.md` | Forced by C1–C11: these docs describe each kind's registry and placement |
| C14. The `farmdoc.go` language list now reads "Go, .NET, Python, TypeScript or Rust" | Forced by C1. It also adds TypeScript, a pre-existing gap on the same line the change had to edit; this is not unrequested scope |

**Per goal point:**

- **G1** is built by C1.
- **G2** is built by C2, C3 and C4.
- **G3** is built by C2, C5, C6 and C7.
- **G4** is built by C8, C9, C10 and C11.
- **G5** is built by C12.

No commit in the range carries a `Pattern-Departure:` trailer, and none of the changes needed one.

I created no throwaway repository. I made no tool calls; my context already held everything this lens needed.
