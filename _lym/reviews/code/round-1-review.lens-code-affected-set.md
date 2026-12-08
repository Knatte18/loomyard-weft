```yaml
lens: code-affected-set
outcome: reported
```

Lens: code-affected-set. I traced each change the diff makes to what reads or describes it outside the touched lines.

**Per change: the affected set, and whether the diff covers it**

1. **`lym area session` and session narrowing removed.**
   - Covered: `areacli/cli.go`, both `doc.go` files, `shuttleengine` (`areasession.go`, `doc.go`), the `PATTERN-closed-area` entry and its background file, `docs/overview.md` §area, and `area-contract.md` (§Per session dropped).
   - Readers that are still correct: `hubgeom.NarrowedSession` and its readers in `loomcli/peers.go`, `tendercli/deps.go`, `gatecli/pair.go`, `gatecli/farmssh.go`, `runpusher`, and `pattern/PATTERN-pair-remote.md:25`.
   - Not covered: `docs/overview.md:202` (tree row of `internal/areacli`) still lists the hidden `session` verb.
   - Not covered: the `docs/research/README.md:324` index entry and the `area-access-probes-2026-12.md` preamble outcome still say "question 5 is acted on, as `lym area session` nests a task session's domain below the area's".
2. **Landlock ruleset, its rights, `Restrict` and the contract removed.**
   - Covered: `area-contract.md`, README, glossary, overview, `PATTERN.md`, the pattern file, `hermeticenv_test.go`, `sandbox_coverage_test.go`, and the survey entry and its preamble.
   - Not covered: the `landlock-abi9-kernel-2026-11-30.md` preamble (status `acted-on`) and its index entry (`docs/research/README.md:316`) still claim the area is built on the study with "its ABI 9 ruleset", which this diff removes.
   - Leftover: `gatecli/counters.go:92-94`, `gatecli/farmdoc.go:226` and `docs/gate-farm.md:315` keep a skip classifier keyed on "Landlock". Its example message came from tests the diff deletes. It does no harm.
3. **machinecost `-landlock` and its `landlock_abi` field removed.**
   - Covered: `main.go` usage, `report.go`, `machine.go`, `cli_test.go`.
   - Not covered: the `docs/research/README.md:317` index entry and the `landlock-cost-2026-12.md` body (lines 14 and 36) name `tools/machinecost probe -landlock` as the instrument, a flag the repository no longer has.
   - Reading an old report: Go JSON ignores the unknown key, so `compare` still reads one.
4. **`CheckConfinement` refusal and the start's refusals.**
   - Callers covered: `start.go:112`, `show.go:98`, and `hubgeom/areaboot.go` (boot and spawn).
   - Tests covered: `cli_test.go` and `areaboot_linux_test.go`.
   - Not covered: `areacli/guard.go:48` (`hubServerWayForward`), the way forward of every host verb over an area hub with `area.enabled` on. It still says "run `lym s`, `lym beam start` or `lym reed attach`, which run inside the area … after `lym area start`". Every one of those now refuses.
   - Not covered: `docs/overview.md:1099-1103` still describes a host `lym beam start` that "starts the area as `lym area start` does, has the supervisor run the start inside it … and `lym reed attach` then attaches". The diff's own new lines at 1089-1091 contradict this.
5. **`PathGrant.Access` changed from a mask to access names.**
   - Consumers: `Writes`, `Executes` (`geometry.go:316`), `AreaWriteDirs`, `CheckWrites`, show's `path_grants`, `startchecks_test.go` and the `claudeengine/accountenv_test.go` `AreaWriteDirs` reader. All are covered.
6. **Wire protocol.** `Answer.Rules`, the launcher's first message and `VerbRules` were removed. The only readers were in-repo (attach client, launcher, session verb), and all are removed with them.
7. **Rule documents.**
   - `PATTERN.md` and `pattern/PATTERN-closed-area.md` landed together and match.
   - No declared PATTERN changes to check. No commit carries a `Pattern-Departure:` trailer, and none is needed.

**Findings**

1. **BLOCKING · consistency · `docs/research/README.md:324` (also `docs/research/platform/area-access-probes-2026-12.md:9`, `docs/research/README.md:316`, `docs/research/platform/landlock-abi9-kernel-2026-11-30.md:8-14`)**
   - The diff undoes actions two studies' preambles and index entries record: `lym area session` acting on question 5, and the ABI 9 ruleset built on the kernel study.
   - It does not update either study's preamble or index entry, which `PATTERN-research-preamble` requires of a change that acts on or replaces a study. It did update the survey study.
   - Evidence: `docs/research/README.md:316,324`, `area-access-probes-2026-12.md:8-11`, `landlock-abi9-kernel-2026-11-30.md:6-14`.
2. **MEDIUM · consistency · `internal/areacli/guard.go:48`**
   - `hubServerWayForward`, which `HubRefusal` sends for every host verb over an area hub with the switch on, points at `lym s`, `lym beam start` and `lym reed attach` "which run inside the area", and at `lym area start`.
   - All of these now refuse, so the operator reaches the real way forward (turn `area.enabled` off) only one refusal later.
   - Evidence: `guard.go:47-49,155`; `start.go:112`.
3. **MEDIUM · consistency · `docs/overview.md:1099-1103`**
   - This passage still describes a working host `lym beam start` and `lym s` over an area hub: it starts the area, has the supervisor run the start, then `lym reed attach` attaches.
   - The diff's added lines 1089-1091 say every start refuses, so the two passages contradict each other.
   - Evidence: `docs/overview.md:1093-1104`.
4. **LOW · consistency · `docs/overview.md:202`**
   - The `internal/areacli` tree row still lists the hidden `session` verb, which the diff removes. The diff updated the §area verb list at line 1088 but not this row.
   - Evidence: diff `003-docs.diff:202`.
5. **LOW · consistency · `docs/research/README.md:317` (also `docs/research/platform/landlock-cost-2026-12.md:14,36`)**
   - The cost study's index entry and body name `tools/machinecost probe -landlock` as its instrument, a flag the diff removes. Neither says the instrument now exists only at the study's commit, as the survey entry was reworded to say.
   - Evidence: `README.md:317`, `landlock-cost-2026-12.md:14`.
6. **NIT · consistency · `internal/gatecli/counters.go:92-94`**
   - The capability-skip classifier and its doc example ("an area needs Landlock ABI 9 …") match skip messages that only the deleted area tests emitted. `docs/gate-farm.md:315` and `gatecli/farmdoc.go:226` say the same.
   - It does no harm, but it now describes skips nothing produces.
   - Evidence: `counters.go:92-94`.

Tool calls:
1. grep of the repository's md, go and yaml files for stale names (`area session`, `--task`, `contract.*`, `landlock_abi`, Landlock, ruleset). Context held no repository-wide search of docs and research for removed names.
2. Read `docs/research/README.md:314-324`, three study preambles and `docs/overview.md:1093-1105`. Context held neither those index entries and preambles nor the unchanged overview lines.

I created no throwaway repositories.
