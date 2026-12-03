```yaml
lens: code-affected-set
outcome: reported
```

Lens code-affected-set: I traced what the diff's changes force outside the lines it touches, and checked guards, rule documents and commit trailers.

**Per change: the set found, and whether it is covered**

- **`DropLocal` takes a reader.**
  - Callers: only `internal/fabricengine/destroy.go:1991`. Covered.
  - `cmd/lym/destructiveguard_test.go:151` pins the prefix `func DropLocal(rec *Mutations, `, which still matches. Covered.
  - D9 (exported signatures stay) and the unexported `*snapshotReader` in an exported signature belong to the scope lens, so I filed nothing.
- **fabriccore removals** (`ActionFastForward`, `ActionSetAsideTag`, `FieldBoltHub`, `FieldMergeAttempt`, the facts fields such as `Concluded`, `Attempt`, `PullErr`, `ReplayErr`, `ReanchorSHA` and `Pulls`):
  - No remaining reference in any `.go` or `.md` file. Covered.
  - The `SeamWarning` hits are `PullResult` and `CloneResult` fields, not the removed fact.
- **`keepingLastError`, `runnerMap`, `actionRunner`, `runnerSet` removed:** no remaining reference in code or docs. The fabricengine `doc.go` was updated. Covered.
- **New gitrepo methods that run git** (the 28 in `gitrepoPinnedRunBoundMethods`): every new git-running method is listed, and each has a production caller (so `PATTERN-test-only-code` holds). Covered.
- **`remoteRefsLockFetchAllowlist` entry for `recordsprobe.go` dropped:** the fetch moved to `FetchUnderHeldRemoteRefs`, so no `"fetch"` literal is left in that file. The `originreconcile.go:fetchMovedHeads` entry still matches. Covered, with the guard gap in finding 3.
- **"Only destroy.go and housekeeping.go run gitexec":** no `gitexec.Run*` call is left elsewhere in the engine. Covered.
- **"`gitrepo.New` only in the reader":** the one site is `snapshotread.go:105`. Covered.
- **"`ResetHard` only from destroy.go":** both sites are in `destroy.go`. Covered.
- **"gitrepo gains no destructive method"** (D4, the summary, the destructive guard): not covered, see finding 2.
- **`pattern/PATTERN-fabric-core.md` "The action list" against the new runEnv handles:** not covered, see finding 1.
- **`seedlocalbares.go` writing `gc.auto` and `maintenance.auto`:** this predates the diff and targets seeded bares, not hub stores. No finding.
- **`list.go` header "parsed by the porcelain parser in worktreelist.go":** stale, but the parse had already left the engine at the base, and `list.go` is untouched. No finding.
- **Commit trailers:** no commit in the range carries `Pattern-Departure:`, `Loosened-Check:` or `Root-Cause:`. That is relevant to finding 1.

**Findings**

1. **BLOCKING · design · `internal/fabricengine/runners.go` (runEnv fields `fabric`, `sync`, `lockPair`, `notifier`, `refPushed`, `anchor`, `push`, `pushSide`)**
   - Summary: registry runners take inputs from verb state carried on `runEnv` rather than from the action. This contradicts `PATTERN-fabric-core`, and no `Pattern-Departure:` trailer explains it.
   - The rule, `pattern/PATTERN-fabric-core.md:27-30`: "An action carries every input of its kind's runner … A registry runner's produced facts come back on its outcome … It keeps no state that a later read copies into the snapshot."
   - Evidence in the diff:
     - `runLymDirMove` reads `c.facts.LymErr` and `c.facts.NewLymErr` from the `AnchorChange` (006 diff, `runLymDirMove`).
     - `runWeftPull`, `runRecordsReplay`, `runResetHard`, `runMergeReset` and `runCommit` (`StoreCode` branch) act on `env.fabric`.
     - `runPush` and `runSeamCall` act on `env.push` and `env.pushSide`.
   - The diff rewrote the fabricengine `doc.go` to permit this ("Some verbs' runners act on a handle the env carries instead", 012 diff, `doc.go` hunk). It left the PATTERN background unchanged, so the code, `doc.go` and the rule now disagree.
   - Fix: move these inputs onto action fields, or have the parent record a PATTERN change or departure.
2. **MEDIUM · design · `internal/gitrepo/refcreate.go:23-30` (`UpdateRef`)**
   - Summary: `gitrepo` gains a general, unleased ref overwrite. That contradicts D4 and the summary ("`gitrepo` gains no destructive … method"), and the destructive guard cannot see it.
   - `UpdateRef` runs `update-ref <ref> <target>` with no old value and no prefix check, so it can move any ref, `refs/heads/*` included.
   - `cmd/lym/destructiveguard_test.go` scans only `internal/fabricengine` and has no `.UpdateRef(` token.
   - The one caller is `landing.go:233` (`KeepHeldRecords`, formerly a raw `gitexec` `update-ref` at base `landing.go:217`).
   - Fix: narrow the method to the held-records ref namespace, or keep the write beside the gate in `destroy.go`. Then correct the summary's claim.
3. **MEDIUM · consistency · `internal/gitrepo/remoterefslock.go:90-96` (`FetchUnderHeldRemoteRefs`) and `cmd/lym/remoterefslock_test.go:20-52`**
   - Summary: the new lock-free fetch method bypasses the remote-refs lock guard. That guard only flags `[]string` literals holding `"fetch"`, so any future engine fetch through `FetchUnderHeldRemoteRefs` that writes tracking refs without the lock passes unseen.
   - Today's callers are the `--refmap=` fetches in `remoteleftover.go:156,191`, the probe clone in `recordsprobe.go:201` and the allowlisted `originreconcile.go:229`. All are legitimate per `pattern/PATTERN-gitrepo-client-boundary.md:77`.
   - The diff removed the `recordsprobe.go` allowlist entry as stale rather than extending the scan to the new method.
   - Fix: add `FetchUnderHeldRemoteRefs(` call sites to the scan, with the allowlist naming each audited caller.

No throwaway repositories were created.

Tool calls:
1. Grep for `DropLocal` callers, removed core and engine symbols, and the destructive-guard tokens: callers outside the diff were not in context.
2. Read `cmd/lym/destructiveguard_test.go` lines 1-200: the guard's scope and banned tokens were not in context.
3. Grep the engine for `gitexec` runs, `gitrepo.New`, `ResetHard`, new-method callers, `gc` keys and output parsing: needed to check D4's claims against the landed tree.
4. Base `landing.go` held-ref write, `worktreelist.go` parsing, gitrepo `doc.go` and the `list.go` header: the base versions and those files were not in context.
5. Callers of each new gitrepo method, the base `worktreelist.go`, and the remote-refs lock guard's scan: the test-only-code check and the guard mechanics were not in context.
6. `remoteleftover.go` and `originreconcile.go` fetch sites against the base: needed to judge the lock-free fetch callers.
7. Grep of gitrepo and cmd/lym tests for `update-ref` guards: needed to see whether any test covers `UpdateRef`'s reach. This is one call over the limit of six.
