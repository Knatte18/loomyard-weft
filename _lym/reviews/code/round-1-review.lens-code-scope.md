```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the decision record, and check that every goal point is built.

**Decisions** (the record is the only answer key; it has no `Added after Discussion` entries and its `## Rulings` is absent; `_lym/discussion/decision-record.md:4-6`):
- **G1.** Make node-dist's `bin/npm` and `bin/npx` work on the farm. Today they are resolved copies of `npm-cli.js` and `npx-cli.js`, which fail with `Cannot find module '../lib/cli.js'`. The Goal allows either of two ways: small scripts that exec node on `lib/node_modules/npm/bin/npm-cli.js` and `npx-cli.js`, or links that stay inside the root, which needs a stream-contract change and farmserve accepting links.
- **G2.** "That part's D14 real-npm acceptance test proves the fix." This assigns the proof to the npm-lock-dependency-kind part's own D14 test, not to this run. The arbiter's note (line 6) places the making-work in that part, and this run is the follow-up that does it.

**Changes → decisions:**
- **C1.** The `hubToolchain.writtenPrograms` interface method (`internal/farmlisten/language.go:31-33`) and `writeToolchainRoot` writing those programs, with written paths left out of the kept tree (`internal/farmlisten/provision.go:197-205, 220-228`).
  - Traces to G1, the scripts way.
  - A method behind the declared kind is how `PATTERN-language-table` requires kind-specific behaviour to be expressed, so the generic seam is the mechanism, not unrequested scope.
- **C2.** node-dist drops `bin/npm` and `bin/npx` from `keptNodeDistEntries`, and adds `npmCLIFiles`, `writtenPrograms` and `npmLauncherScript` (`internal/farmlisten/node.go:29-32, 107-120`). Traces to G1: a script that execs `$bin/node` on `../lib/node_modules/npm/bin/&lt;cli&gt;.js`, as the Goal's first way describes.
- **C3.** `writtenPrograms` returning nil for the go-env, dotnet-sdk and uv-python kinds (`internal/farmlisten/language.go:124-127, 175-178, 276-279`). Forced by C1's interface change.
- **C4.** Updated wording in the `farmlisten` package doc (`internal/farmlisten/doc.go:37-38`), the `writeToolchainRoot` doc comment (`provision.go:183-184`) and the farm-toolchain row of `docs/languages.md:114`. Forced by C1 and C2, since the old text ("travels with bin/node, bin/npm, bin/npx") became stale.
- **C5.** The renamed and updated node-dist case in `TestWriteToolchainRoot` (`internal/farmlisten/provision_test.go:196-216`) and the new `node_launch_linux_test.go`. Forced: they test C1 and C2. Whether they are economical belongs to the code-tests lens.

**Decisions → changes:**
- G1: built by C1 and C2, with C3–C5 forced.
- G2: no change in this diff, correctly, because the Goal assigns that test to the npm-lock-dependency-kind part. The change description says the same at `_lym/landing/summary.md` "Tests", last bullet.

**Findings:** none. Every change traces to G1 or is forced by a change that does, and every goal point this run owns is built. No `Pattern-Departure:` trailer is present, and none is needed (commit 8e9ac77d2 message).

**Tool calls:** none.

**Throwaway repositories created:** none.
