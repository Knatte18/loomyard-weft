---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: consistency
    origin: handler
    location: "internal/farmlisten/node.go#keptNodeDistEntries"
    summary: The record asks to fix a bug, and no commit of the review range carries a Root-Cause trailer naming the defect.
    fix: "Make the round's fix commit (a new commit, never an amend) carry a trailer line `Root-Cause: keptNodeDistEntries sent bin/npm and bin/npx as resolved copies of npm-cli.js and npx-cli.js, so node resolved their require('../lib/cli.js') from bin and failed to find npm's lib`. No code change is needed for this finding; the location names the defect's site, which commit 8e9ac77d2 already changed."
  - id: F2
    severity: LOW
    class: consistency
    origin: handler
    location: "_lym/landing/summary.md#Design decisions"
    summary: "The change description claims no kind can send the same path twice, but writeToolchainRoot's carried-files loop does not check the written programs, so a kind that carried and wrote one path would send it twice."
    fix: "In `_lym/landing/summary.md` under `## Design decisions`, replace `so no kind can send the same path twice.` with `so a kind's kept tree never sends a written program's path a second time.` Leave the code as it is: no kind both carries and writes a file today."
---

### [MEDIUM] No Root-Cause trailer on a bug fix

**Location:** `internal/farmlisten/node.go#keptNodeDistEntries`
**Issue:** The decision record is the answer key alone, and its Goal asks to fix a bug: on the farm, `bin/npm` and `bin/npx` fail with `Cannot find module '../lib/cli.js'`.
The rubric requires a `Root-Cause:` trailer on a commit of the range in that case.
The range's only commit, 8e9ac77d2, explains the cause in its body but carries no trailer.

### [LOW] The summary's no-duplicate claim covers only the tree

**Location:** `_lym/landing/summary.md#Design decisions`
**Issue:** `writeToolchainRoot` (`internal/farmlisten/provision.go:197-228`) drops a written path from the tree's `keep`.
Its carried-files loop checks only whether the path exists under `root` on disk, not whether it is in `written`.
So the claim "no kind can send the same path twice" holds for the tree and not for carried files.
farmserve's unpack refuses a duplicate path with `O_EXCL` (`internal/farmserve/unpack.go:95`).
No kind both carries and writes a file today, so nothing breaks now; the claim overstates the guarantee.

## Rejected

- Lens code-correctness, case 4: `sh npm` started from inside bin makes `${0%/*}` give `npm`. No farm path starts npm that way, since `runRequest` puts the toolchain bin on PATH and a PATH lookup hands the script its full path (`internal/farmserve/runner.go:160`). Not a defect.
- Lens code-tests, item 5: the `!isWritten` guard has no test. The guard is a single branch no shipped kind reaches, so under the test-economy rule it is no finding.

## Focus verdicts

- `$0` resolution: correct for an absolute path, a PATH lookup, and `./npm` or `bin/npm`. It fails only for `sh npm` run from inside bin, which no farm path does. Nothing links to the program on the farm, because `storeToolchain` renames the unpacked directory into place.
- Children of `npm ci`: lifecycle scripts inherit the run's PATH with the toolchain bin ahead of `distroPath`. A nested `npm` or `node` therefore resolves to the distribution's own, and a nested `npm` reaches the script by its full path.
- Stream shape: `bin/` arrives from the tree before the scripts, and unpack runs `MkdirAll` on the parent in any case. Entries come in sorted order with mode 0755, which `openToEveryUser` keeps. The tree sends no path twice; carried files are covered in F2. Write errors are wrapped as `writeEntry` wraps its own.
- Merge danger: the shipped `internal/langtable/languages.yaml` holds the go, csharp and python rows only, so no shipped row names node-dist. `storeToolchain` keeps a version that is already held. `two-way` and `farmlisten` cover what the diff can break.
- `node_launch_linux_test.go` catches what the pinned text cannot: shell expansion of `$0`, argument quoting, and the executable mode after an unpack. No reachable kit or exported helper already unpacks a tar stream to disk.
