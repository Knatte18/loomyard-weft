```yaml
lens: interactions
outcome: reported
```

Task: interactions lens. I checked each pair of the record's decisions that act on the same state, and checked every acceptance criterion and constraint against the decisions they touch.

**Pairs checked**
- D1 × D4 (red-first's shared build comes from the python row): held.
- D1 × D9 (card scope runs as diff until D9 lands): held.
- D2 × D4 (one test-file definition and one package for both): held.
- D2 × D3 (a narrowed run is one invocation, so one JUnit file): held.
- D3 × D4, the extra `{args}` words: held. Both add to the gate's words and both refuse the call's own `--junit-xml`.
- D3 × D4, collection-error exit code under node-id targets: **broken** (F-I1).
- D3 × D4, exit 5: **broken** (F-I2). D3 makes it a pass, D4 makes it unjudged, and no rule says which applies under red-first.
- D3 × D6/D7, the farm's JUnit file: **broken** (F-I3). D3 has the farm render the option, but the hub renders the command lines.
- D3 × farm rerun causes (exit 5 read as a pass): held.
- D4 × the farm (red-first runs on a temp checkout, which `farmBar` keeps local): held.
- D4 × D5 (linked `.venv` and `pythonpath` imports from the checkout): held.
- D5 × D6 (per-worktree `.venv` against the listener's start-up provisioning): **broken** (F-I4).
- D5 × D7 (lym sends more than the export installs, only as extra wheels): held.
- D6 × D7, the wheel filter's `cpXY` comes from D6's toolchain: held. When the resolution fails, the run stays local before D7 is reached.
- D7's keep-local farm route × D6's per-attempt fallback: held.
- D8 × D3/D5 (the documented tier command holds `{args}` and `counter: pytest`): held.
- D10 × the others: no shared state.
- Acceptance criterion for D4's tier1 red-first test: **broken** (F-I1).
- Acceptance criterion for D3's tier0 farm clause against D3's frames: wording differs (F-I5).
- Acceptance criterion for the tier1 farm test against D3, D5, D6 and D7: rests on F-I3 and F-I4.
- Constraint `PATTERN-gate-farm` against D3's returned file: held. The pattern limits what travels from the caller to the farm.

**Findings**

**F-I1 — BLOCKING, design.** `_lym/discussion/decision-record.md#D4`, lines 122–123 and the red-first acceptance criterion at line 319.
- D4 says `--continue-on-collection-errors` makes a collection error end at exit 1. Red-first's targets are node ids, and for a node id into a file that fails to import, pytest 9.1.1 exits 4.
- That exit comes with a JUnit file that does record the error. So D4's red bullet (an import error in the XML counts red) and its failure bullet (exit 4 with no judged test fails) conflict on the most common Python bug test.
- The acceptance criterion "counts red at exit 1" cannot pass.
- Evidence, pytest 9.1.1 `_pytest/main.py`:
  - :974-980: the failed collection is reported, then the loop goes on.
  - :1017-1019: the argument is recorded as not found.
  - :852-862: `UsageError` is raised whatever the flag says.
  - :331-333: exit status is `USAGE_ERROR`.
  - :363-367: `pytest_sessionfinish` still runs, so the XML is written.
- Fix: state in D4 and Constraints that a node-id target into a file that fails to import ends at exit 4 with the error in the XML. Make the red rule read the XML error before the exit code for exits 1 and 4, and correct the acceptance criterion's exit.

**F-I2 — MEDIUM, design.** `_lym/discussion/decision-record.md#D3` line 89 against `#D4` line 127.
- D3 judges exit 5 "as exit code 0 with zero tests where the tier's result is judged". Red-first reads the tier runs' exit code (`runTiers`, `internal/gatecli/redfirstdotnet.go:126`).
- So red-first sees 0. D4's "exit 5 … is unjudged" then has no exit 5 to read, and a deselected test reads green, so red-first fails the run instead of leaving it unjudged.
- Fix: D4 decides unjudged from the JUnit file's zero test count, as dotnet uses the discovered count (`redfirstdotnet.go:313-316`). Alternatively, D3 names red-first as reading the raw exit code.

**F-I3 — MEDIUM, design.** `_lym/discussion/decision-record.md#D3` lines 93–94.
- D3 says "the farm renders `--junit-xml` with that path", in the run's temporary directory on the farm.
- The hub renders every command line with `run.args` before sending (`internal/gatecli/farmattempt.go:255`). Lines travel as rendered text in `farmwire.TierCommand{Line}` (:260).
- The farm makes its temp directory only when the run starts (`internal/farmserve/runner.go:126`). So there is no `{args}` left for the farm to fill, and the hub cannot know the path.
- Fix: name the seam, for example a variable the farm sets to the file's path that the hub renders into the `--junit-xml` word.

**F-I4 — BLOCKING, design.** `_lym/discussion/decision-record.md#D6` lines 160–163, against D5 line 144. This carries prior F8.
- D5 makes one `.venv` per worktree, and D6 keys the interpreter on `uv python find`, which follows that `.venv`.
- The distribution is sent only by the listener's provisioning, resolved once at start in the anchor path (`internal/gatecli/farm.go:139-144`, `internal/farmlisten/provision.go:118-125`). The anchor is the listener's own worktree.
- The attempt names the worktree's toolchain (`farmattempt.go:437`). If that differs from what the anchor resolved, the farm refuses with "the farm holds no python …" (`internal/farmserve/runner.go:233-236`). That includes the case where the anchor has no `.venv` and resolves a system Python, giving no version.
- The refusal is a no-verdict result (`farmattempt.go:551-552`), so every attempt then reruns on this machine.
- F8's rebuttal covers which toolchain the request names, not which distribution the farm holds.
- Fix: in D6, state what the listener resolves at the anchor and how a worktree's toolchain reaches a farm that lacks it, or require the anchor's `.venv` in D8 and say what happens when versions differ.

**F-I5 — NIT, consistency.** `_lym/discussion/decision-record.md#Acceptance-criteria` line 313.
- The criterion says "a JUnit file returned in a farm run's result", but D3 (lines 96–97) sends the file in results-chunk frames ahead of the result.
- Fix: word the criterion as D3 does.

Tool calls: none. Throwaway repositories: none created.
