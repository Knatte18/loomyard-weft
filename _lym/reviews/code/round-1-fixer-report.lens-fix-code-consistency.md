```yaml
lens: fix-code-consistency
outcome: reported
```

Task: consistency check of the fix change set (fix-code-consistency lens).

**Sets left unchecked:** none.

**Findings**

1. **MEDIUM.** Changed text: `credentialPaths` in `internal/machinecli/restorebytes.go`, and the credential claims in `internal/restorebytes/doc.go`, `internal/machinecli/doc.go` and `_lym/landing/summary.md`.
   - **Summary:** under the report's documented empty-home call (`HOME=<empty directory> lym machine restore-bytes`), the real user's lym credentials stay readable to the restore.
   - **Evidence:** `githubclient.CredentialDir`, `OldPlaceTokenFiles`, `GHHostsFile` and `tenting.NodeConfigFiles(home)` all resolve from the overridden `HOME`, unless `XDG_STATE_HOME`, `LYM_STATE_HOME` and the like point elsewhere. The withheld paths therefore lie under the empty directory, while `readRules` grants the real home with everything else. `docs/benchmarks/cold-restore-bytes.md` under "Reproducing" still tells the reader to prefix a call with `HOME=<empty directory>`. The docs say the restore reads none of the token files a tent check probes.

2. **LOW.** Changed or affected text: `docs/benchmarks/cold-restore-bytes.md`, under "Method".
   - **Summary:** "Landlock let it write only the clone and the measurement's own directory" no longer matches the verb.
   - **Evidence:** the restore's temp directory is now a session directory outside the run directory, and it is in the writable list (`measure.go`: `[]string{req.Dir, req.RunDir, req.TempDir}`). `summary.md` and `restorebytes/doc.go` were updated to say so. The recorded runs used the older layout, so the sentence is true of them but not of the command the report tells a reader to run.

Sets searched with no leftover: the node-count claim is gone, the `agent` home column and wording are renamed, `refused_requests` is in the envelope and the test, and no "read and execute every path" statement still lacks its exception.

**Tool calls**
1. Grep for node-count and "every path" wording: my context lacked the rest of `docs` and `_lym/landing`. The output was too large to use.
2. Grep for home, "not measured", events-file and envelope wording: the other docs that could repeat them were not in my context.
3. Narrowed rerun of the first grep, because its output had been truncated.

No throwaway repositories were created.
