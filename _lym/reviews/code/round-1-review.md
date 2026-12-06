---
verdict: APPROVED
findings:
  - id: F1
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmlisten/uvlock_test.go#TestReachedWheels
    summary: The extras rule of reachedPackages has no test. It follows every extra and dev group of the project, and a registry package's extras only when an edge asks. It was fixed after breaking once, and the recorded lock holds no optional-dependencies, dev-dependencies or edge extra.
    fix: "Add one row to TestReachedWheels in internal/farmlisten/uvlock_test.go over a small inline uv.lock written to the worktree root (version = 1). The editable project holds one dependency, one [package.optional-dependencies] group and one [package.dev-dependencies] group, each naming a distinct registry package with a py3-none-any wheel (url plus sha256 hash). One registry package declares two optional-dependency extras, each naming a further package. Exactly one edge asks for one of them, with extra = [\"<that extra>\"]. Assert the reached set holds the project's own, optional and dev packages and the asked-for extra's package, and not the unasked extra's package. TestReachedWheels takes only a recorded lock path today, so widen the row struct with an inline lock string, or write the lock through a test helper. Unverified: that the row fails once the current.extra or project branch of reachedPackages (internal/farmlisten/uvlock.go:276) is broken."
  - id: F2
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/farmlisten/socket.go:240
    summary: No test covers the listener's admission of a run whose toolchain the farm's Hello holds. If the !held guard regresses, the run quietly gets the provisioned toolchain and the tier is judged on another version than the worktree's.
    fix: "Add a subtest to TestSocket in internal/farmlisten/socket_test.go, or to the relay test in internal/farmlisten/run_test.go that already drives a farm Hello. Hold a farm whose Hello.Toolchains lists a version other than the provisioned one. Send a run request naming that held version, and assert two things: no refusal comes back, and the RunRequest the farm receives names the held version. Send a third version, and assert the refusal naming the provisioned version. Unverified: which of those harnesses can observe the relayed RunRequest; read run_test.go's farm stand-in before choosing."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmserve/trim.go:238
    summary: When removing a held-wheels item's marker fails, removeItem still deletes the wheels it lists. The marker stays behind, so the farm reads the package as held with its wheels gone. That breaks the invariant cacheItems documents, that a marker goes first.
    fix: "In removeItem's itemHeldWheels case in internal/farmserve/trim.go, return the os.Remove(item.path) error, unless it is fs.ErrNotExist, before the loop that removes item.parts. Remove the parts only once the marker is gone."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/farmlisten/uvlock.go:430
    summary: pythonTagFits takes py3 but no py3N tag, such as py38-none-any, which an install on a newer CPython 3 accepts. A package whose only wheel carries such a tag reads as having no fitting wheel and keeps the worktree's Python tiers local for no reason.
    fix: "In pythonTagFits in internal/farmlisten/uvlock.go, also return true for a tag py<major><minor> whose major is target.major and whose minor is at most target.minor, parsed as cpNM is parsed below. Update fittingWheel's doc comment and the tag sentence in docs/python-hub.md, \"a py3 or the toolchain's own cpXY wheel\", to name it."
  - id: F5
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/gate-farm.md:197
    summary: The docs and the change description say the farm listener fetches and keeps the wheels. The fetch runs in the gate call's own process, through runFarmAttempt, worktreeTree.Dependencies and DependencySource.Archive.
    fix: "Replace \"The listener fetches\" with \"This machine's gate call fetches\", or \"lym fetches\" where the sentence names the hub machine, in docs/gate-farm.md:197 and docs/python-hub.md:193. Rewrite internal/lymdirs/dirs.go:245 to \"It also keeps the Python wheels fetched on this machine for its farm.\" Rewrite dirs.go:417 to \"A gate call fetches a wheel there from the URL a worktree's uv.lock names, and sends it to a farm that lacks it.\" Change _lym/landing/summary.md:37 to \"A gate call fetches ...\"."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: _lym/landing/summary.md:38
    summary: The change description gives the marker path as held/<normalized name>/<version>. The marker is one per CPython, held/<normalized name>/<version>/<cpXY>, as farmwire.WheelHeldFile forms it.
    fix: "In _lym/landing/summary.md:38, replace \"one marker per package version, `held/<normalized name>/<version>`, which lists that version's wheels\" with \"one marker per package version and CPython, `held/<normalized name>/<version>/<cpXY>`, which lists that version's wheels that fit that CPython\"."
---

### [MEDIUM] The extras rule of reachedPackages has no test

**Location:** `internal/farmlisten/uvlock_test.go#TestReachedWheels`
**Issue:** `reachedPackages` follows every optional and development group of a lock's own project, and a registry package's extras only when an edge's `extra` asks for them.
That rule was fixed after breaking once (ebc46e72d, F3).
The only recording drops the project's optional dependencies and dev groups (`testdata/uvlock/README.md`), and no test lock holds an edge `extra`.
A regression either way, reaching too few packages or too many, passes every test.
Too few breaks the farm's offline install; too many keeps runs local for no reason.

### [MEDIUM] No test covers the listener admitting a held toolchain

**Location:** `internal/farmlisten/socket.go:240`
**Issue:** `serveClient` now admits a run whose toolchain the farm's Hello holds, and leaves that toolchain on the request.
Only the gate-side pre-check, `TestToolchainCause`, touches `Held`.
If the `!held` guard regresses, the tier runs on the provisioned toolchain instead of the worktree's.

### [LOW] A failed marker removal still deletes the package's wheels

**Location:** `internal/farmserve/trim.go:238`
**Issue:** The `itemHeldWheels` case removes the listed wheels even when `os.Remove` of the marker failed.
The marker that stays makes `missingDependencies` read the package as held.

### [LOW] pythonTagFits refuses py3N tags

**Location:** `internal/farmlisten/uvlock.go:430`
**Issue:** Only `py3` and the toolchain's own or older-abi3 `cpXY` tags fit.
A wheel tagged `py38-none-any`, which uv installs on CPython 3.12, does not.
A package whose only wheel carries such a tag keeps the worktree's Python tiers local.

### [LOW] The docs say the listener fetches the wheels

**Location:** `docs/gate-farm.md:197`
**Issue:** `docs/gate-farm.md`, `docs/python-hub.md`, two `internal/lymdirs` doc comments and the change description all say the listener fetches the wheels.
`runFarmAttempt` (`internal/gatecli/farmattempt.go:507`, `:520`) calls `worktreeTree.Dependencies`, so the gate call's own process runs `DependencySource.Archive`, `holdWheels` and `fetchWheel`.

### [LOW] The change description gives a stale marker layout

**Location:** `_lym/landing/summary.md:38`
**Issue:** The description names one marker per package version.
Since the per-CPython fix, `WheelHeldFile` returns `held/<name>/<version>/<cpXY>`.

## Rejected

- `UV_PYTHON_DOWNLOADS=never` is missing from the run-settings lists in `docs/languages.md`, `docs/python-hub.md` and `internal/farmserve/doc.go` (lens:code-affected-set, NIT): rejected. Those lists describe what the settings do and claim no complete list. `UV_OFFLINE` with the sent `UV_PYTHON` already conveys "no download", and the row is the source.
- The rewording in `docs/gate-farm.md:225`, from "a tier's `farm: false`" to "`gate.tiers.<tier>.farm`" (lens:code-scope, NIT): rejected. PATTERN-config-key-names requires a config key named in a doc to be written in full, so the edit is forced by the repository's rule in a doc the diff already edits.
