```yaml
lens: code-scope
outcome: reported
```

Task: code-scope lens. I traced each change in the diff to the goal points of the board entry and listed the decisions each change builds.

**Decisions.** The record holds only `## Goal` and has no `Added after Discussion` entries, so the decisions are the entry's two Idea bullets:
- **G1:** a Go check in `record-batch` and in fabric's commit path refuses a commit that adds a path matching a deny-list of secret-file patterns.
- **G2:** the list ships with lym, and a hub may add patterns in its config.

**Per change:**
- **C1** is the new leaf package `internal/secretpath` (shipped `.env`, `*.pem`, `id_rsa`, `credentials*` and `secrets.y*ml`; `Matcher`, `New`, `Hits`, `Describe`; `doc.go`, `leaf_enforcement_test.go`, `testmain_test.go`, `secretpath_test.go`). It traces to G1, the deny-list check, and G2, shipped plus added patterns.
- **C2** is the `secret_paths` key in fabric config: `SecretPathsKey`, the `Config.SecretPaths` field, `SecretPathMatcher`, `LoadSecretPathMatcher`, the `ConfigSpec` `CategoryGuard` row, the `template.yaml` line, and the `config.go` header and doc rewording. It traces to G2, hub-added patterns in config.
- **C3** is `gitrepo.Repo.NewPathsIn` and its pin in `cmd/lym/gitrepoboundary_test.go`. It traces to G1 on the fabric side, by listing the paths a commit would add. The pin is forced by the new method.
- **C4** is the `Fabric.Commit` refusal: `refuseSecretPaths`, the `Commit` doc, the `commit.go` header, the `doc.go` paragraph, and the `weft_verbs.go` help text. It traces to G1 on the fabric commit path. The doc and help edits are forced by the behaviour change.
- **C5** is `gitrepo.Repo.AddedFilesBetween`, the `websterengine` `Git.AddedPaths` interface method, `realGit`, `addedPaths` in `gitwrap.go`, and the `fakeGit.added` member. It traces to G1 on the `record-batch` side, by listing the paths a batch's commits added. The fake is forced by the interface change.
- **C6** is the `RecordBatch` check: `failOnSecretPaths`, `RecordDeps.SecretPaths`, the `recordbatch.go` and `doc.go` docs, and the webstercli wiring (the `secretPaths` loader in `wireHub`, the load in the `record-batch` verb, and its help text). It traces to G1 (record-batch) and to G2, since the hub's patterns reach webster.
- **C7** is the `pattern/` entries (`PATTERN-fabric-boundary.md` and the `internal/secretpath` section of `PATTERN-leaf-packages.md`). These are forced: the rule documents must describe the new refusal and the new leaf.
- **C8** is the tests: `TestCommit_SecretPath_RefusedAndCommitsNothing`, `TestLoadSecretPathMatcher`, the local-layer `secret_paths` row, the `TestConfigTemplate` additions, the `gitrepo_test.go` steps and header, and `TestRecordBatch_SecretFileFailsBatch`. These are forced by C1–C6.

**Per decision:**
- G1 is built by C1, C3, C4, C5 and C6.
- G2 is built by C1, C2 and C6 (`webstercli` loads `fabric.yaml`'s patterns).

**Findings.** None. Every hunk traces to G1 or G2, or is an edit that a traced change forces. Both decisions are built. No commit carries a `Pattern-Departure:` trailer, and none is needed.

`recover-batch` is outside the check, and the summary says so. That matches the entry's literal naming of `record-batch`, so it is no scope finding. Whether recovery batches can bypass the guard belongs to code-correctness.

Tool calls: none. I created no throwaway repository.
