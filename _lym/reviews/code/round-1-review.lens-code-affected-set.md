```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each signature, behaviour and doc the diff changes, check what calls, reads or asserts it, and whether the repository rules it touches are kept.

**Affected set per change**
- **`runToolchain` takes a new `env` parameter (`farmlisten/provision.go:110`)**: the callers are in `language.go` (Go, .NET and uv-python kinds) and `node.go:61`, and all of them were updated. No test calls `runToolchain` (grep found none). The doc says "nil means this process's", which matches how `exec.Cmd.Env` treats nil. Covered.
- **`DependencySource.moduleArchive` now pins `GOTOOLCHAIN=local`**: `gatecli/farmattempt.go:186` builds the source with `Env: t.env`, and the pin is applied on top of that env. Both `go env GOMODCACHE` and `go mod download` go through `s.run` with the reassigned copy. The NuGet path is untouched. Covered.
- **Hub-side doc claims (`farmlisten/doc.go`, `provision.go`)**: the hub side's only go runs are `callerToolchain` and `moduleArchive`, and both carry the pin. The scratch probe confirmed that `go env GOVERSION GOROOT` under local reports the go on PATH even when go.mod says `go 1.99`. `farmserve/doc.go` is unchanged and still accurate. Covered.
- **`LymBuild` go runs (`prebuild.go`, `sourcekey.go`)**: callers are `gaterun/attempt.go:106`, `gatecli/starttree.go:52` and `cmd/testtiming`. The `LymBuild.Env` field doc and `gaterun/doc.go` were updated. The testtiming doc line about GOFLAGS through `gateslot.HolderEnv` still holds, because the pin appends after it. No test asserts the build's exact env (`attempt_integration_test.go` passes only command env). Covered.
- **`expandPackages` (`gatecli/green.go`)**: callers are `green.go:530/660/688` and `tierrun.go:880` (via `tierTestTargets`, also used from `farmattempt.go:323`). The pin sits inside the function, and `gatecli/doc.go` was updated. Covered.
- **impactset's `go list` calls (`derive.go`, `guards.go`, `mains.go`)**: the importers (gatecli, loomshed, tierlint, websterengine, weaverengine and others) pick up the pin at no cost. `impactset/doc.go` was updated. Covered.
- **New leaf `internal/gocmdenv`**: it got a `PATTERN-leaf-packages` background section, a `docs/overview.md` tree line, a `docs/shared-libs/README.md` bullet, a leaf-enforcement test and a `TestMain`, the same set `toolfloor` has. The `PATTERN.md` index line is generic and needs no change. Covered.
- **Declared PATTERN changes**: the directive declares none, so nothing applies.
- **The study the change acts on (`docs/research/llm-code-run-unconfined.md`, paths 2 and 8, and its `docs/research/README.md` entry)**: not covered. See finding 1.
- **Commit messages**: the Root-Cause trailer names the defect the diff removes. One body claim overreaches; see finding 2.

**Findings**

1. **BLOCKING · design (repository rule `PATTERN-research-preamble`)**
   - **Location:** `docs/research/llm-code-run-unconfined.md:3-10` and `docs/research/README.md:338-339`.
   - **Summary:** the diff carries out the study's proposed changes 2 and 8, but leaves the report's preamble and its index entry unchanged. Both still read `open; nothing has yet acted on the study.`
   - **Evidence:**
     - `PATTERN-research-preamble.md`: "A change that acts on a study, declines it or replaces it updates the report's preamble and its index entry in the same change".
     - The study's `## Proposed changes` items 2 (line 322) and 8 (line 330) name exactly the pins this diff sets.
     - The decision record's Why cites paths 2 and 8.
   - **Fix:** update the report's `outcome` (and `status` if the writer judges it so), and the README entry's outcome line to match. Say that paths 2 and 8 are acted on and the other paths stay open, and leave the rest of the report untouched.

2. **LOW · consistency (commit message)**
   - **Location:** commit `357de18c2`, body.
   - **Summary:** the body says "none of the gate's runs rewrites go.mod or go.sum". The gate's tier commands and build step still run `go test` and `go vet` under the inherited environment. Only the prebuild, source key and package expansion carry `-mod=readonly`.
   - **Evidence:**
     - The `git log` body over the range.
     - `_lym/landing/summary.md` Risks: "The local gate's tier commands are untouched".
     - The tier shells are built in `gaterun/child_unix.go:39` and `gatecli/tiers.go:351`, with no pin.
   - **Fix:** no rewrite of the pushed commit, since amend is refused. Make sure the change description and the docs carry the narrower claim; `gaterun/doc.go:9-10` already scopes it to the prebuild's runs.

Throwaway repositories created: none.

Tool calls:
1. Grepped tests for `runToolchain` callers and gaterun env assertions, and docs and pattern files for mentions of the pins and the leaf. My context held no test-side callers or doc mentions.
2. Read the study's preamble, its README index entry, and `PATTERN-research-preamble`. The diff acts on the study, but I had not read that rule or the study.
3. Grepped the study's path sections and proposed changes, and the env usage in `attempt_integration_test.go`, to confirm which proposed changes the diff carries out and whether a test asserts the build env.
