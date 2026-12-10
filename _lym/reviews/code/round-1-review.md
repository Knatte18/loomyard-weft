---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-affected-set
    location: docs/research/llm-code-run-unconfined.md:8
    summary: The diff makes the study's proposed changes 2 and 8 but leaves the report's preamble outcome and its index entry saying nothing has acted on the study, which PATTERN-research-preamble forbids.
    fix: "In docs/research/llm-code-run-unconfined.md, keep `status: open` (proposed changes 1, 3-7, 9 and 10 are still unmade) and replace the preamble's `outcome` text `open; nothing has yet acted on the study.` with an outcome that opens `open;` and says that proposed changes 2 and 8 are made: GOTOOLCHAIN=local and -mod=readonly on the gate's prebuild, source key and package expansion and on impactset's go list calls, and GOTOOLCHAIN=local on the farm's hub-side go runs, while the other proposed changes are not. In docs/research/README.md line 339, replace `Outcome: open; nothing has yet acted on the study.` with the same outcome text, still opening `open;`. Leave the rest of the report as it is."
---

### [BLOCKING] Research study acted on without updating its preamble and index entry

**Location:** `docs/research/llm-code-run-unconfined.md:8`, and `docs/research/README.md:339`

**Issue:** The decision record's Why cites paths 2 and 8 of `docs/research/llm-code-run-unconfined.md`.
The study's `## Proposed changes` items 2 and 8 name exactly the pins this diff sets.
The report's preamble still reads `status: open` with `outcome: open; nothing has yet acted on the study.`, and its index entry in `docs/research/README.md` says the same.
`PATTERN-research-preamble` says: "A change that acts on a study, declines it or replaces it updates the report's preamble and its index entry in the same change".
The diff does neither, so a reader takes paths 2 and 8 for still open.
`cmd/lym/researchpreamble_test.go` cannot catch this; the pattern's background names it review discipline.
Other proposed changes stay unmade, so the status stays `open`, as in sibling entries such as `README.md:69`, whose outcome opens `open;` and then names what has been done.

## Holistic review and focus items

- **Coverage of the goal's list.**
  Every go run in the named files carries the pins.
  `gaterun/prebuild.go` has one exec, and `sourcekey.go`'s `goOutput` runs both its `go env` and its `go list -deps`; both use `LocalReadOnly`.
  `gatecli/green.go`'s `expandPackages` is the only `go list` there, and every caller reaches it.
  `impactset` has three non-test exec sites (`derive.go`, `guards.go`, `mains.go`), all pinned.
  `farmlisten`'s go runs are `goEnvToolchain.callerToolchain` and `moduleArchive`'s two `s.run` calls, all under `Local` only, as the goal asks.
  No go run in these packages was missed.
  Tier shells and the vet step still inherit the environment, and the goal does not list them.
- **gocmdenv against farmserve.**
  The pinned values match the go row of `internal/langtable/languages.yaml` (`GOTOOLCHAIN=local` in `run_settings`, `-mod=readonly` in `go_flags`).
  The merge matches `gaterun.FinalEnv.Apply`, which farmserve applies last: one GOFLAGS entry holding the last entry's fields and then the appended flag, every GOTOOLCHAIN entry dropped, and the set entry placed last.
  So the semantics agree.
  The values are spelled twice: as data for the farm run and as constants for the hub side.
  This is not a `PATTERN-language-table` breach, because every pinned site is Go-only code (lym's own prebuild, the go scoper, impactset, and the go-env toolchain kind), not a choice that differs by a hub's language.
  `impactset` cannot reach `gaterun`, so a leaf is the sound home; I raise no finding.
- **`pinned` edge cases.**
  A nil env becomes `os.Environ()` plus the pins.
  Duplicate GOFLAGS entries collapse to the last one's value, which is what a child sees.
  A probe showed that go accepts `GOFLAGS="-mod=vendor -mod=readonly"` and `-mod=mod -mod=readonly`, and the later flag wins.
  A command-line `-mod` still overrides GOFLAGS.
  For a module with a `vendor/` directory, `-mod=readonly` moves go from vendor mode to the module cache.
  The goal asks for that flag and the change description names that risk, so I raise no finding.
- **Farm toolchain probe.**
  Under `GOTOOLCHAIN=local`, with a go.mod saying `go 1.99`, `go env GOVERSION GOROOT` succeeds and reports the go on PATH (`go1.26.8`).
  `go env GOMODCACHE` succeeds, and `go mod download` fails with go's own message, which `run` returns with its stderr.
  This matches the goal, the new lines in `farmlisten/doc.go` and `provision.go`, and the change description's Risks.
- **`runToolchain` signature.**
  Every caller in `language.go` and `node.go` was updated, and passing nil keeps the process environment, as `exec.Cmd.Env` does.
- **Tests.**
  `TestModuleMainPackagesRunsTheStartedGoWhateverTheToolchainLine` fails without the pin, because auto with `GOPROXY=off` fails to fetch go1.999.0, and passes with it.
  Its `go 1.26` line equals the repository's own `go` line, which every machine that builds the repository meets.
  The other pinned sites have no test that fails without the pin.
  A missing pin there lands no wrong code, loses no data and corrupts no record or run state, so the rubric's test-economy bullet raises nothing.
  `TestPins` holds literal expectations for the entry order and checks that the argument is left unchanged, which matches the doc comments.
- **Leaf package conventions.**
  `gocmdenv` has the same set as `toolfloor`: `doc.go`, a leaf-enforcement test, a `tmuxkit.Main` test main, a `PATTERN-leaf-packages` section, a `docs/overview.md` line and a `docs/shared-libs/README.md` bullet.
  The new comments follow the repository's conventions.
- **Change description.**
  The door is `two-way`, which holds: no record format, config meaning, data deletion or outward push changes, and the prebuilt store's keys change once and come back on revert.
  The blast radius `gate` covers impactset's importers, which all scope gate runs.

## Rejected

- code-affected-set finding 2 (LOW, commit `357de18c2` body says "none of the gate's runs rewrites go.mod or go.sum"): the overreach is real, since tier commands still inherit the environment.
  But a pushed commit's body cannot be changed on the branch, because amend is refused.
  The repository docs (`gaterun/doc.go`) and the change description's Risks already state the narrower claim, so no change to the target would close it.
