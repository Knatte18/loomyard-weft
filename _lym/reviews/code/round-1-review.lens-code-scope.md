```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the board entry.

**Decisions** (the decision record alone is the answer key; it has no `Added after Discussion` entries):
- G1: write the Seed-Child override records through `fsx.AtomicWriteBytes`, so a kill mid-write cannot leave a torn record that reads as "made none". The goal names two records: the files the row made, and the keys it added to another writer's file. The goal's other sentences describe the defect and ask for no further change.

**Per change:**
- C1 — `internal/battenshed/seamchild.go`: `writeRecord` drops `MkdirAll` and `os.WriteFile` for `fsx.AtomicWriteBytes`, adds the `fsx` import and rewrites the doc comment. Traces to G1. `writeRecord` is the one writer of both `writtenOverridesRecord` and `addedKeysRecord` (seamchild.go:231, 234, 241, 255, 258), so both records named by the goal are covered.
- C2 — `internal/battenshed/seam_enforcement_test.go`: adds `internal/fsx` to `battenshedAllowedImports`. Forced by C1, since the package's import allowlist would refuse the new import.
- C3 — `internal/battenshed/seamchild_linux_test.go` (new): `TestSeedChild_AFailedRecordWriteKeepsTheFilesItMadeItsOwn`, an fsizekit `init` registration and a local `runUnderFileSizeLimit`. This is the test of C1's behaviour, forced by the traced change as a bug fix's regression test.
- C4 — `internal/battenshed/testmain_test.go`: `fsizekit.ServeChild` dispatch before `tmuxkit.Main`, plus a header line. Forced by C3, since fsizekit's package doc requires `TestMain` to hand the process to `ServeChild` first. PATTERN-test-isolation allows a `TestMain` to dispatch its helper roles before the entry point.
- C5 — `cmd/lym/hermeticenv_test.go`: an allowlist entry for `seamchild_linux_test.go`. Forced by C3, which spawns its own test binary through `exec.Command`; the entry follows the sibling fsizekit entries word for word.

**Per decision:**
- G1: built by C1; C2 through C5 are edits C1 forces.

**Findings:** none. No change lacks a trace to G1 or to an edit G1's change forces. G1 is built for both records.

Tool calls: none.
