---
verdict: BLOCKING
findings:
  - id: F1
    severity: BLOCKING
    class: consistency
    origin: lens:code-affected-set
    location: internal/battenshed/doc.go:83
    summary: battenshed's doc.go and the RemoveLocalOverrides field comment now document configcli's refusal, which PATTERN-code-conventions forbids, and claim no override set while the run starts is lost although a direct edit of the local file still is
    fix: "In internal/battenshed/doc.go replace lines 82-84 (from \"It rewrites, on every Call, the whole local file\" through \"so no override set while the run starts is lost to a rewrite.\") with one sentence about Seed-Child alone: \"It rewrites, on every Call, the whole local file it made for each module the entry's settings name, so a key set in such a file after an earlier Call is lost.\" In internal/battenshed/deps.go delete line 378 (\"The task worktree's local config writes wait until SeedChild is Done, so none is set while the run starts.\") and keep line 377. The refusal stays documented in internal/configcli/doc.go, which already states it."
  - id: F2
    severity: LOW
    class: design
    origin: lens:code-tests
    location: internal/configcli/configcli_integration_test.go:107
    summary: the guard on the local editor-save path, editOne's LayerLocal case that the menu also reaches, has no test that fails if it is removed, though a save there before Seed-Child is Done can be lost
    fix: "In the new step of TestConfigOverRealHub, for the Seed-Child row, also call dispatch with a stub configengine.EditorFunc that writes \"writer: opus\" into the file it is given, nil setFlags and nil unsetFlags, layer \"local\" and terminal true; assert the exit code is 1, assertJSONErrContains(t, out, \"retry once the Seed-Child row is Done\"), and that the local darn file's bytes equal those read before. Unverified: the exact EditorFunc signature and whether the dispatch editor path needs other arguments in this test; read configengine.EditorFunc and an existing editor-path test in the package first."
  - id: F3
    severity: LOW
    class: design
    origin: lens:code-correctness
    location: internal/configcli/configcli.go:361
    summary: a board that fails to read refuses every local-layer write in every worktree of the hub, the prime and runs long past Seed-Child included, with a refusal that names no way forward
    fix: "In refuseLocalWriteBeforeSeedChild, end the ReadTasks error message with a way-forward clause, e.g. \"...: %w; way forward: repair the hub board at <board dir> so it reads, then retry\", passing fabriclayout.BoardDir(dirs.location.HubPath) for the dir. Keep refusing on the error, since passing would let a write in a task worktree before Seed-Child through."
  - id: F4
    severity: LOW
    class: consistency
    origin: handler
    location: _lym/landing/summary.md:17
    summary: the change description says the doc.go, deps.go and seamchild.go comments now say the local writes wait for Seed-Child, but the seamchild.go change only drops a clause and says nothing of the kind
    fix: "In _lym/landing/summary.md, rewrite the third bullet under ## What changes so it names only what each file now says: the doc.go Seed-Child paragraph and the deps.go RemoveLocalOverrides comment state that a key set in a file Seed-Child made is lost on its next Call, and the seamchild.go writeRunSettings comment drops the claim that an override set while the run starts survives. Match the wording to the text F1's fix leaves."
---

### [BLOCKING] battenshed's docs describe configcli's refusal and overclaim what it protects

**Location:** `internal/battenshed/doc.go:83-84`, `internal/battenshed/deps.go:378`

**Issue:** `PATTERN-code-conventions` says "a package's `doc.go` documents only that package".
The new Seed-Child paragraph states that "`lym config <module> --layer local` refuses a write in the task worktree until the row is Done", which is the behaviour of `internal/configcli`.
The `RemoveLocalOverrides` field comment in `deps.go` makes the same claim about "the task worktree's local config writes".
Both sentences also overclaim: only writes made through `lym config` are refused.
An edit of `<module>.local.yaml` made directly in an editor between Seed-Child Calls is still replaced, and the old sentence that said so is gone.
The board entry asks the paragraph to "match", and a sentence about Seed-Child's own rewrite does that without describing another package.

### [LOW] The editor-save path's guard has no test

**Location:** `internal/configcli/configcli_integration_test.go:107`

**Issue:** The new step drives only `--set`.
The guard at `internal/configcli/configcli.go:158` sits at a separate call site (`editOne`, also reached from `menu.go:78`).
Removing it breaks no test, and a save made there before Seed-Child is Done can be lost to the row's rewrite.

### [LOW] An unreadable board blocks every local write in the hub, with no way forward

**Location:** `internal/configcli/configcli.go:359-362`

**Issue:** `ReadTasks` fails on any load error, and the guard returns that error before it knows whether the worktree is a task worktree.
Every `--layer local` write in every worktree of the hub is then refused, and the message names no way forward.
The other board read on this path, `refreshBoardAfterWrite`, only warns.
Failing closed keeps the guard sound, so the fix only adds the way forward.

### [LOW] The change description claims more of seamchild.go than the diff changes

**Location:** `_lym/landing/summary.md:17-19`

**Issue:** The summary groups `seamchild.go` with `doc.go` and `deps.go` and says "They say that the local writes wait for Seed-Child instead."
The `seamchild.go` hunk only removes ", so an override set while the run starts survives" and adds no statement about waiting.

## Rejected

- code-correctness F2 (a failed board-status write leaves the entry at `· Seed-Child`, so writes stay refused after the row is Done): this fails safe and is transient, and the stale status is the status writer's own logged failure, which the next pre-run row or the inner run's status write clears; not a defect of the guard.

## Focus notes

- Focus 1 (run states): settled as correct.
  The claim writes `· Worktree-Create` before the worktree exists (`internal/battencli/owner.go:228`).
  Each persist commits the next row's producer to the board before that row's `Call` (`internal/shedengine/run.go:318-324`, `:994-997`; `internal/battencli/commitstatus.go:257-264`).
  A stuck, paused or halted Seed-Child keeps the producer half, and Seed-Child Done writes `· Open-Window`.
- Focus 2 (routes): `--set`, `--unset`, the editor and the menu all reach the guard.
  The other local-layer writers (`dobbyengine/reinterpret.go`, `configsync` reconcile, batten's own `WriteLocalOverride`) are lym's own steps, outside the entry's ask.
- Focus 4 (refusal text): it names the row and says to retry once it is Done, as asked.
  For a run stuck at Seed-Child the reader is the operator, who reaches Done by the row's own Stuck way forward.
- Focus 8 (merge danger): `two-way` holds; the diff changes no record format, setting meaning or outward push, and `config` covers what it can break.
