---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: design
    origin: "lens:existing-paths"
    location: _lym/discussion/decision-record.md:218
    summary: "On a hub whose vitest tiers go to the farm, nothing makes the worktree's node_modules: gate.build runs locally only for a tier placed on this machine or a local rerun (internal/gatecli/farmroute.go:468, :612), and a farm-placed tier sends it to the farm instead (farmBuild, :483-489). D2's sentence 'Locally it makes the worktree's node_modules' (decision-record.md:69) is false there, and D10's way forward, 'a gate call whose tier runs the shared build', goes to the farm again, so red-first on a fresh farm-hub worktree never runs, against PATTERN-refusal-way-forward. The same D10 change removes Python red-first's only route to a .venv in a worktree that has none: linkVirtualEnvironments skips a missing .venv (internal/gatecli/redfirstpython.go:221-223) and today the checkout's shared build makes one, which red_first_shared_build false now stops."
    fix: "In D10 (decision-record.md:218-220), name as the way forward a gate call run on this machine, `--host local` (hostFlag in internal/gatecli/farmroute.go, value beamsetting.GateHostLocal), whose tier sets shared_build; or decide that red-first runs gate.build in the worktree, not the checkout, before it links, whenever the linked directory (node_modules, or Python's .venv) is missing. Apply the same rule to the python-checkout kind and say so in D10's paragraph on red_first_shared_build, since that paragraph stops the build Python relied on. Correct D2's 'Locally it makes the worktree's node_modules' sentence (decision-record.md:69) to name the farm case, carry the way forward into D17's docs/typescript-hub.md bullet, and add the farm-placed case to the D10 acceptance criterion."
  - id: F2
    severity: BLOCKING
    class: design
    origin: "lens:bound-breaker"
    location: _lym/discussion/decision-record.md:71
    summary: "D2's gate.build runs `npm ci` on every gate call, and npm ci removes node_modules before it reinstalls. Gate calls in one worktree with different words start separate runs (the key hashes the verb, run directory and words, internal/gatecli/doc.go:877), so one call's build deletes the node_modules a concurrent call's vitest tier, or D10's red-first checkout through its link, is reading. The concurrent tier fails spuriously, and a red-first test file that then fails to load reads red by D10 step 2, a false pass of the red-first check. D10's missing-node_modules check runs only before the run starts. Python's build adds to an existing .venv (docs/python-hub.md:53-56) and never had this race."
    fix: "In D2 (decision-record.md:67-72), make the documented build leave an installed node_modules in place when the lock has not changed, for example `{ [ -f node_modules/.package-lock.json ] && [ ! package-lock.json -nt node_modules/.package-lock.json ]; } || npm ci --ignore-scripts` before `npx tsc --noEmit`, and replace the sentence 'npm ci reinstalls on every call, the price of a node_modules that always matches the lock' with that rule. Unverified, since Node is absent on this machine: that npm 7+ writes its hidden lockfile at node_modules/.package-lock.json on `npm ci`; the D14 real-npm test pins it. State the remaining bound in D2, D10 and D17's docs/typescript-hub.md bullet: a lock change while another gate call of the worktree runs fails that call's vitest tiers. Carry the new build command into D17's bullet and the D17 review criterion."
prior:
  - id: F1
    status: resolved
    answer: "Settled by the added entry 'Added after Discussion (parent, 2026-12-07): Unobserved npm and vitest facts stay unpinned', with its fallbacks spelled by 'Added after Discussion (arbiter, 2026-12-07): F1: the four npm and vitest facts stay unpinned until the D11, D13 and D14 tests run'."
  - id: F2
    status: resolved
    answer: "D2 now makes node_modules through gate.build's `npm ci --ignore-scripts` and the farm installs through the same build. The farm-placed case this fix did not reach is new finding F1."
  - id: F3
    status: resolved
  - id: F4
    status: resolved
  - id: F5
    status: resolved
    answer: "D10 states today's behaviour and the change. The Python worktree with no .venv that the change leaves without an environment is part of new finding F1."
  - id: F6
    status: resolved
  - id: F7
    status: resolved
  - id: F8
    status: resolved
    answer: "Accepted the fixed-differently reason: a dir_suffixes entry would make helpers test files of the row, so the reader's test-side rule is the right seam."
  - id: F9
    status: resolved
  - id: F10
    status: resolved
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
  - id: F16
    status: resolved
  - id: F17
    status: resolved
  - id: F18
    status: resolved
  - id: F19
    status: resolved
  - id: F20
    status: resolved
  - id: F21
    status: resolved
---

### [BLOCKING] A farm hub's worktree never gets node_modules, and red-first's way forward cannot make it

**Location:** `_lym/discussion/decision-record.md:218` (D10), with D2 at `:69`

**Issue:** A tier placed on the farm sends `gate.build` as the farm run's first command (`farmBuild`, `internal/gatecli/farmroute.go:483-489`); the local `runBuild` runs only on local placement (`:468`) or a local rerun (`:612`).
A red-first check runs in a checkout, which `farmcore.RunBar` keeps local (`BarCheckout`), and with `red_first_shared_build: false` it builds nothing there.
So on a farm-enabled TypeScript hub the worktree holds no `node_modules`, D10 fails with its missing-`node_modules` cause, and the call it names as the way forward goes to the farm and leaves the worktree as it was.
The interactions lens found the same defect and its Python half: `linkVirtualEnvironments` links no `.venv` the worktree lacks (`internal/gatecli/redfirstpython.go:221-223`), and the build D10 now stops is what made one in the checkout.

### [BLOCKING] D2's npm ci deletes node_modules under a concurrent gate call

**Location:** `_lym/discussion/decision-record.md:71` (D2)

**Issue:** `npm ci` removes `node_modules` before installing, on every gate call.
Gate calls of one worktree with different words run as separate runs (`internal/gatecli/doc.go:877`), and no rule keeps them apart.
A vitest tier of one run, or a red-first checkout reading the worktree's `node_modules` through its link, then loses its packages mid-run: the tier fails for no fault of the change, and a red-first test file that fails to load reads red by D10 step 2, so the red-first check passes falsely.
The bound-breaker lens rated this MEDIUM; I raise it to BLOCKING because it corrupts a gate verdict on the row's one supported setup, a break the rubric counts as critical.

## Focus verdicts

- D10, D13 and D14's npm and vitest facts rest on a stated parent answer, not on observed results: the parent's and the arbiter's added entries keep all four unpinned until the D11, D13 and D14 tests run, and the arbiter entry spells each fact's fallback.
- A fresh worktree: locally, `gate.build` installs with `--ignore-scripts`; on the farm the same build installs offline from the run's cache, and the no-scripts bound holds only as far as the hub's own build command keeps the flag, which D14 states. A kept build tree stores the installed `node_modules`, keyed per gate call (`internal/gatecli/farmroute.go:483-489`), and `copyTree` keeps the `.bin` symlinks (`internal/farmserve/buildstore.go:127-133`). The farm-hub case breaks (F1), as does the per-call reinstall (F2).
- Lock entry to farm cache: D13 reads every `node_modules/` segment at any depth, `Version` folds the version and hex digest, `heldFiles` gives the one `_cacache/content-v2/sha512/...` path that is also the held marker, and D14's run-preparation method makes the run's cache and link; `language.runSettings` passes only the root to a dependency kind's `settings`, so the new seam is needed. Not a defect.
- vitest red-first and narrowed runs: helpers under `test`, `tests` and `__tests__` keep their working-tree text through the reader's test-side rule; a vitest root other than the tier `dir` is a stated bound; nested tsconfig aliases run Whole; a narrowed share matching no file passes through `--passWithNoTests`. Each is decided or bounded.
- Counter- and C#-specific branches: D3 replaces `RunFacts.VSTest` and `JUnitResults` with declared facts set in `farmroute.go`; D5 moves every `glyph.CSharp` reference outside `alphabet.go` (`validate.go:543`, `:1390`, `glyphref.go:39`, `batcher/boundary.go:65`) behind the plan kind or the alphabet table. Not a defect at BLOCKING level.

## Rejected

- Interactions F-B and bound-breaker 5 (Constraints still names two npm facts, against the arbiter entry's four): a non-blocking consistency finding, below this incremental round's bar; the arbiter entry in the record carries the four facts and their fallbacks, and added entries take precedence for the plan writer.
- Interactions F-C (whether vitest writes a JUnit file when its filter matches no file on a red-first run): below the incremental bar, and of the same class of unobserved vitest fact the parent's entry leaves unpinned until D11's recordings.
- Walkthrough 1 (D5's `targetdirs.go` fallback behind the csharp plan kind is dead; the re-sign code is alphabet-keyed, not a plan kind): LOW, below the incremental bar.
- Walkthrough 2 (D3's registry entry lacks a duty for D11's narrowed-only word): LOW, below the incremental bar.
- Bound-breaker 2 (D6 changes layout without a protocol bump): MEDIUM, below the incremental bar; the farm start script also fetches the hub's own `lymfarm` build when the installed one differs (`docs/gate-farm.md:70-75`), which narrows the mixed-build window.
- Bound-breaker 3 (an official tarball unpacked into `/usr/local` gets a misleading cause): LOW, below the incremental bar.
- Bound-breaker 4 (D9 does not name `moduleSuffixes`, `rootDirs` or a self-reference through `exports`): LOW, below the incremental bar.
- Interactions F-A: merged into F1.
