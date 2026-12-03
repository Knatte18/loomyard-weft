```yaml
lens: fix-code-correctness
outcome: reported
```

Task: fix-code-correctness check of the round-1 fix change set, running the changed rules through concrete board states. The fix added no code and no tests, so there are no callers or red tests to check.

1. **BLOCKING**: `role-autonomy.md`, Releasing every other note, the `depends_on` bullet ("each task the pass made or took for release before it") together with "until then the whole project waits".
   - A task can be chained to a project member that is never released, so it waits indefinitely.
   - Case: project P holds draft A (module `x`) and draft B, which waits on a credential. Task C (module `x`, no project) comes later in the same pass.
   - A has been made or taken before C, so C's `depends_on` names A. P then waits because of B, while C is released on its own and waits on A until the credential arrives.
   - The same happens when A is a note the pass promoted inside P.
   - On later passes C is released, so A's rule would name C, but A is left out of that because C already waits on it. Nothing removes C's wait on A.
   - This is the failure F6 describes (a released task waiting on something outside lym), introduced by combining the F2 and F3 text.

2. **MEDIUM**: `role-autonomy.md`, the "Then release" bullet, "A task in any other project is released only through that project".
   - For a project that is done or has a run status, that step cannot be carried out.
   - `setStatusReleasingProject` (`internal/boardengine/projectrelease.go:40-42`) refuses a null status on such a project. The refusal's stated way forward is to release each draft member on its own (`projectReleaseRefusal`, lines 71-80), which the new rule forbids.
   - Case: a draft task added to a done grouping project. `ParentBeam` skips done projects (`parentbeam.go:32`), so the task is in the orch's own set. The project release is refused and the task never starts.
   - The summary's matching bullets ("released only by releasing that project") carry the same gap.

I found nothing else through this lens.

Tool calls: none; the context already held what the lens needed.
