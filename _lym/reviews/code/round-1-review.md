---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: lens:code-correctness
    location: internal/heddleengine/store.go#appendUnknown
    summary: A condition that holds only keys this binary does not know encodes to the invalid JSON {,"branch":"main"}, so every save of that store fails and the Bolt replayer's conditionText panics.
    fix: "In internal/heddleengine/store.go appendUnknown, after trimming the closing brace, write the comma before a member only when the trimmed object holds a member already. For the first key, skip the comma when the trimmed bytes end in '{'. Then every caller that encodes an empty known part (Condition.MarshalJSON with Tracks empty) emits {\"branch\":\"main\"}. Add one entry to storeWithUnknownKeys in internal/heddleengine/store_test.go whose condition holds only an unknown key, such as {\"slug\": \"d0\", \"text\": \"t\", \"order\": 9, \"targets\": [\"claude-file\"], \"when\": {\"branch\": \"main\"}}. Then TestStore's existing save-and-reload round trip asserts that the key survives byte for byte. Unverified: that the round-trip subtest compares the rewritten bytes for every entry and not only the ones it names. Read the subtest and add an assertion on the new entry if it does not."
  - id: F2
    severity: MEDIUM
    class: design
    origin: handler
    location: internal/areaengine/grants.yaml:29
    summary: A hub run in an area gets no grant on the operator's heddle.json, so its renders and session passages leave the operator layer out with a permission warning, though the entry says the layer applies to every hub on the machine.
    fix: "In internal/areaengine/grants.yaml, add a read grant beside machine-record: `operator-instructions: {kind: path, path: '{lym_config}/heddle.json', access: [read]}`, written in the block style of its neighbours. Then a hub inside an area reads the operator layer. Writes stay a host-shell verb: the area grants no write in the lym config directory. Add a sentence to the --layer operator help text in internal/heddlecli/verbs.go saying an operator write runs from a host shell. Unverified: (1) a path that does not exist gets no rule, so a file the operator first creates after the area starts may stay unreadable until the area restarts, which grants.yaml line 4 states for every grant; (2) whether a test in internal/areaengine pins the default grant list and needs the new row."
  - id: F3
    severity: MEDIUM
    class: design
    origin: lens:code-tests
    location: internal/heddleengine/replayer_test.go#TestReplayer
    summary: No test pins the Bolt replayer's merge of the new when field, whose break would drop or overwrite an entry's condition across machines and widen the entry to every hub.
    fix: "In internal/heddleengine/replayer_test.go TestReplayer, add a row or an assertion to an existing subtest, such as the one where only the commit changes an entry's text. Make the commit set an entry's when to {\"tracks\": \"*.ipynb\"} while the other side leaves it unset, and assert that the merged entry's When.Tracks is \"*.ipynb\". Add no new top-level test. Unverified: the exact name of the subtest to extend; read TestReplayer's subtests and pick the per-field change case."
  - id: F4
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/heddlecli/verbs.go#layerWarnings
    summary: When the per-user config directory does not resolve, list and get read no operator layer and print no warning, so the operator's entries vanish with no cause shown.
    fix: "Make layerWarnings in internal/heddlecli/verbs.go a method on *heddleCLI, or give it an operatorErr parameter. When c.operatorErr is not nil, append a warning such as \"the operator's entries are left out: the per-user lym config directory does not resolve: <err>; way forward: set HOME or XDG_CONFIG_HOME to an absolute path, or LOCALAPPDATA on Windows\". Update its two callers in listCmd and getCmd."
  - id: F5
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/heddleengine/store.go:283
    summary: Store.Set with a non-empty Tracks replaces When wholesale, so condition keys a newer binary wrote are dropped on a rewrite that changes only the glob.
    fix: "In Store.Set in internal/heddleengine/store.go, when *p.Tracks is not empty and candidate.When is not nil, keep its Unknown map: set candidate.When to &Condition{Tracks: *p.Tracks, Unknown: candidate.When.Unknown}. Clearing with an empty glob still drops the whole condition, as the --when-tracks help says."
  - id: F6
    severity: LOW
    class: consistency
    origin: lens:code-affected-set
    location: docs/reference/weaving-glossary.md:49
    summary: The glossary's heddle row still says heddle delivers text from two layers and omits the operator layer the diff adds.
    fix: "In docs/reference/weaving-glossary.md, rewrite the heddle row's last cell to name three layers: the entries lym ships in its binary, the operator's own heddle.json in the per-user lym config directory, and the repository's own heddle.json in the Bolt checkout."
  - id: F7
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/heddlecli/cli_integration_test.go#TestHeddleCLI
    summary: No test pins that a write to the operator file waits on the operator lock, the guard against two concurrent operator writes losing an entry.
    fix: "In internal/heddlecli/cli_integration_test.go, extend the existing subtest OperatorEntryRendersOnlyWhereTheRepositoryTracksItsGlob instead of adding a test. Hold lock.AcquireWriteLock(heddleengine.OperatorLockPath(c.operatorDir)) and run one set --layer operator. Assert that it is refused with \"stayed locked\" and that the operator file is unchanged. Unverified: saveOutsideBolt waits heddleengine.DefaultBoltLockWait, 30 seconds, and has no seam to shorten it. The fix therefore also needs the wait injectable, such as a field on heddleCLI that the Bolt-lock contention case at cli_integration_test.go:873 already sets for its renderer, or the case stays untested."
  - id: F8
    severity: LOW
    class: consistency
    origin: lens:code-tests
    location: internal/heddlecli/cli_integration_test.go:430
    summary: The new CLI subtest's refusal of --when-tracks '[x' repeats TestStore's ConditionGlobDoesNotParse row, and the subtest's successful --when-tracks set already proves the flag reaches the store.
    fix: "Delete the requireRefusal line with --when-tracks \"[x\" from the subtest OperatorEntryRendersOnlyWhereTheRepositoryTracksItsGlob in internal/heddlecli/cli_integration_test.go."
---

### [BLOCKING] A condition holding only unknown keys encodes to invalid JSON

**Location:** `internal/heddleengine/store.go#appendUnknown`, reached from `internal/heddleengine/condition.go:40` and the replayer row at `internal/heddleengine/replayer.go:42`.

**Issue:** `Condition.MarshalJSON` encodes `conditionWire{Tracks: ""}` as `{}` through `omitempty`.
`appendUnknown` trims the `}` and writes `,"branch":"main"}`, which gives `{,"branch":"main"}`.
`encoding/json` refuses a Marshaler's invalid output.
So every save of a store holding such an entry fails, and `conditionText` panics in the Bolt replayer.
`UnmarshalJSON`, `validateCondition` and `applicable` exist to tolerate this forward-compatible case, a condition kind a newer binary wrote.
`PATTERN-tolerant-records` requires that an older binary neither halts on such a key nor drops it.
The change description claims the case works.
No test reaches it: `TestApplicable`'s `newer-kind` row never marshals, and `storeWithUnknownKeys` always carries `tracks`.
I checked `appendUnknown` at `store.go:146-167`, and it matches the trace.

### [MEDIUM] Area hubs cannot read the operator layer

**Location:** `internal/areaengine/grants.yaml:29`

**Issue:** The area's rules grant only `/proc`, `/sys`, `/dev`, `/run` (`ruleset.go:29`), lym's derived paths and the listed path grants.
In the lym config directory, the one grant is `{lym_config}/machine.json`.
`LoadOperator` inside an area therefore fails with a permission error.
`ReadLayers` turns that into `OperatorWarning`, so every render, passage read and `lym heddle list` in an area hub runs without the operator's entries.
The amended entry says the layer "applies to every hub on the machine".

### [MEDIUM] The replayer's merge of `when` has no test

**Location:** `internal/heddleengine/replayer_test.go#TestReplayer`

**Issue:** The new `when` row in `entryFields` decides how a condition merges across machines.
A broken row silently drops or overwrites a condition, which corrupts `heddle.json` and widens the entry to every hub.
No `TestReplayer` case changes an entry's condition.

### [LOW] `list` and `get` hide an unresolved operator directory

**Location:** `internal/heddlecli/verbs.go#layerWarnings`

**Issue:** `wire` stores `operatorErr`, and only `operatorFile`, the write path, reads it.
The read verbs show no operator entries and no reason, though the help says a layer that does not load is reported in warnings.

### [LOW] Setting a glob drops a newer binary's condition keys

**Location:** `internal/heddleengine/store.go:283`

**Issue:** `Set` builds a fresh `Condition{Tracks: ...}`, so a condition's unknown keys do not survive a rewrite that changes only the glob.
The rest of `heddle.json` keeps such keys.

### [LOW] The weaving glossary still names two heddle layers

**Location:** `docs/reference/weaving-glossary.md:49`

**Issue:** `docs/overview.md`'s heddle line was updated, but the glossary's `heddle` row still describes two layers.

### [LOW] The operator lock has no contention test

**Location:** `internal/heddlecli/cli_integration_test.go#TestHeddleCLI`

**Issue:** `saveOutsideBolt` serializes operator writes under `heddle.lock`, which guards against a lost update.
The Bolt path's lock has a contention case; the operator path has none.

### [LOW] A CLI refusal row repeats a store row

**Location:** `internal/heddlecli/cli_integration_test.go:430`

**Issue:** The `[x` glob refusal is pinned by `TestStore`'s `ConditionGlobDoesNotParse`.
The CLI only forwards the flag, which the subtest's successful set already shows.

## Rejected

- Code-scope reported no findings: every hunk traces to a Goal point or is forced by one, and I agree, including the trim of `set`'s help text in 531617026.
- Considered and rejected: the operator file and its lock in the per-user config directory breaking `PATTERN-lym-files`. That rule's state-dir and `lymdirs` clauses cover hub `.lym`/`_lym` paths and machine-wide state. The tracked-file lock rule covers tracked files, and this file is operator-written config beside the area files, not tracked.
- Considered and rejected: `fabricengine.TracksMatching` breaking `PATTERN-fabric-boundary` or `PATTERN-heddle-instructions`. It names no heddle file and answers a generic tracked-file query through `gitrepo`.
- Considered and rejected: Windows using `%LOCALAPPDATA%\lym` rather than a roaming directory. The entry asks for "its equivalent on Windows", and lym's per-user config directory on Windows is already `%LOCALAPPDATA%\lym`, which the area files also use.
