```yaml
lens: fix-way-forward
outcome: reported
```

Task: check the ways forward the fix introduced in the decision record (lens fix-way-forward).

1. **MEDIUM: D4, "a key no entry covers is refused too" with "the operator or the sandbox's hub orch, writing from the sandbox's prime, as the way forward".**
   - **Summary:** for an uncovered key, the named way forward is usually a dead end.
   - **Evidence:**
     - Keys no `Categories` entry covers include misspelled keys, retired keys and old names of moved keys. `internal/configengine/layers.go` says retired keys "stay out of Categories".
     - The orch's or operator's write from the prime is refused too. `configengine.Set` in `internal/configengine/set.go` returns "unknown config key(s): … (known: …)", or the moved-key error that names the new path.
     - D4 refuses before the child runs, so the caller never sees that useful message. It is sent to another session for a write that cannot succeed.
   - **Change:** for an uncovered key, have the refusal say that the module classifies no such key. Its way forward should be to check the name with `lym sandbox <shortname> config <module> --print`, or the new path when the spec's `MovedKeys` or `MovedAway` holds the key. Keep the orch or operator route for classified keys and marker values.

2. **MEDIUM: D6, step 3, "It opens through `Root.OpenRoot` one root for each of `_lym/`, `.lym/logs/`, `.lym/loom/` and `.lym/shed/`".**
   - **Summary:** the steps do not say what happens when one of the four directories does not exist, so a literal implementation fails the whole read.
   - **Evidence:**
     - `Root.OpenRoot` returns an error for a missing directory.
     - The old text opened one root at `.lym/`, where a missing subdirectory only meant fewer files listed.
     - These directories hold run state. `resumeFromRunState` in `internal/loomcli/resume.go` creates the status lock's directory itself, because "A pair re-created from its branch lacks that directory while the status file is there". Such a task could not list even its `_lym/` files.
   - **Change:** say that an absent directory holds no files. The listing skips it, and a path under it fails as not found.

3. **LOW: D6, step 2, "It refuses when any component … is itself a symbolic link".**
   - **Summary:** this refusal names no way forward, unlike the other refusals in D3, D4 and D5.
   - **Evidence:** the caller cannot repair the link, since no row writes the sandbox's records worktree. A bare refusal leaves it nothing to do but retry.
   - **Change:** have the refusal name the linked component, and the sandbox's orch or the operator to restore the directory.

These ways forward hold:
- D5's `shuttle.tenting` request passes D4's Confinement exception on an untented sandbox.
- The new tier 0 rows can be built from specs and requests alone.
- Both new smoke links can be planted by the test on the host, with the `_lym` replacement run last.

No further tool calls were made, and no throwaway repository was created.
