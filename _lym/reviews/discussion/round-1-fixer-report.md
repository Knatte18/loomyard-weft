---
dispositions:
  - id: F1
    disposition: fixed-differently
    reason: "Took option (a), but the file travels back in new results-chunk frames ahead of the run's result, each of at most farmwire.MaxChunkBytes, not inside farmwire.RunResult: a frame body is capped at farmwire.MaxFrameBytes (64 KiB, internal/farmwire/conn.go:20), which a JUnit file of a few hundred tests passes. Bound 32 MiB; a missing or larger file leaves the attempt with no verdict, and farmRerunCause reruns it on this machine."
  - id: F2
    disposition: fixed
  - id: F3
    disposition: fixed-differently
    reason: "The proposed marker, a directory holding a test file or a conftest.py, would make every source module test-side when a conftest.py or a test file sits at the root. D4 defines a test-side directory as one holding a test file that is not the tier's dir, plus the directories below it; a conftest.py does not mark one. Bounds name a source module beside its tests and a new helper in the tier's dir itself."
  - id: F4
    disposition: fixed-differently
    reason: "Uses F3's test-side directory rule in place of the proposed conftest-or-test-file marker, for the same root conftest.py reason; otherwise as proposed, with pytest settings files keeping the head's text and that bound stated."
  - id: F5
    disposition: fixed
  - id: F6
    disposition: fixed-differently
    reason: "The proposed per-edge rule keeps a package reached only through a Windows-only package, whose own edge has no marker (self-check, fix-proposal and fix-claims). D7 instead keeps a version reachable from the project over edges whose markers are true on the farm, and also evaluates implementation_name and platform_python_implementation as CPython. The marker keys were pinned from a recorded uv.lock (version 1, revision 5)."
  - id: F7
    disposition: fixed
  - id: F8
    disposition: disputed
    ground: premise false
    rebuttal: "A farm run does not use the listener's start-up toolchain. Each farm attempt resolves the toolchain in the worktree through farmlisten.CallerToolchain and puts it in the run request; when that resolution fails, the attempt already runs on this machine, naming that the worktree's toolchain is unknown. D6's original text, which resolved in the worktree and kept the run local, matched that path. D6 now names it, and no farmBar case is added, since the call cannot see the listener's state (self-check, fix-way-forward)."
    evidence:
      - internal/gatecli/farmattempt.go:184
      - internal/gatecli/farmattempt.go:437
      - internal/gatecli/farmattempt.go:439
  - id: F9
    disposition: fixed
  - id: F10
    disposition: fixed-differently
    reason: "Pinned the facts that can be observed here: uv 0.13.9's uv python find and readlink in a throwaway project, uv export with and without --no-emit-project, and uv's 'self-contained, highly-portable' sentence. D7's build names --no-emit-project. Three facts stay unobserved: a managed CPython's symlink chain, since none is installed; a copied .venv or CPython running, since shuttle.deny_python refuses Python in this session; and an offline find-links install, since no wheel is available offline. They are an Open risk the tier1 farm test observes first, and that test now skips with no managed CPython."
  - id: F11
    disposition: fixed
  - id: F12
    disposition: fixed
  - id: F13
    disposition: fixed
  - id: F14
    disposition: fixed
  - id: F15
    disposition: fixed
---

# Round 1 fixer-report

## Changes

Every change is in `_lym/discussion/decision-record.md`, and round 1 is recorded in `_lym/discussion/support-log.md`.

- F1 (fixed differently): D3 adds the farm route for a `results: junit` tier.
  The file is written in the farm run's temporary directory, outside the tree, and comes back in results-chunk frames, bounded at 32 MiB.
  A missing or larger file leaves the attempt with no verdict, so the tier reruns locally, and D3's Bound names this.
  D3's tier0 row, the farm acceptance row and D8's farm bullet were updated to match.
- F2: D4 adds `--continue-on-collection-errors` and reads red from the XML before the exit code.
  Exit 2, 3 or 4 fails red-first only when it has no judged test.
  The pytest source fact is in Constraints, and the tier1 row expects exit 1 for the import-error case.
- F3, F4 (fixed differently): D4 keeps the head's text of three groups of changed files.
  These are changed test files, changed `conftest.py` files, and every changed file in a test-side directory.
  It also keeps the head's text of pytest settings files (`pyproject.toml`, `pytest.ini`, `setup.cfg`, `tox.ini`).
  Bounds cover settings tables taken from the head, a source module beside its tests, and a new helper in the tier's `dir`.
  The tier0 row places the base-text source module under `src/`.
- F5: D1's row records whether red-first runs the shared build: true for dotnet, false for python.
  D4 skips the shared build.
  D5 says red-first reaches `.venv` through the link.
  The tier1 row checks that the worktree's `.venv` is unchanged.
- F6 (fixed differently): D7 decides what the farm needs by reachability from the project over edges whose markers are true.
  It evaluates the platform, implementation and version terms, and states the sdist-only bound.
  The tier0 row adds a Windows-only package, a package reached only through one, and a fork-marked second version.
- F7: D7 states the wheel filter by its three tags. The tier0 row adds a `cp39-abi3` wheel on a `cp312` toolchain.
- F9: D2 adds deleted and renamed-away paths to the match set. The tier0 row adds the deleted-module case.
- F10 (fixed differently): Constraints pin the observed uv results, the uv documentation sentence and the `uv.lock` marker keys.
  D7 names `--no-emit-project`.
  Open risks hold the three facts that could not be observed.
  The farm row skips when no managed CPython is installed.
- F11: D4's Bound and Constraints cover a `conftest.py` that fails to import, which exits 4.
- F12: D6 turns the program into a list per language and sends an extra python toolchain alone, with its bound.
- F13: D2 defines an inert path as a `gate.inert_paths` match.
- F14: the farm row's second run is a second tier run of the same call, started from the copied kept build.
- F15: D9's checks moved into D9's own text, and the acceptance bullet became a `Review:` bullet.
- F8 (disputed): D6 now names the existing per-attempt resolution in the worktree and its local fallback.

No test was added or changed, since the target is a decision record, so no red-check applies.

## Self-check

Each fork returned a report.

- fix-consistency, LOW, D5 not updated for red-first's link: fixed.
- fix-consistency, LOW, D8 farm bullet lacking D3's bound: fixed.
- fix-consistency, LOW, Open risk naming the tier0 test: fixed; it names only the tier1 farm test (merged with fix-claims MEDIUM and fix-way-forward MEDIUM 2).
- fix-consistency, LOW, D4 row not placing the source module: fixed.
- fix-claims, BLOCKING, D6's anchor-path toolchain contradicting the per-attempt resolution: fixed; D6 is reverted to the worktree resolution, and F8 is disputed (merged with fix-way-forward MEDIUM 1 and fix-proposal MEDIUM 3).
- fix-claims, MEDIUM, a transitive package of a Windows-only package kept: fixed by the reachability rule (merged with fix-proposal MEDIUM 2).
- fix-claims, MEDIUM, Open risk test: merged above.
- fix-proposal, BLOCKING, the JUnit file cannot fit a 64 KiB frame: fixed with results-chunk frames.
- fix-proposal, MEDIUM, transitive markers: merged above.
- fix-proposal, MEDIUM, anchor toolchain on a worktree with another Python: fixed by the D6 revert (merged above).
- fix-proposal, LOW, implementation markers counted true: fixed; D7 evaluates them as CPython.
- fix-way-forward, MEDIUM, `farmBar` unable to see the listener's state: fixed by the D6 revert (merged above).
- fix-way-forward, MEDIUM, a farm test on a machine with uv but no managed CPython: fixed; the farm row skips there.

## Disputed

- F8, premise false. A farm attempt resolves the toolchain in the worktree and runs locally when that fails (`internal/gatecli/farmattempt.go:184`, `internal/gatecli/farmattempt.go:437`, `internal/gatecli/farmattempt.go:439`).
  The listener's start-up toolchain (`internal/gatecli/farm.go:139-144`) does not reach a run request.

## Deferred

None.

## Rulings

None.
