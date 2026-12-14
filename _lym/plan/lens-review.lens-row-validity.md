```yaml
lens: row-validity
outcome: reported
```

Lens: row-validity. Each planned test row checked for whether its input reaches its branch, whether it would fail on wrong code, and whether it is needed.

**Findings**

1. **BLOCKING** — Card 6, `TestListHubs` (D3 criterion): as written, the fixture cannot produce the state its asserts expect.
   - Every hubforge hub is cloned with the shortname `tst` (`internal/hubforge/hub.go:80-82`, `const TestShortname = "tst"`, used at `hub.go:368`). So the three hubforge hubs, and the fourth recorded hub that "reads the first hub's shortname", all read `tst`.
   - That makes three asserts fail:
     - "/h/<first shortname> answers 409 naming both": four paths read that shortname, not two.
     - The handed hub "rewritten to the second hub's shortname" changes nothing, because it already reads `tst`.
     - "the picker lists the first hub and the fourth with both paths" sees every hub doubled.
   - The card must give the first and second hubs distinct shortnames with `fabricengine#WriteShortname` before `Records.Record`. It must also say which hubs then share a shortname, so each "naming both" assert sees exactly two paths.

2. **BLOCKING** — Card 5, `Run` step 5 (decision reexec-identity): a failed exec leaves a server with no listener and no lock, and no row reaches that branch.
   - `selfexec#Watcher.CheckWith` runs `beforeExec` before the exec (`internal/selfexec/selfexec.go:89-91`). On failure it calls `failed(err)` and returns, and the process keeps running (`selfexec.go:92-98`).
   - Card 5's `beforeExec` closes the listener, the HTTP server and the lock. Its "A failed exec is logged and the server goes on" leaves a process with no listener and no lock. A new `serve` can then start beside it.
   - The card must say what `failed` does: exit cleanly, or rebind and retake the lock. `TestRun` needs a row where the fake `CheckBinary` calls `beforeExec` and then `failed`.

3. **MEDIUM** — Card 5, `TestRun`'s re-exec row: the planned assertion touches process-global state.
   - The row asserts that `ReexecEnv` is set after `beforeExec`. `beforeExec` sets it with `os.Setenv` in the test process, which leaks into the package's other tests.
   - The `TestRun` model it copies runs parallel subtests (`internal/boardserve/run_test.go:331-334`). Card 4's `TestServer` and card 7's later reads of `ReexecEnv` would see the value.
   - The card must say that this row runs non-parallel and restores the variable. A better fix is a `Setenv` seam in `Options` that the fake records, with nil meaning `os.Setenv`.

4. **MEDIUM** — Card 7, `TestViewServe_HoldsOneServerAndEndsIdle`: the row "waits for the state file", but the card never says where the test finds it.
   - `standalonestate.UserStateDir` appends `lym` to `LYM_STATE_HOME` (`internal/standalonestate/standalonestate.go:185-189`). The state file is therefore at `<tmp>/lym/hub-view/state.json`, not `<tmp>/hub-view/`.
   - The card must say the test builds its paths as `hubview.Paths(filepath.Join(tmp, "lym"))`. Calling `UserStateDir` in-process would need a non-parallel `t.Setenv`.
   - The card also names no working directory for the `lymbin.RunWithEnv` calls.

5. **LOW** — Card 4, `TestServer`'s Origin rows: the card does not say these POSTs carry a valid cookie.
   - The cookie check runs before the Origin check. A cookie-less POST answers 401, and the row would still pass on a status check that is not exact.
   - The rows must carry the valid cookie and assert exactly 403.

6. **LOW** — Card 4 duplicates card 6 (test economy).
   - Card 4's `TestServer` row "`/h/<shortname>` of two hubs of one shortname answers 409 naming both paths" repeats the 409 that card 6's `TestListHubs` asserts twice, which D3's criterion needs.
   - Drop the card 4 row, or keep it and cut card 6's second 409 assert down to the picker listing.

7. **LOW** — Card 3, `TestValidateLayouts`: the row asserting `layoutStylesheet`'s exact grid lines is not a validation case, but it sits in the validation table.
   - Make it a separate assertion, or a separate subtest, of the same test.

8. **LOW** — Card 4, hand-built `ConfigDirs` in `TestServer`: the card does not say which `configengine.Dirs` field names the temporary directory.
   - `Dirs` has `Anchor`, `Board`, `Records`, `Local`, `NoBoard` and `Prime` (`internal/configengine/layers.go:36-43`).
   - `LoadOrTemplate` falls back to the template only when the directory or file is proven absent (`internal/configengine/config.go:184-192`). A zero `Board` on a hub-wide module may error instead.
   - The card must say a `Board` path with no `_lym/config/view.yaml` is set. The same applies to card 3's template-read row.

Tool calls:
- Grepped hubforge for shortnames, read `CheckWith`'s body and read `stateRootFor`: my context lacked the hubforge shortname constant, the failed-exec path and the per-user state directory's `lym` suffix.
- Read the opening of boardserve's `TestRun`, the `configengine.Dirs` fields and the `LoadOrTemplate` doc: my context lacked the model test's parallelism and the hand-built `Dirs` meaning.
