---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: decision
    origin: lens:code-correctness
    location: internal/farmlisten/node.go:29
    summary: bin/npm and bin/npx travel as resolved copies of npm-cli.js and npx-cli.js, whose require('../lib/cli.js') then misses npm's package, so npm and npx fail on every farm the kind provisions
    fix: "Leave keptNodeDistEntries and the resolved-link send as they are, since D12 asks for links that travel as uv-python's do, and defer to the run's parent, who picks one of two choices. (a) Accept the gap for this part and have the npm-lock part fix it. (b) Make bin/npm and bin/npx work on the farm in this part: either the node-dist kind sends them as small scripts that exec `node \"$(dirname \"$0\")/../lib/node_modules/npm/bin/npm-cli.js\" \"$@\"` (and npx-cli.js for npx), or writeToolchainRoot carries symbolic links that stay inside the root. The second way changes the farm stream's 'regular files and directories' contract. Unverified: whether the farm's untar accepts a link entry; farmserve's extract code was not read."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/node.go:104
    summary: dependencyProgram's doc says it names the npm program on PATH, but it returns "", which DependencySource.run (dependencies.go:462-465) turns into the language's name, not npm
    fix: "In internal/farmlisten/node.go, make nodeDistToolchain.dependencyProgram return \"npm\", and keep its doc line \"dependencyProgram implements hubToolchain: the npm program on PATH.\""
  - id: F3
    severity: MEDIUM
    class: decision
    origin: lens:code-scope
    location: internal/langtable/literalscan_enforcement_test.go:43
    summary: the amended goal asks for importimpact in the literal scan's exempt set, and the diff leaves it out; the record has no entry that drops that goal point
    fix: "Leave the exempt set as it is and defer to the run's parent, who picks one of two choices. (a) Accept the omission: importimpact holds no row literal, and exempt.RequireNoStale (literalscan_enforcement_test.go:152) refuses an exemption that matches nothing. (b) Keep the goal point, which needs the stale check to tolerate that entry."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/node.go:72
    summary: a Debian or Ubuntu system node, where /usr/bin/node resolves through /etc/alternatives to /usr/bin/nodejs, is refused as a version manager's shim rather than as a system node
    fix: In nodeDistRoot, compute root := filepath.Dir(filepath.Dir(resolved)) and run the systemNodeRoots check before the filepath.Base(resolved) != program shim check. The layout check stays last.
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/importimpact/derive_test.go:163
    summary: importimpact's tests repeat cases that pythonimpact's tests already run through the same shared code
    fix: "Make two changes in internal/importimpact/derive_test.go. First, drop TestDeriveSeeds: pythonimpact's TestDeriveCards covers each of its rows through importimpact.DeriveSeeds, namely FileSeed_SelectsImporters, ModuleSeed_NamesTheModulesFile, InertSeedOnly_EmptyScope, ModuleNoFileSpells_Whole and SeedNamingNothing_Whole. Second, drop three rows from TestDeriveChanges: DeletedFile_SelectsTestsStillImportingIt, NoTestReaches_NoTestFile and SourceOutsideDir_Whole, which repeat pythonimpact's DeletedModule_SelectsTestsStillImportingIt, NoTestReaches_NoTestFile and PyFileOutsideDir_Whole. Keep the toy rows that only a non-Python reader or row can show. Unverified: that the remaining tests still fail once the code they cover breaks."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/farmlisten/node_test.go:126
    summary: the narrow subtest TheStreamHoldsNodeAndNpmAlone belongs in the broad TestWriteToolchainRoot, which holds one subtest for each kind's kept entries
    fix: "Move the subtest into TestWriteToolchainRoot in internal/farmlisten/provision_test.go as ANodeDistributionKeepsNodeAndNpmAlone, with nodeTable and writeNodeDist moved with it or kept as file-level helpers. node_test.go then keeps only the NodeDistRoot table."
  - id: F7
    severity: NIT
    class: consistency
    origin: handler
    location: internal/importimpact/derive.go:124
    summary: "the shared core's fallback text says a seed names neither a file nor a module, which is Python's word, while its own doc says a name"
    fix: Leave the text, since pythonimpact's TestDeriveCards row SeedNamingNothing_Whole pins it and D8 keeps Python's derivations unchanged. Instead, state in DeriveSeeds' doc comment that the fallback calls a seed's name a module.
---

### [MEDIUM] npm and npx sent to a farm cannot load npm's code

**Location:** internal/farmlisten/node.go:29

**Issue:** `writeToolchainRoot` resolves every link, so `bin/npm` arrives on the farm as a copy of `lib/node_modules/npm/bin/npm-cli.js`.
That script is `require('../lib/cli.js')(process)`, which Node resolves from the copy's own path.
I checked this on this machine's official tarball (`~/.local/opt/node-v22.23.5-linux-x64`).
I copied `bin/node` and npm's package into a scratch root, and `bin/npm` and `bin/npx` resolved, as the stream does.
Both then failed with `Cannot find module '../lib/cli.js'`.
D12 asks for exactly this resolved send, so the remedy is the parent's choice.
The change description's "Unverified risk" note names the issue, and the experiment now confirms it.

### [MEDIUM] dependencyProgram returns the language's name, not npm

**Location:** internal/farmlisten/node.go:104

**Issue:** The `hubToolchain` contract maps an empty result to "the language's program on PATH".
`DependencySource.run` implements that as `string(s.Language)`, the row's name.
That works for dotnet, whose row name is its program's name.
A TypeScript row would instead exec a program named after the row, against the doc's own "the npm program on PATH".

### [MEDIUM] importimpact is not in the literal scan's exempt set

**Location:** internal/langtable/literalscan_enforcement_test.go:43

**Issue:** The goal names this point explicitly.
The change description's reason holds: the package spells no row literal, and the stale check would fail on the entry.
No `Added after Discussion` entry drops the point, so the parent rules on it.

### [LOW] A Debian system node gets the shim cause

**Location:** internal/farmlisten/node.go:72

**Issue:** The base-name shim check runs first, so `/usr/bin/nodejs`, reached through the alternatives link, is called a version manager's shim.
The run stays local and names the right way forward; only the cause misleads.

### [LOW] importimpact tests repeat pythonimpact's coverage

**Location:** internal/importimpact/derive_test.go:163

**Issue:** `TestDeriveSeeds` has no row that `TestDeriveCards` lacks, and three rows of `TestDeriveChanges` repeat pythonimpact rows over the same code.

### [LOW] The node stream subtest sits outside the broad stream test

**Location:** internal/farmlisten/node_test.go:126

**Issue:** `TestWriteToolchainRoot` already holds a kept-entries subtest per kind, and the node case is one more of those.

### [NIT] Python's word in the shared fallback

**Location:** internal/importimpact/derive.go:124

**Issue:** "names neither a file nor a module" is Python vocabulary in the language-neutral core, and a second reader cannot override it.
Python's derivations must stay unchanged, so the doc says this instead of the text changing.

## Rejected

- Python derivation parity (focus 1): the order of checks, the fallback texts, drops, skipped directories, the conftest selection of a deleted seed and test-file selection all match the removed `derive.go` and `narrow.go`. No finding.
- Red-first with a non-shipped row (focus 3): `TestSide` reads the row it is handed, exactly as the removed `isTestSide` did. No finding.
- The PATTERN background's `counterKinds` part was already at the base, so the diff owes nothing there.
- Missing tests of `callerToolchain`: no row names node-dist, so no break lands wrong code now. This is no test-economy finding.

## Focus departures

- "Sending and locating the node-dist toolchain ... given that npm-cli.js resolves its imports relative to its own path and the change description names this as unverified": I settled it by running the official tarball's npm from a resolved copy, outside the diff, in the session scratchpad. That directory has since been removed.
