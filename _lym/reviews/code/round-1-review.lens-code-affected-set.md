```yaml
lens: code-affected-set
outcome: reported
```

Task: own the code-affected-set lens: what the `septim-osrelease` source-entry change forces outside the lines it touches.

**Change 1: the `septim-osrelease` entry in `lymnet/testkit/farmkit/probes/sources.yaml`.** The diff sets `command` to the recorded command, adds the user to `machine` and drops the `note` that called the file rebuilt. I found these members of its affected set:
- **`lymnet/testkit/farmkit/probes.go`.** Covered. Its file header and the `probeRecordingsDir` and `SeptimKernelRelease` doc comments describe the recording neutrally: "the kernel release of a WSL2 distribution", with the sources.yaml file "that names the source of each". None says rebuilt or unrecorded, so none goes stale.
- **Embedded readers of the recording bytes** (`Probes` and `ProbeFlagsWithPolicy` in `probes.go`; `lymnet/farmserve/probe_test.go:57,141`). Covered. The diff leaves `septim-osrelease` unchanged: it is 33 bytes, `6.6.87.2-microsoft-standard-WSL2\n`, per `od`. No code parses `sources.yaml`; it is embedded but only `recorded(name)` files are read. Nothing asserts its keys.
- **`pattern/PATTERN-test-stand-ins.md`, "Something outside the repository".** Covered. The rule asks that a recording name its source: the command that produced it, the date and the version of the outside thing. The entry now carries `command: cat /proc/sys/kernel/osrelease`, `date: 2026-12-19` and `version: Linux 6.6.87.2-microsoft-standard-WSL2`. The rule's "marked as rebuilt beside its source" clause is in its LLM-session section and applies to a recording rebuilt with no real one at hand. That premise no longer holds, so dropping the note fits the rule.
- **The other Septim entries in `sources.yaml`** (`septim-mounts`, `septim-wsl.conf`). Covered. Their `machine` lines say "recorded by the operator as user henri", and the new line says "recorded as user henri". The decision record says the orch ran the command, not the operator, so leaving out "by the operator" is accurate rather than an inconsistency.
- **Repository-wide text naming `septim-osrelease`, `sources.yaml` or a rebuilt kernel release.** Covered. A search outside `.git`, `.lym`, `_lym` and `.scratch` found only `probes.go` and `sources.yaml`. The one "rebuilt by hand" hit is `docs/research/no-fake-other-modules/shuttle-reed.md:33`, which is about shuttle events and unrelated.
- **Declared PATTERN changes.** Not applicable. My directive declares none, and the diff does not touch `PATTERN.md` or `pattern/`.
- **Commit messages and departures** (commit `509425f4`). Covered. It carries no `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:` trailer, and none is needed: the change is not a departure, loosens no test and fixes no code defect. The message claims the bytes read on Septim match the file, which agrees with the decision record and the file's bytes.
- **Stencil wording.** Not applicable: the diff changes no stencil.

**Findings:** none.

**Throwaway repositories created:** none.

**Tool calls:**
1. A repository-wide grep for `septim-osrelease`, `sources.yaml` and "rebuilt by hand" outside `lymnet`, `internal`, `cmd`, `pattern` and `docs`. The manifest's grep covered only those directories, so it could not rule out a stale description elsewhere.
