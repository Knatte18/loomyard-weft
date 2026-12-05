# Python support — support log

## Interview

The session ran autonomously, so every pick below is an auto-pick unless the parent's answer is named.

### Turn 1 — parent decision on quarry (ly:orch, creel #5869)

The parent ruled that quarry's Python alphabet is built by `qry:orch` and not final yet.
The plan-glyph part stays a separate part waiting on quarry, and the scoper, red-first, config docs and farm parts must not depend on it.
Quarry questions go to the parent through creel.

### Turn 2 — exploration

Five subagents read the scoper dispatch, red-first, plan glyphs and quarry, the farm's language seam, and `language.yaml` with the python guard.
Findings that shaped the design:

- `gate.scoper` is `go`, `none` or `dotnet`, dispatched by `if cfg.Scoper == …` branches in gatecli, with per-scoper maps in gateslot and buildcache and a scoper-to-farm-language map. No scoper interface.
- Red-first is unjudged for any scoper but go and dotnet; dotnet uses a checkout of the base with the head's test files.
- Tier commands are shell strings in `gate.yaml`; a counter (`go-json`, `vstest`) parses output, and `results: trx` reads a results file.
- The farm's language seam has rows for Go and .NET on both ends, with toolchains sent from the hub and dependencies sent from the hub's caches; runs have no network.
- `language.yaml` and `gate.yaml` are hub-wide and hold no language defaults; `docs/dotnet-hub.md` is the one hub setup guide.
- quarry pins v0.4.0; its `python-glyphs` Discussion is approved but not landed.

### Turn 3 — quarry and scope (ly:orch, creel #5871 → #5873, #5879, #5881)

Asked: is quarry v0.5.0 tagged, and does this run build the plan-glyph part or does it go to its own task?
Answer: design the plan-glyph part in full as its own part, stated to wait on quarry v0.5.0 and the `go.mod` bump; raddle files it as its own task behind that wait.
No tag date is known.
qry:orch's final forms were relayed and are used in D9.

### Turn 4 — tool facts

Two web-fetch subagents read the uv and pytest docs.
Settled: pytest exit code 5 is "no tests collected"; the JUnit option is `--junit-xml`; `uv python find` prints the interpreter path; `--offline` uses "locally cached data and locally available files"; uv's cache layout is internal.
Not settled by any source: whether `uv sync --frozen --offline` installs locked registry packages from find-links.
D7 avoids depending on it by documenting `uv pip install` from the lock's export, and the remaining reliance on uv's offline find-links behaviour is an open risk the farm test observes first.

### Turn 5 — design picks

Each pick is in the question ledger.

### Turn 6 — lens review

Every lens returned a report.

- interactions 1, existing-paths 1, walkthrough 1 (BLOCKING, D4×D5 red-first checkout has no `.venv` or imports the head through an editable install): fixed — D5 keeps the project out of `.venv` and imports it through pytest's `pythonpath`; D4 links the worktree's `.venv` into the checkout; the red-first acceptance row proves the base's code ran.
- interactions 2, existing-paths 2 (BLOCKING, a kept farm build's `.venv` points at an earlier run's tree): fixed — no project install and tiers run `python -m`, never a venv script; the farm acceptance row runs a second call on the kept build after a source change.
- walkthrough 2, bound-breaker 1 (BLOCKING, the build backend is not sent, so an offline project install fails): fixed — the project is never installed (D5).
- interactions 3, walkthrough 7, bound-breaker 9 (no toolchain sent leaves the wheel filter and `UV_PYTHON` undefined): fixed — without a uv-managed CPython the Python runs stay local (D6).
- interactions 4, existing-paths 4 (untracked `.venv`, `__pycache__`, `.pytest_cache` turn every diff Whole): fixed — D2 drops them from the changed paths, and D8 asks for them in `.gitignore`.
- interactions 5, bound-breaker 4 and 7, walkthrough 6 (exit 5, exit 4, missing XML and marker-deselected tests under red-first): fixed — D4 makes exit 5 unjudged and exits 2–4 or no XML a red-first failure, never red.
- interactions 6 (node-id path base unstated): fixed — relative to the tier's `dir` (D4).
- existing-paths 3 (exit 5 must reach every reader of the exit code as a pass): fixed — D3 judges it as exit 0 where the result is judged, naming the readers.
- existing-paths 5 (the local fallback must bar placement, not send no dependencies): fixed — D7's farm route keeps the runs local before placement.
- existing-paths 6 (uv is a carried program): fixed — D6 names `python3` and `uv` as the row's programs.
- walkthrough 3 (held files cannot be derived from name and version): fixed — D7 keeps a marker per name and version as the held file.
- walkthrough 4, bound-breaker 2 (`uv python find` returns the `.venv` interpreter): fixed — D6 resolves it through its symlinks to the install.
- bound-breaker 3 (uv lies outside the distribution root): fixed — D6 adds extra carried files to the hub-side seam.
- walkthrough 5, bound-breaker 5 (new helpers and fixtures not kept in the checkout): fixed — D4 keeps changed `conftest.py` files and changed files only tests import, with the bound for a source module only tests import.
- walkthrough 6 (nested classes and non-`Test*` classes in node ids): fixed — D4 joins every enclosing class and names only pytest-collectable tests.
- walkthrough 8 (`pytest_plugins` strings): fixed — D2 reads them.
- bound-breaker 6 (glibc level of wheels): fixed as a stated bound in D7 and D8; filtering by the farm's glibc needs a farm report nobody asked for.
- bound-breaker 8 (other spellings of the JUnit option): fixed — D3 states that `addopts` is overridden.
- bound-breaker 10 (skipping `build` and `dist` drops source): fixed — D2 skips only tool output directories.
- bound-breaker 11 (`.py` missing from the shell guard's source files): fixed — D10.
- board-scope 1 (D9's split rests on a creel answer the record does not cite): fixed — D9's rationale names ly:orch creel #5873.
- leanness 1 (D9 restates quarry's grammar): fixed — D9 points at quarry's `docs/glyph.md` at `v0.5.0`; the relayed forms stay in Turn 3.
- leanness 2 (the uv offline risk defers a fact): fixed — the documented `--offline` and find-links sentences are the pin, in Constraints, and the open risk is dropped.
- leanness 3 (Goal repeats Scope): fixed — the Goal is two sentences.
- leanness 4 (PATTERN constraints repeat rationales): fixed — D1's and D7's rationales no longer restate them.
- leanness 5 (auto-mode bullets repeat decisions): fixed — cut to a few words and the id.
- leanness 6 (overlapping Review bullets): fixed — merged.
- leanness 7 (D2 rationale narrative): fixed — cut.
- leanness 8 (D6 says its reason twice): fixed — D6 rewritten with one rationale.

## Rejected alternatives

- A python branch beside each dotnet branch in gatecli: rejected, `PATTERN-code-conventions` forbids a new language branch and asks a touching change to move the existing ones into a table (D1).
- Reading imports through tree-sitter or quarry: rejected, the parent ruled the scoper must not depend on quarry's Python work; a Go lexer like dotnetimpact's suffices for import statements (D2).
- A source-root rule (nearest ancestor without `__init__.py`) for resolving imports: rejected for path-suffix matching, which handles src layouts and namespace packages and only over-selects (D2).
- Treating a `conftest.py` change as Whole: rejected, a conftest reaches only the tests at and below its directory (D2).
- Running an interpreter to find imports (`python -c`, `modulefinder`): rejected, lym runs no interpreter for gating and the guard denies it to agents (D2, D5).
- A pytest console-output counter: rejected, console output varies with plugins and verbosity; the JUnit file is pytest's own (D3).
- Supporting unittest's and nose's runners directly: rejected, pytest collects unittest suites, and a second runner adds a counter nobody asked for (D5).
- Having lym locate the venv and interpreter itself for gate runs: rejected, the hub's commands name them, as for dotnet (D5).
- Sending the hub's `.venv` or uv cache to the farm: rejected, a venv records absolute paths and uv's cache layout is internal and must not be written (D7).
- `uv sync --frozen --offline` on the farm: rejected, no source shows it installs locked registry packages from a local directory (D7).
- Sending every wheel a lock lists: rejected for the platform and Python-tag filter, which keeps transfers to the wheels the farm can install (D7).
- Building the plan-glyph part in this run with a park until quarry tags: rejected by the parent's answer (D9).
- An editable install of the project in `.venv`: rejected, it points at one tree, so red-first's checkout and a farm's kept build would import the wrong code, and it needs a build backend offline (D5).
- Running `gate.build` again inside red-first's checkout: rejected, it needs uv and maybe the network per red-first call; linking the worktree's dependency-only `.venv` costs nothing (D4).
- A farm run on the farm server's own Python when no uv-managed CPython exists: rejected, the hub cannot then choose wheels for an unknown Python version (D6).
- Filtering wheels by the farm's glibc: rejected, the farm reports no glibc version; the bound is stated (D7).
- Restating quarry's Python glyph forms in the record: rejected, quarry's `docs/glyph.md` owns them (D9).
- Keeping a `results: junit` tier on this machine, as a vstest tier with a results file is: rejected, it would leave the python farm language with no tier to run (D3, D6, D7).
- Marking a directory with a `conftest.py` as test-side in red-first's checkout: rejected, a root `conftest.py` would keep every source module's head text (D4).

## Review rounds

### Round 1

- F1 (a pytest farm run's JUnit file never returns): fixed — D3 writes it in the farm run's temporary directory and returns it in results-chunk frames ahead of the run's result, since a frame body is capped at 64 KiB, bounded at 32 MiB, a larger or missing file leaving the attempt with no verdict.
- F2 (a collection error exits 2): fixed — red-first adds `--continue-on-collection-errors` and reads red from the XML first; the pytest source facts are in Constraints.
- F3, F4 (kept files): fixed differently — a test-side directory holds a test file and is not the tier's `dir`; a `conftest.py` does not mark one, since a root `conftest.py` would mark every source module.
  Every changed file in one keeps the head's text, and so do the pytest settings files, with their bounds.
- F5 (red-first runs `gate.build` in the checkout): fixed — D1's row says whether red-first runs the shared build, false for python.
- F6, F7 (lock markers and the wheel tag filter): fixed — D7 keeps only package versions reachable from the project over edges whose markers are true on the farm and states the filter by the three tags; the marker keys are pinned from a recorded lock.
- F8 (the listener's anchor toolchain): disputed — each farm attempt resolves the toolchain in the worktree and runs locally when that fails (`internal/gatecli/farmattempt.go:184`, `:437-439`); D6 now names that path.
- F12 (program list and extra toolchain): fixed — D6 lists programs per language and sends an extra python toolchain alone.
- F9, F13 (deleted modules and inert paths): fixed — D2 joins deleted paths into the match set and defines an inert path.
- F10 (unpinned uv facts): fixed differently — the observed `uv python find` and `uv export` results and uv's portability sentence are in Constraints; the three facts that need a managed CPython or a Python run are an open risk the tests observe first.
- F11 (a failing conftest exits 4): fixed — a D4 bound and a Constraints fact.
- F14, F15 (acceptance criteria): fixed — the farm row's second run is within one call, and D9's checks sit in D9's text behind a `Review:` bullet.

### Round 2

- F16 (no carrier for the farm's JUnit path): fixed — the hub renders `--junit-xml="$LYM_JUNIT_FILE"`, a `farmwire` constant the farm sets in the run's final env for a request that asks for the file; `farmBar` keeps a multi-invocation `results: junit` tier local.
- F17 (red-first's import error exits 4; no channel to the XML): fixed — Constraints cite pytest 9.1.1's node-id path, D4 reads its verdict from a JUnit file red-first owns at any exit code, reads unjudged from a file with no test case, and drops `--continue-on-collection-errors`, which a node-id run ignores.
- F18 (the farm holds only the anchor's toolchain): fixed with option (a) — the anchor holds `gate.build`'s `.venv` (D8), and an attempt whose toolchain is neither provisioned nor held runs locally before sending; the version form is `3.12.7+uv0.13.9`.
- F19 (three unpinned uv facts): fixed differently — the `uv python dir`, venv-reference, find-links path and `uv venv --relocatable` sentences are in Constraints, and `gate.build` uses `--relocatable`;
  no uv page states that a managed CPython runs from another directory, so that one fact stays an open risk for the parent.

### Round 3

- F20 (a managed CPython's relocatability deferred to the operator): fixed with option (a) — D6's bound states the cost: a failing farm `gate.build` or tier command fails the tier with no local rerun, read in `internal/gaterun/attempt.go:80` and `internal/gatecli/farmroute.go:422-438`;
  the Open risks bullet stays, and the tier1 farm test observes the fact.

## Question ledger

- Resolved (parent, #5869): plan glyphs wait on quarry; other parts independent of quarry.
- Resolved (parent, #5873): the plan-glyph part is designed here and filed by raddle as its own task waiting on quarry v0.5.0 (D9).
- Resolved (parent, #5879, #5881): quarry's Python forms are final; v0.5.0 has no date (D9).
- Auto-pick: one scoper table with a python row, moving the existing scoper branches into it (D1) — PATTERN-code-conventions.
- Auto-pick: imports read from every import statement, resolved by path suffix, with conftest scoping (D2) — answers the entry's "how far the scoper reads imports".
- Auto-pick: card scope runs as diff under the python scoper until D9 lands (D1) — a Python plan cannot validate before then.
- Auto-pick: a `pytest` counter with `results: junit`, exit 5 a zero-test pass (D3).
- Auto-pick: red-first in checkout mode with node ids, a collection error counting red (D4).
- Auto-pick: pytest the only runner; lym runs no interpreter for gating; `.venv` per worktree made by `gate.build` (D5) — answers the entry's interpreter and runner questions.
- Auto-pick: the farm's python toolchain is a uv-managed CPython with uv carried in its `bin`; without one the Python runs stay local (D6).
- Auto-pick: farm dependencies are `uv.lock` version 1's registry wheels, fetched by URL with hash checks, filtered by tags, kept flat in one wheel directory with a marker per name and version; unsendable locks keep runs local (D7).
- Auto-pick: a TOML library joins `go.mod` to read `uv.lock` (D7) — no TOML reader exists in go.mod.
- Auto-pick: the project stays out of `.venv` and imports through pytest's `pythonpath` (D5) — from the lens review.
- Auto-pick: `.py` joins the shell guard's source files (D10) — from the lens review.
- Resolved: uv's offline find-links install rests on its documented `--offline`, `UV_FIND_LINKS` and find-links path sentences (Constraints) — round 2, F19.
- Auto-pick: a python hub's anchor holds the `.venv` the listener provisions from, and a worktree of another toolchain runs locally (D6, D8) — round 2, F18 option (a), since provisioning per attempt would change the listener's one-provision-per-connection protocol.
- Auto-pick: accept the risk that a uv-managed CPython does not run from the farm's toolchain directory, with its cost in D6's bound (Open risks) — round 3, F20 option (a); no uv document states it, and observing it needs a Python run that `shuttle.deny_python` refuses.
- Auto-pick: the farm listener drains when the anchor's toolchain changes, so a rebuilt anchor `.venv` reaches the farm (D6) — round 2 self-check.
- Auto-pick: a pytest farm run returns its JUnit file in the run result, bounded at 32 MiB (D3) — round 1, F1.
- Auto-pick: red-first keeps the head's text of test-side directories and pytest settings files (D4) — round 1, F3 and F4.
- Auto-pick: an extra python toolchain on a hub of another language travels with no dependencies (D6) — round 1, F12.
