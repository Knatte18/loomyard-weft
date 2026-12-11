```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I traced every function and branch the diff adds or changes with concrete inputs.

**Per function or branch: the case I ran, and the result**

- **`judgeBeamHere`** (`land.go:583-596`), all correct:
  - `Machine` fails: returns "verb: read this machine's name: …".
  - `ReadOwners` fails: returns "verb: read the board's owners: …".
  - Slug "ghost" (no entry): `judgeLandEntry` gives the not-a-beam refusal before any owner check.
  - Beam "b" with `Owner: there`: `judgeLandOwners` gives "owned by machine there … lym adopt b".
  - Beam with no owner and the prime owned by there: the parent refusal naming `lym adopt root`.
  - Identity nil: `identityOrName` falls back to the machine name.
  - Real deps: `hubLandDeps` sets `Machine`, `Identity`, `ReadOwners` and `ParentOf` (`deps.go:228-233`), so the dobby's `rewriteDescription` path does not hit a nil seam.
- **`judgeAwaitingBeam`** (`land.go:603-611`), correct:
  - Order is entry, owners, run, ready. This is the same as the removed `judgePullRequestVerb` (`pr.go:364-383` in the diff), so the pr open, update and close refusals and their wording are unchanged.
  - Run at Finalize and flagged: the run refusal comes first and names `lym batten status`.
  - Run at Beam-Await, failed, unflagged: passes.
  - `Ready` read fails: the error and way forward name the verb.
- **`describe` and `rewriteDescription`** (`describe.go:27-56`), correct:
  - The old order was entry, run, ready. The owner check is now added after the entry check, and the other refusal wording is unchanged.
  - Beam owned elsewhere: refused before `DraftDescription` or `RecordDescription` runs, so nothing is stamped.
  - Draft with a standing ready record: still refused through `judgeNotReady`.
- **`markReady`** (`land.go:186-213`), correct:
  - Flagged beam owned by there: refused before `Ready` or `MarkReady` runs, so no commit is made on the non-owner machine. The doc comment, help text and summary all say this.
  - Unflagged beam owned here: `judgeReadyLanding` runs as before.
  - Flagged beam owned here: `MarkReady` runs once (the commit path); the stripped-seams test row still holds, since the owner seams are not stripped.
  - `Ready` read fails after the owner check passes: the refusal names `lym beam ready`.
- **`mergeParent`** (`mergeparent.go:35-40`), correct:
  - Flagged beam at Beam-Await: refused with "flagged ready … lym batten status b", and nothing is filed.
  - Run at Finalize: refused naming Finalize, Beam-Await and `lym batten status b`.
  - No pawl run: refused naming `lym beam create`.
  - Unflagged beam at Beam-Await with no parent branch: reaches the origin check as before.
- **Way forwards that name `lym beam merge-parent`**, correct inside the verbs:
  - `judgeParentMerged` (`land.go:388`) and `judgeRecordedPullRequest` (`land.go:492`) are reached only from `judgeReadyLanding` on an unflagged beam after `judgeAwaitingRun` has passed.
  - `judgeOpenable` (`pr.go:227`) is reached only after `judgeAwaitingBeam` has passed.
  - So each of them sends the operator to merge-parent only in a state merge-parent now accepts.
- **Test setup** (`mergeparent_test.go:132`, `:195`), correct:
  - `w.ready["b"] = false` overrides the world's default of flagged (`land_test.go:120`).
  - The `longBeam` row has no ready entry, so the map reads false, and it adds its Beam-Await run, so it still reaches the filing.

**Findings:** none in this lens. Every changed path I traced returns the right refusal or result, in the right order, and leaves no record, stamp or filing behind on a refusal.

Outside this lens, for affected-set: the reed menu's merge-in button (`internal/reedengine/template_posix.yaml:53-55`, and likewise `template_windows.yaml`) runs `lym beam merge-parent {slug}`. merge-parent now refuses that call after the flag or away from Beam-Await. The refusal names its way forward, so it fails cleanly rather than incorrectly.

No throwaway repositories were created.

Tool calls:
1. A grep for `beam merge-parent` outside beamcli and for `hubLandDeps` seams: needed to check whether any external way forward reaches the new refusal. The context lacked callers outside beamcli.
2. A grep for `hubLandDeps` and files naming `merge-parent`: the first grep's seam pattern returned nothing, so I located the function.
3. A Read of `deps.go:125-164`: the start of `hubLandDeps`, to find the seam list. The context lacked this file.
4. A grep of `deps.go:130-330` for the owner seams, plus the reed template context: confirms that real deps set `Machine`, `Identity`, `ReadOwners` and `ParentOf` for the dobby rewrite path.
