```yaml
lens: walkthrough
outcome: reported
```

Walkthrough lens: I ran each decision's mechanism step by step on one concrete case.

**Findings**

1. **MEDIUM, D9: the "before" git-call figure has no defined source when a baseline is missing.**
   - D9 takes the before figure from the package's tier1 baseline in `lym gate report`.
   - Notes for the plan writer instead say to measure on the merge base before the first card edits a test. That is a run, not a baseline read, so the two disagree.
   - The CLI map found no baseline record naming either package. `PATTERN-test-speed` says a tier with no baseline is judged against the lowest tier covering it. That fallback would give a tier0 figure for a tier1 claim.
   - Evidence: D9's text, the Notes bullet, the webstercli agent's §6, and `PATTERN-test-speed` "A tier with no baseline…".
   - Fix: name one source. Prefer a whole-package tier1 run on the merge base, read from `lym gate report`'s `package_costs`, with the run named as evidence that it reached the package.

2. **MEDIUM, D3 and D5: the grounds given for keeping the scripted master are wrong.**
   - D3 keeps the scripted `MasterHandle` because it "stand[s] for the LLM session".
   - In production, repository modules fill that seam: `webstercli/cli.go` and `loomcli/cli.go`, each through `runnerMasterStarter.StartMaster`.
   - Under `PATTERN-test-stand-ins`, a fake of a seam that another module fills simulates that module. The fake survives only under the clause for "an interface many modules fill".
   - Evidence: grep of `MasterHandle` fillers.
   - Fix: restate the bound on that clause. A scripted master may script session outcomes, never the answer of a `runnerMasterStarter`.

3. **LOW, D4: the shared engine rig has an import constraint the record never states.**
   - D4 has the engine rig copy a template through `hubforge`, which `websterengine`'s tests never use today; they use gitkit scratch repos.
   - `hubforge` itself imports `websterengine`, so the rig and its flows must live in package `websterengine_test`. An in-package test file can never use the rig.
   - `PATTERN-leaf-packages` also bars `gitkit.CopyRepo` outside `lymcwd`. So the "repository template" D4 mentions must also come from `hubforge`.
   - Evidence: `go list -deps ./internal/hubforge` shows `websterengine`, and the leaf-packages gitkit section.

4. **LOW, D2: whether the `planindex` delta's rules move is unclear.**
   - D2 moves record-batch's "post-batch outcome over the delta `planindex` computes: handle binding, scope guard, drift".
   - The batch-tests agent placed part of binding and drift in `planindex` and `runplan`. D7 and Scope keep a lower package's rules where they are.
   - The record doesn't say whether only `websterengine`'s interpretation of the delta moves.
   - Evidence: the batch-tests agent's §2 and §4, and the grep of `recordbatch.go` ("The done checks, handle binding and drift detection all need the parsed plan").

**Decisions walked**

| Decision | Case | Purpose met? |
|---|---|---|
| D1 | Reset refusal on an octopus merge base: the engine reads the merge bases, translates them into core facts, and the core returns the refusal with its words | Yes |
| D2 | Record-batch drift on a later card | Mostly; see finding 4 |
| D3 | `runlevel_test`'s 13 fakeGit tests become core rows or run-level flow steps | Yes for git; the master stand-in's grounds are off (finding 2) |
| D4 | The engine rig built through `hubforge` | Yes, with the import constraint unstated (finding 3) |
| D5 | Verify-gate flow: dirty tree, then a clean pass after a commit, then a parent merge above the fix base | Yes |
| D6 | The reset verb through cobra on a host hub with a planted link | Yes |
| D7 | The duplicate `Regression330` tests: one becomes a row, the other is deleted | Yes |
| D8 | Cap set to the post-cut count of the rig's builder call sites | Yes |
| D9 | `webstercli` before and after figures | Not met (finding 1) |
| D10 | The entry line fits the headroom | Yes |

**Tool calls**
1. A grep of `MasterHandle` fillers and `hubforge` use in the engine's tests, because my context lacked who fills the master seam.
2. `go list -deps` of `hubforge` and the copy helpers, because my context lacked `hubforge`'s imports.
3. A grep of `planindex` and of the binding, scope and drift functions, because my context lacked where those rules live. It found nothing.
4. A grep of `planindex` users and the post-batch rule lines in `recordbatch.go`, to follow up call 3.
