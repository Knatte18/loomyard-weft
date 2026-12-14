```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to D1–D7 and the Added entries, and each decision back to the diff (code-scope lens).

**Change → decision (carrying card)**

| Change | Traces to |
|---|---|
| `lymdirs.GitShimDirName`, `tenting/gitshim.go` (name, write, strip), `PATTERN-lym-files` line | D1 (card 1) |
| `gitexec.RealGit` at its spawn sites, `gitexec/doc.go`, `hostgate.go`, `repoconfig.go`, tests | D2 (card 2) |
| `StageUpdateIntoIndex`, `HasUnmergedEntries`, the pinned-method list | D4, D6, D7 (card 3) |
| `hostgitrequest.go`, `HostReflogMark`, `StageUpdate`, `ReadFloor`, fabric doc and test | D6, D7; both ahead-align entries (card 4) |
| `decidegit.go`, `decide.go`, git request types and refusal rules, docs, `PATTERN.md` and `pattern/` strand-broker | D5, D6; PATTERN-change entry (card 5) |
| `broker-git` verb, after-accept message, handler facts, log line, `Client.Git`, `GitBroker` | D5, D6, D7 (card 6) |
| `gitexec.StopReflogs()` in `serveDaemon` | card 6, citing an added entry of `tent-git-host-runs`; D6/D7 reflog handling |
| `gitshim/read.go` and test, including `-n`, long flag forms, pathspec-option refusal, `--no-verify` stash hint | D3, D4 (card 7) |
| `run.go`, `gitshimcli`, `main.go`, message cleanup, hooks | D1–D5 (card 8) |
| Sandbox, lymcwd and stencil-seed guard entries; `cli-cobra` and `cwd-resolution` backgrounds; overview lines | forced by the verb and the toplevel read (card 8) |
| `PATTERN.md` and `pattern/` gitrepo-client-boundary | declared PATTERN change; D2, D4 |
| `go.mod`/`go.sum` v0.5.0, `git_shim_dir` grant and placeholder | D1; both tenter entries (card 9) |
| `tentaccount.go`, `tenter.go`, Claude env file, tests and docs | D1 (card 10) |
| End-to-end smoke test, `startBuiltDaemon` stderr, latency figures in `doc.go` | acceptance criteria (card 11) |
| Merge `d06c2bb84` (empty remerge-diff), `398daefa9` tier gate | parent merge; forced by the tier guard |

**Decision → changes**

- **D1:** shim directory, grant, PATH and env file, code-run strip.
- **D2:** `RealGit`.
- **D3:** routing in `read.go` and `run.go`.
- **D4:** the table, hooks, pathspec rewrite.
- **D5:** broker verb, request types, client, after-accept message.
- **D6:** `decidegit.go` and the facts read.
- **D7:** host runs, locks and floor re-read, log line. The private-index stage, detached-HEAD write and stage-directory sweep were already at the base.
- **Added entries (PATTERN-strand-broker, tenter grant, v0.5.0, `hostRunReason`, `NewTopology`):** all built.

The two acceptance rows the new host test leaves out (held remote-refs lock, symlinked `index`) are held by `broadhostgit_linux_test.go`.

**Findings (code-scope): none.** No change lacks a decision or forcing change, and no decision is unbuilt.

Outside my lens, for the handler:
- `embeddedUnder` drops the pathspecs for `add -u <paths>` (card 4 asks for that), so D6's "stage the other paths by name" cannot work for that form.
- The in-progress refusal in `decidegit.go` offers `git reset --hard` as a way forward, which `PATTERN-refusal-way-forward` lists as a denied form, although the entry does not bind `strandbroker`.

**Tool calls (4)**
1. Sizes and contents of plan cards 6–8: the plan was not in my context (output was persisted, preview only).
2. Card 6 reflog lines and the intents of cards 7–8: the first output was truncated.
3. Card 4 lines on update and embedded repositories, plus a `PATH` grep over gate packages: needed to trace the widened stage scan and to check for a code run that restores the shim.
4. Fabric tests for the held-lock and symlinked-index rows, plus card 4's test section: existing test coverage was not in my context.

No throwaway repositories were created.
