```yaml
lens: code-scope
outcome: reported
```

Task: the code-scope lens, which maps each change in the diff to the board entry's goal points.

**Decisions.** The answer key is the decision record alone. It has no `Added after Discussion` entries, so the goal points come from the board entry under `## Goal`:
- **G1:** test git allows the `file` transport only.
- **G2:** the `ext::` and loopback-http tests get a way to widen the list for their own git commands. The entry calls this "a per-command seam", since `t.Setenv` cannot do it under parallel tests.

**Changes in the diff, each with what it traces to:**
- **C1** — `internal/gitkit/hermetic.go`: the neutral config gets `protocol.allow = never` and `protocol.file.allow = always`, `GIT_ALLOW_PROTOCOL` is unset, and the `file:ext:http` entry is removed. Traces to **G1**.
- **C2** — `internal/gitkit/gitkit.go`: the new `AllowHTTPTransport`. Traces to **G2**.
- **C3** — each loopback-http test calls `AllowHTTPTransport` on the repository it points at `http://127.0.0.1:1`:
  - battencli: catchup, catchuppush, landpull, readopt
  - boardengine: holdwrite, ownerset (two rows), pushreplay, statuspushed
  - cleanupcli: cleanup
  - fabricengine: add_remoteleftover, landing, originreconcile (two sites), pushanchored, pushclasses, remove_localmode, spawn_status
  - loomcli: landlocally, ownercheck, pusher
  - webstercli: reset_test

  Two tests opt in on the command or in a scratch repository instead: `-c protocol.http.allow=always` in `executor_test.go` `provokedTransportError`, and `protocol.http.allow` in `gitexec/transport_integration_test.go`. All of C3 is forced by C1 and is how G2 is used.
- **C4** — `internal/gitkit/gitkit_test.go`: `TestHermeticGitEnv_AllowsOnlyTheFileTransportAndNoPrompts` replaces the old test. It is the test of C1 and C2, so it is forced by them.
- **C5** — `internal/gitkit/doc.go`, the `hermetic.go` file header and `HermeticGitEnv` comments, and `pattern/PATTERN-test-isolation.md`. C1 and C2 made these docs stale, so they are forced.
- **C6** — commit 1e623ac9c only re-breaks the comment lines of C5. Forced.
- **C7** — commit 5c9d74782 opts two refused-http-origin tests into http. It is part of C3, so it is forced.

**Decisions, each with the changes that build it:**
- **G1** is built by C1, with C4 and C5 following from it.
- **G2** is built by C2 and C3. The `ext::` tests already set `protocol.ext.allow` in their repository config (`clone_singlerepo_integration_test.go:881`, `pushanchored_integration_test.go:699`) or with `-c` (`gitexec_unix_test.go:106,143,196,261,396`). Under C1 those opt-ins now take effect, so they need no change.

No change lacks a trace. The originreconcile row loop at `originreconcile_integration_test.go:330` also widens http on its non-http rows ("missing on disk", "no repository"). That is a side effect of an opt-in the change forces, not unrequested scope.

**Findings**

- **F-scope-1** — NIT, class `scope`.
  - Location: `internal/gitkit/gitkit.go:72` (`AllowHTTPTransport`).
  - Summary: G2 is built per repository, not per command as the board entry's Idea and the task title say.
    The entry says "a per-command seam is needed" and the title says "widened per command for ext and loopback tests". `AllowHTTPTransport` instead writes `protocol.http.allow` into the repository's shared config, which reaches every git in every worktree of that repository and allows http to any host from it.
  - Why only a NIT: the Goal's operative ask, "widen the list for their own git commands", is met because every widened repository belongs to one test.
    `_lym/landing/summary.md` (`## Design decisions`) explains the choice: a per-command environment seam would need a test-only hook in production code.
    No parent correction records it, so the handler should rule whether the entry's "per-command" wording binds.
  - Evidence: board entry body ("a per-command seam is needed") and the board title, both from `lym board get`; `internal/gitkit/gitkit.go:72-80` in the diff; `summary.md` `## Design decisions`.

Tool calls: none; my inherited context held everything this lens needed.
