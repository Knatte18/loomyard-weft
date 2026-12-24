```yaml
lens: code-scope
outcome: reported
```

Task: trace each change in the diff to the board entry's goal points (lens `code-scope`).

**Decisions** (the record has no `Added after Discussion` entry)
- G1: `set-status` to `draft` on an entry whose run has started, or is being started, refuses and names the way forward, such as the pause.
- G2a: a start that has not yet made its worktree may give way to the draft.
- G2b: in no case does the call answer ok while the run goes on.

**Changes → decision**
1. `checkRunDrafts`, `RunDraftError`, the call in the write section, and the `ErrRunLocked` comment: G1.
   - They also cover upsert, batch and merge. This is the same status write by another verb, so it traces to G2b.
2. `ownStatusWrite` on `SetStatus` and `writeRunStatus`: forced by 1, since a cancel and a teardown write draft over a run status.
3. `ClaimRunStart` and `writeRunStatus`, with `SetRunStatus` rebuilt on them: G2a, G2b.
4. `ownerSeams.ClaimStart`, `claimFreshStart`, the call in `seedAbsentStatus`, and the `worktreeCreateClaim` extraction: G1 ("is being started"), G2a.
   - Refusing the start on a failed claim is forced by the claim; going on without it would break G2b.
5. `seedFreshStatus` and the code around it moved to `seedstatus.go`, and the ratchet lowered from 1105 to 1024: forced by 4, since `arm.go` may only shrink. Apart from the claim, the moved code behaves the same.
6. Text in `docs/overview.md`, the `boardengine` and `battencli` package docs, the `arm.go` comments and the `set-status` help: forced by 1, 3 and 4.
7. Rows in `board_test.go` and `runlock_test.go`, and the extended `predrive_test.go`: forced by 1, 3 and 4.

No change is unrequested, and there is no `Pattern-Departure:` trailer.

**Decisions → changes**
- G1: 1, 2, 4. Built, but one of its named ways forward fails in the start window (finding 2).
- G2a: 3, 4. Built for tasks.
- G2b: 1, 3, 4. Built only in part (findings 1 and 3).

**Findings**

1. MEDIUM, `scope`, `internal/boardengine/runlock.go:179` (`checkRunDrafts`)
   - Summary: a draft still answers ok on an entry whose run goes on, once the run status has been cleared or replaced by hand.
   - The check reads only whether the loaded status is a run status. `set-status` with null, or with a word such as `active`, passes on a running task. A following `set-status` to `draft` then finds no run status and answers ok.
   - The run's next transition writes over that draft through `SetRunStatus`, which admits every entry. This is the outcome G2b rules out.
   - Evidence: `internal/boardengine/runlock.go:182`; `internal/boardengine/board.go:549-550`; the accepted row "set-status to nil" at `internal/boardengine/runlock_test.go:125`; `internal/boardengine/projectrelease.go:38-39`, which passes a null on a task straight to the store.

2. MEDIUM, `design`, `internal/boardengine/runlock.go:167` (`RunDraftError.Error`)
   - Summary: for a run that is being started, the pause the refusal names first is itself refused.
   - The claim now gives the entry a run status before the pair exists. `lym tender pause <slug> --hold` refuses a slug with no pair: `"pause: %q has no pair in this hub"`.
   - From the claim until Worktree-Create has made the pair, or for a run halted there with no pair, only the cancel can work. That is the "is being started" case G1 names.
   - Evidence: `internal/tendercli/cli.go:285-295`; `internal/battencli/seedstatus.go:67` (claim during seeding); `internal/battencli/wire.go:1007` (the pair comes later).

3. LOW, `scope`, `internal/boardengine/board.go:560` (`ClaimRunStart`)
   - Summary: a draft set on a beam project while its run is being started answers ok and is then written over.
   - The claim gives way only to `isDraftTask`, so a draft project is claimed. G1 and G2b speak of an "entry", not a task.
   - The claim cannot tell a draft a cancel left, which `lym beam create` may start from, from one set during the start. The entry's title and incident concern tasks only, hence LOW.
   - Evidence: `internal/boardengine/releaseplan.go:200`; the row "start claim takes a draft project" in `internal/boardengine/board_test.go`.

**Tool calls:** none. No throwaway repository was created.
