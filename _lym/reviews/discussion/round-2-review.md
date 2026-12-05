---
verdict: BLOCKING
findings:
  - id: F16
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md#D3
    carries: F1
    origin: lens:bound-breaker
    summary: "D3's farm route rests on a false premise: the farm cannot render --junit-xml, because the hub renders every command line and the farm runs it unchanged, and the hub cannot know the farm's temp directory, so a pytest tier's JUnit file still has no way onto the farm run's command line"
    fix: "In D3's farm paragraph, replace \"the farm renders `--junit-xml` with that path\" with a named carrier. The hub renders the gate's word as `--junit-xml=\"$<VAR>\"`, where `<VAR>` is one named constant in `farmwire`. The farm sets `<VAR>` in the run's final env (`gaterun.FinalEnv.Set`, `internal/farmserve/runner.go:163-171`) to a file in the run's temp directory, which `runner.go:126` makes. The run request gains a field that asks for the file. Evidence that the hub renders: `internal/gatecli/farmattempt.go:255` renders with `run.args`, and `:260` sends the finished `TierCommand{Line}`. Evidence that the farm runs lines as sent: `internal/farmserve/runner.go:173-179`. State that the build command never carries the word, since only the tier's `{args}` does. Make `farmBar` keep a `results: junit` tier with more than one invocation on this machine, as `internal/gatecli/farmroute.go:182` does for vstest, so one file never holds several invocations' runs. Word the tier0 acceptance clause at line 313 as D3 does: a JUnit file sent back in results-chunk frames ahead of the run's result."
  - id: F17
    severity: BLOCKING
    class: design
    location: _lym/discussion/decision-record.md#D4
    carries: F2
    origin: lens:walkthrough
    summary: "Red-first passes node ids, and pytest 9.1.1 exits 4 with the collection error in the XML for a node id whose file fails to import, whatever --continue-on-collection-errors says. So D4's exit-1 claim, its Constraints fact and its acceptance row are false, and D4's red rule and its exit-4 failure rule contradict each other. D4 also names no channel by which red-first's judge reads the XML or pytest's own exit code: it gets only the call's exit, where D3 has already turned exit 5 into a pass"
    fix: "In Constraints, replace the fact that a collection error exits 2 \"unless --continue-on-collection-errors is given\" with what pytest 9.1.1's `_pytest/main.py` does. A file-path argument whose module fails to import exits 2 unless the flag is given (`:398-401`). A node-id argument `path::name` whose module fails to import has its collect failure reported (`:974-980`), is listed as not found (`:1017-1019`), and raises `UsageError` with or without the flag (`:852-862`). That exits 4 (`:331-333`), and `pytest_sessionfinish` still runs (`:363-367`), so the JUnit file holds the `collection failure` error. In D4, drop \"so a collection error ends at exit 1\". Make the red bullet count an error test case for a named test's file in the XML as red at any exit code. Narrow the failure bullet to no XML file, or an XML with neither a result for a named test nor an error for its file. State the channel by which the python red-first judge reads its verdict. `runTiers` hands the dotnet judge only the call's exit code and captured output (`internal/gatecli/redfirstdotnet.go:126`, `:131`), and the local results directory is removed after counting (`internal/gatecli/tierrun.go:836-839`). So D4 names either a kept JUnit file or the counter's counts and failed node ids in the captured output, and it reads unjudged from a zero test count in the XML rather than from exit 5, which D3 maps to 0. In the tier1 red-first acceptance row, change \"counts red at exit 1\" to \"counts red at exit 4, with the collection error in the XML\"."
  - id: F18
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md#D6
    carries: F8
    origin: lens:existing-paths
    summary: "The farm only ever receives the python distribution the listener resolved once, at its start, in its anchor (the prime), while each attempt names the task worktree's .venv toolchain. A prime with no .venv, or one of another patch or uv version, makes the farm refuse every attempt, each attempt then reruns on this machine, and D6 does not state this path"
    fix: "In D6, state where the hub-side python toolchain is resolved for provisioning. `internal/gatecli/farm.go:139-144` resolves it once, at listener start, with `farmlisten.CallerToolchain` in `location.AnchorPath()`, and `:154`/`:196` do the same for extras. Only that distribution is sent (`internal/farmlisten/provision.go:114-125`). The farm refuses a version it does not hold (`internal/farmserve/runner.go:233-236`), which the attempt reads as no verdict (`internal/gatecli/farmattempt.go:551-552`). Then choose one. (a) Require a `gate.build` `.venv` in the prime for a python hub's listener, state it in D8, and add a farm route rule that keeps the run local, naming the reason, when the worktree's toolchain differs from the provisioned one. (b) Have the listener provision the toolchain an attempt names. Add the chosen case as a row of the D6 tier0 acceptance test. Name the version's normalized form, such as `3.12.7+uv0.13.9`, since `--version` prints `Python 3.12.7` and the farm uses the version as a directory name (`runner.go:233`)."
  - id: F19
    severity: MEDIUM
    class: design
    location: _lym/discussion/decision-record.md#Constraints
    carries: F10
    origin: handler
    summary: "Three uv and venv facts the farm design rests on are still unobserved and unpinned, and Open risks hands them to the implementer's tier1 farm test: that a .venv made from a managed CPython resolves below uv python dir, that a managed CPython and a .venv made from it run after being copied to another directory, and that an offline uv pip install reads UV_FIND_LINKS"
    fix: "In Constraints, pin each of the three facts by the documentation sentence that states it, and drop the Open risks bullet. The facts are: where uv installs managed Pythons (the `uv python dir` docs); whether a uv-managed CPython and a `.venv` made from it run from another directory (uv's Python-versions concept page, and `uv venv --relocatable` if the documented build uses it); and that `uv pip install` with `--offline` and find-links installs from a flat wheel directory. D7's offline install already cites the two `--offline` and `UV_FIND_LINKS` sentences in Constraints, so the Open risks line that calls it unobserved contradicts them. Unverified: whether uv's docs state each of these facts and whether `uv venv --relocatable` exists in uv 0.13.9; I read no uv documentation. A fact no document states stays a finding for the parent to settle, since observing it needs Python, which `shuttle.deny_python` refuses in the writer's session."
prior:
  - id: F1
    status: open
  - id: F2
    status: open
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: open
    answer: "The rebuttal is right that each attempt names the worktree's toolchain (`internal/gatecli/farmattempt.go:184`, `:437`), but that only names a version. The distribution travels only in the listener's provision, which is resolved once at the anchor (`internal/gatecli/farm.go:139-144`, `internal/farmlisten/provision.go:114-125`). The farm refuses a version it does not hold (`internal/farmserve/runner.go:233-236`). So a mismatch between the anchor's and the worktree's interpreter, not a resolution failure, sends every attempt back to this machine, and D6's fallback does not cover that."
  - id: F9
    status: resolved
  - id: F10
    status: open
  - id: F11
    status: resolved
  - id: F12
    status: resolved
  - id: F13
    status: resolved
  - id: F14
    status: resolved
  - id: F15
    status: resolved
---

### [BLOCKING] D3's farm route has no carrier for the JUnit option

**Location:** `_lym/discussion/decision-record.md#D3`

**Issue:** The round-1 fix took F1's option (a) but has "the farm render `--junit-xml` with that path".
The hub renders every command line from `run.args` (`internal/gatecli/farmattempt.go:255`) and sends it as finished text (`:260`).
The farm runs each line as sent (`internal/farmserve/runner.go:173-179`) and makes the run's temp directory only when the run starts (`:126`).
So no `{args}` slot exists on the farm, the hub cannot name the farm's path, and the farm route's one mechanism has no carrier.
The multi-invocation bar covers vstest only (`internal/gatecli/farmroute.go:182`), so a pytest tier with several invocations would write one path over and over.
The interactions, existing-paths, walkthrough and bound-breaker lenses all reached this defect.

### [BLOCKING] Red-first's import-error case exits 4, not 1, and the judge has no channel to the XML

**Location:** `_lym/discussion/decision-record.md#D4`

**Issue:** I read pytest 9.1.1's `_pytest/main.py` on disk.
A node-id argument whose module fails to import is reported, listed as not found, and raises `UsageError` whatever `--continue-on-collection-errors` says (`:974-980`, `:1017-1019`, `:852-862`).
`wrap_session` then exits 4 (`:331-333`) and still runs `pytest_sessionfinish` (`:363-367`), so the JUnit file records the error.
Red-first always passes node ids, so D4's "so a collection error ends at exit 1", the Constraints fact and the acceptance row's "counts red at exit 1" are false.
On D4's commonest case, its "red is read from the XML first" bullet and its "exit 2, 3 or 4 with no judged test fails" bullet give opposite verdicts.
Separately, the dotnet judge gets only the call's exit code and captured output (`internal/gatecli/redfirstdotnet.go:126`, `:131`).
D3 maps exit 5 to 0 at the call's exit, so D4's "exit 5 is unjudged" has no exit 5 to read, and a marker-deselected test reads green.

### [MEDIUM] The farm holds only the anchor's python toolchain

**Location:** `_lym/discussion/decision-record.md#D6`

**Issue:** D5 gives each worktree its own `.venv`, and D6's resolution follows it through `uv python find`.
The listener provisions the distribution once, at start, in its anchor (`internal/gatecli/farm.go:139-144`, `internal/farmlisten/provision.go:114-125`).
An attempt that names another version is refused (`internal/farmserve/runner.go:233-236`), and its way-forward text, which says the next connection sends it, does not hold, because the next connection resends the anchor's toolchain.
The refusal gives no verdict (`internal/gatecli/farmattempt.go:551-552`), and the tier runs again on this machine after every attempt.
This carries F8 at its severity; the existing-paths and interactions lenses rated it BLOCKING, and a carry may only keep or lower a severity.

### [MEDIUM] Three uv facts are still deferred to the implementer

**Location:** `_lym/discussion/decision-record.md#Constraints`

**Issue:** Open risks names three facts the farm design rests on as unobserved and leaves them for "the tier1 farm test" to observe first, which is a research question deferred to the implementer.
A documentation sentence is an accepted pin, and the round-1 fix did not use one for these facts.
The offline find-links install is already pinned by two documentation sentences in Constraints, so listing it among the unobserved facts contradicts the record's own pin.

## Rejected

- D7's wheel tag filter admits `musllinux_*` and plain `linux_*` platform tags and does not say that each tag component is a dot-joined set (walkthrough, bound-breaker): this is a real gap, but it is new in an incremental round and below BLOCKING, since it costs a false farm failure or a local run and never a wrong pass. The format admits new findings only at BLOCKING.
- The documented `uv export` exports only the default dependency groups, so a hub that keeps pytest in another group gets no pytest (bound-breaker): this is new and below BLOCKING, since it is a setup-doc gap that the operator sees at once as a failing tier.
- The python toolchain version printed as `Python 3.12.7` (existing-paths, bound-breaker): F18's fix covers it.
- F-I5, the acceptance wording "returned in a farm run's result" (interactions): F16's fix covers it.
- The exit-5 conflict between D3 and D4 (interactions F-I2, existing-paths F-EP3): F17 covers it, since it is the same missing red-first judge channel.
