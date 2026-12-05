```yaml
lens: bound-breaker
outcome: reported
```

Bound-breaker lens: attack each claim and bound the record states.

**Claims attacked**

1. D4: with `--continue-on-collection-errors`, "a collection error ends at exit 1". **Broken.**
2. Constraints: a collection error exits 2 "unless `--continue-on-collection-errors` is given". **Broken** for node-id arguments, the form red-first always passes.
3. D4 acceptance row: "a test whose file fails to import on the base counts red at exit 1". **Broken**, because it follows from claim 1.
4. Constraints and D4 bound: a failing `conftest.py` ends at exit 4 with no XML. **Held** for initial conftests, which are the ones on the paths red-first and D3 pass. A conftest that pytest only reaches during collection becomes a collect report instead (`_pytest/nodes.py:407`).
5. D4: exit 5 means the markers deselected the named tests. **Held.** `testscollected` is counted after `pytest_collection_modifyitems` (`_pytest/main.py:872-882`, `:388-389`).
6. D3: the gate refuses a call's own `--junit-xml` or `--junitxml`. **Held.** pytest's parser sets `allow_abbrev=False` (`_pytest/config/argparsing.py:395`), and those two are the only spellings (`_pytest/junitxml.py:377-378`).
7. D3: an `addopts` `--junitxml` is overridden by the gate's later word. **Held.**
8. D3: "the farm renders `--junit-xml` with that path". **Broken.**
9. D3: the stray-file check never sees the file. **Held.** The run's temp directory is made outside the tree (`internal/farmserve/runner.go:126-132`).
10. D3: a missing or oversized file gives no verdict, and the tier reruns locally. **Held** (`internal/gatecli/farmroute.go:423-424`).
11. D3 with several invocations writing one file path. **Held** under D2's one-invocation rule (`internal/gatecli/tiers.go:303`).
12. D6: each attempt resolves the toolchain in the worktree, and on failure the run stays local. **Broken** for a version mismatch, which the fallback does not cover.
13. D6: the toolchain version is the interpreter's `--version` output plus the uv version. **Weak.** `python --version` prints `Python 3.12.7`, with a space, and that string becomes a farm directory name (`runner.go:233`).
14. D7: a dependency with no sendable wheel keeps the run local. **Broken** by musllinux wheels and by dot-joined tag sets.
15. D7: other marker terms count as true, which only over-selects. **Held**, apart from an extra-only sdist dependency keeping a run local for no reason (LOW, not raised).
16. D5/D7: the documented export installs what the tiers need. **Broken** for a non-default dependency group.
17. D4: red-first never runs `gate.build` in the checkout. **Held** as a design rule, with the D1 row gating `buildsFirst` (`internal/gatecli/run.go:649`). A checkout call never farms (`farmroute.go:170`).
18. D2: the suffix rule only over-selects; deleted modules are joined in; tool output is dropped. **Held.**

**Findings**

- **BLOCKING · design · `_lym/discussion/decision-record.md#D4`** (it also moves Constraints and the red-first tier1 acceptance row)
  - **Summary:** red-first passes node ids. pytest raises `UsageError` for a node id whose module fails to import, whatever `--continue-on-collection-errors` says. So that run exits 4 with the collection error in the XML, not exit 1.
  - **Contradiction:** D4's first bullet makes the run red. Its third bullet ("exit 2, 3 or 4 with no judged test… red-first fails") makes it a failure. The acceptance row's "counts red at exit 1" cannot pass.
  - **Counterexample:** run `pytest tests/test_x.py::test_fix --continue-on-collection-errors --junit-xml=f`, where `test_x.py` imports a name only the head defines.
    1. `_pytest/main.py:974-980` reports the collect failure and skips the module.
    2. `:1017-1019` records it as not found.
    3. `:852-862` raises `UsageError` unconditionally.
    4. `:331-333` sets exit 4.
    5. `:363-367` still runs `pytest_sessionfinish`, and `_pytest/junitxml.py:631-635` and `:210` write an `error` with message `collection failure`.
  - **Fix:** state that a node-id run whose module fails to import ends at exit 4 with a `collection failure` error in the XML, and that this counts red because the XML is read before the exit code. Narrow the exit-2/3/4 failure bullet to "no XML, or an XML with no error or result for a named test's file". Correct the Constraints fact and the acceptance row's exit code.

- **BLOCKING · design · `_lym/discussion/decision-record.md#D3`**
  - **Summary:** "the farm renders `--junit-xml` with that path" rests on a false premise. The hub renders every command line before sending it, and the farm runs each line as sent. The JUnit path lives in a temp directory the farm makes at run time, which the hub cannot know. So no `{args}` slot exists on the farm, and the farm route's one mechanism has no carrier.
  - **Evidence:**
    - The hub renders with `run.args` and sends finished lines: `internal/gatecli/farmattempt.go:255-260`.
    - The farm runs `sent.Line` unchanged: `internal/farmserve/runner.go:173-179`.
    - The temp directory is made on the farm per run: `runner.go:126`.
  - **Fix:** name the carrier. For example, the hub renders `--junit-xml="$&lt;named env constant&gt;"` and the farm sets that variable to the run's temp file in its final env (`runner.go:163-171`). Or add a request field the farm substitutes, and name it.

- **MEDIUM · design · `_lym/discussion/decision-record.md#D6`** (carries F8; answers its rebuttal)
  - **Summary:** the attempt does name the worktree's toolchain. But the farm only ever receives the distribution the listener resolved once, at start, in its anchor path. A worktree whose `.venv` interpreter or uv version differs from the anchor's makes every attempt fail on the farm, and then rerun locally. D6's fallback covers only a resolution failure in the attempt, not a mismatch.
  - **Mechanism:**
    - The listener resolves in `location.AnchorPath()` at start and sends only that toolchain: `internal/gatecli/farm.go:139-154`, `internal/farmlisten/provision.go:118-125`.
    - The farm refuses a version it does not hold, saying "the farm's next connection to its caller sends it", but the next connection resends the same anchor toolchain: `internal/farmserve/runner.go:233-236`.
    - The attempt reads that refusal as no verdict: `internal/gatecli/farmattempt.go:551-552`.
  - **Python-specific cause:** `uv python find` resolves the per-worktree `.venv`. A prime with no `.venv` resolves a different interpreter, or a system one, which leaves the listener with no toolchain version (`farm.go:141-143`).
  - **Fix:** state where the listener resolves the python toolchain and what the prime must hold for it, such as `gate.build` run in the prime. Or have the attempt keep the run local when the worktree's toolchain is not the one the listener provisioned, and add that row to the D6 acceptance test.

- **MEDIUM · design · `_lym/discussion/decision-record.md#D7`**
  - **Summary:** the tag filter does not say that each of the three tags may be a dot-joined set, and it admits any Linux platform tag of the architecture.
  - **Dot-joined sets:** a typical numpy wheel is `cp312-cp312-manylinux_2_17_x86_64.manylinux2014_x86_64`. Read literally, its platform tag fits no rule, so the run stays local.
  - **musllinux:** a `musllinux_1_2_x86_64` or plain `linux_x86_64` wheel passes the filter but cannot install into a glibc uv CPython. The offline farm build then fails, which is a failed verdict, not a local run. That breaks D7's bound that "a dependency with no sendable wheel keeps the run local". `farmRerunCause` has no build-failure case (`internal/gatecli/farmroute.go:422-439`).
  - **Fix:** state that a component is a `.`-joined set that fits when any member fits, and narrow the platform rule to `manylinux*` tags of the architecture.

- **MEDIUM · design · `_lym/discussion/decision-record.md#D7`** (it also moves the documented build in D5 and D8)
  - **Summary:** `uv export --frozen --no-emit-project` exports the default groups only, which is `dev` unless `tool.uv.default-groups` says otherwise, and no extras. A hub that keeps pytest in a group such as `test` gets a `.venv` with no pytest, and every tier fails both locally and on the farm. D5's claim that the `.venv` "holds the lock's third-party packages" breaks for that hub.
  - **Evidence:** the documented command at decision-record.md:197.
  - **Fix:** have the documented build name the groups the tiers need, such as `--all-groups` or `--group &lt;name&gt;`, and keep D7's dependency set in step with it.

- **LOW · consistency · `_lym/discussion/decision-record.md#D6`**
  - **Summary:** the "version as `--version` prints it" is `Python 3.12.7`. The farm uses the version string as a directory name and checks it with `validVersion`.
  - **Evidence:** `internal/farmserve/runner.go:229-233`.
  - **Fix:** name the normalized version form, for example `3.12.7+uv0.13.9`.

**Tool calls**

1. Grepped pytest's `junitxml.py`, `config/__init__.py` and `nodes.py` to check how a collect error and a `ConftestImportFailure` are recorded. My context held only `main.py`.
2. Grepped `farmroute.go`, `farmattempt.go` and `farmserve` for the counter bar and the stray-file check, to test D3's farm-route claims. My context lacked those sites.
3. Grepped pytest's `argparsing.py` and `junitxml.py` for `allow_abbrev` and the option spellings, to attack D3's refusal claim.

I created no throwaway repository.
