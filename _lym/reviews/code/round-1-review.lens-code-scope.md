```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. Trace each change in the diff to a goal point of the decision record, and each goal point to the changes that build it.

**Goal points.** The record holds no `Added after Discussion` entries, so the goal points come from `## Goal` alone.
- **G1:** close the launch-script gap. Either write the scripts under a directory that tenter's policy does not grant to sessions, named through `internal/lymdirs`, or type the whole wrapped line.
- **G2:** before either fix, check which directories the hub's `_tenter` policy grants.
- **G3:** the goal's second paragraph records the earlier run's arbiter ruling and that run's landing statement. It is background and asks this run for no change.

**Changes in the diff and what they trace to**
- **C1:** `lymdirs.ReedLaunchDirName` and its line in the package doc (`internal/lymdirs/dirs.go:185-189`, `doc.go:16`). Traces to G1: it names the directory through `lymdirs`, as G1 asks.
- **C2:** `Engine.launchScriptDir` now resolves `<user state dir>/reed-launch/<anchor hash>`, and `launchScriptPath`, `stageLaunchScript` and `removeLaunchScripts` take that directory (`internal/reedengine/panebin.go:340-391`). Traces to G1. It takes the "directory tenter does not grant" branch.
- **C3:** call sites rewired to the new resolver: `spawn.go:130-139`, `strand.go:425/499/661`, `replace.go:107`, `lifecycle.go:971-975`, and the error text that names `launchDir` in `spawn.go:274`. Forced by C2.
- **C4:** `standalonestate.Hash8` and `hash8For` split out of `derive` (`internal/standalonestate/standalonestate.go:92-136`). Forced by C2, which needs the anchor's hash without deriving a state directory. The second commit's subject states exactly that.
- **C5:** `internal/reedengine/doc.go:118-120` says where the scripts lie and why. Forced by C2: the package doc described the launch path.
- **C6:** tests updated: `launchScriptDirOf`, the outside-the-worktree assertion, and the write-failure fixtures in `spawn_test.go`, `panebin_test.go`, `launchscript_cleanup_test.go` and `launchscript_integration_test.go`. Forced by C2's signature and location change.
- **C7:** the `pattern/PATTERN-lym-files.md:76-78` bullet under Machine-wide state. Forced by C1 and C2. That entry's rule says per-user state directories are named in `lymdirs` and placed by the rule, so a new directory there belongs in its background.

**Goal points and the changes that build them**
- **G1:** built by C1 and C2, with C3–C7 forced by them.
- **G2:** this is a step before coding and asks for no code. `_lym/landing/summary.md:17-21` records the check: the shipped templates grant nothing under the user state directory, and this hub has no `_tenter`. No diff change is expected.
- **G3:** asks for no change, and none is made.

**Findings:** none. Every change traces to G1 or is forced by a traced change, and no goal point is left unbuilt. Whether the chosen directory stays ungranted, for example because no guard enforces it, is a correctness question outside this lens.

Tool calls: none. Throwaway repositories created: none.
