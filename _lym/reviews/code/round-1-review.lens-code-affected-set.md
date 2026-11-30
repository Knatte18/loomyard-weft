```yaml
lens: code-affected-set
outcome: reported
```

Task: list everything outside the diff's own lines that reads, calls, documents or asserts what the diff changes, and flag any member the diff leaves wrong (lens code-affected-set).

**Affected set, per change**

1. **The arbiter call renders before it records the attempt** (`internal/shedarbiter/call.go` `settleFresh`)
   - The package doc (`internal/shedarbiter/doc.go`) is updated. Covered.
   - The `Deps.AmendmentTarget` doc (`call.go:65`, "read per spawn") still holds, because `settleFresh` calls it on every fresh spawn. Covered.
   - The test row in `TestCall_SpawnPath` that pinned the old order was changed. That change is finding F2.
   - The production readers of the attempt record are `settleExisting`, `ListArbiterAttempts`, the driver's `OpenAttempts` and `resumeOpenAttempt`. Each only ever sees a record written after a successful render, so none needs a change. Covered.
   - No doc, stencil or spec outside the package describes the old order (grep over the repo's `.md`, `.go` and `.yaml` files). Covered.
2. **The tackler call renders before it records the attempt** (`internal/sheddriver/tackler.go` `settleFresh`)
   - The `sheddriver` doc's tackler paragraph is updated. Covered.
   - The production readers are `Settle`/`Closed`, `NewestTacklerAttempt` and `resumeOpenAttempt`; none needs a change. Covered.
   - Test: `TestTacklerCall_RenderFailureSpendsNoSpawn`. Covered.
3. **`handOver` is split into `handOver` and `handOverTo`**
   - The only caller of `handOver` is `settleStop` (`drive.go:507`), which is unchanged.
   - The `handOver` doc was rewritten and its spawn/park sentences moved to `handOverTo`. Covered.
   - The rule list in `doc.go:39-40` and "one hand-over per build" at `doc.go:84` are still accurate. Covered.
4. **A newer board copy refusal now hands the run over** (`handOverOnNewerBoardCopy`, called from `tackle` and `arbitrate`)
   - **Production Judge seams.** The loom path (`internal/loomcli/drivewiring.go` `Tackler`, `loomArbiterSeam` → `shedarbiter.Seam`) passes the call's error through unwrapped. `Prompt`, `editScope`, `RenderTacklerPrompt`, `parentdirective` and `editdirective` all wrap with `%w`, so `errors.As` reaches the error type. Covered.
   - **Batten's driver** (`internal/battencli/drive.go`) wires no `HandOver`, so it takes the hand-back path the record names. Covered.
   - **Docs and rules.**
     - The `Deps.HandOver` doc (`drive.go:162`, "nil means … never hands over") still holds.
     - The `HandOverSeam` field docs (`drive.go:254-265`) are neutral to the new path.
     - The `stopclass.ClassStaleBuild` doc (`stopclass.go:19`) and `classOf`'s "A stop handed over to a newer build is a stale build" still hold.
     - The sentence in `doc.go:104` still holds.
     - The new `doc.go` paragraph and the function's doc comment have a gap; see F1.
   - **Other readers of the error type.**
     - `loomcli/halt.go:129` (`BuildSkew`) reads step errors, not judge errors.
     - `loomcli/darnwiring.go:385` reads the preflight error.
     - `stencilstore/skew.go`'s way forward ("restart the run's driver on the current lym binary") is the action the driver now takes itself.
     
     None needs a change. Covered.
   - **PATTERN-shed-driver.**
     - "A nil group … only removes rows or agents … No unwired seam adds a resume path": a nil `HandOver` falls through to the hand-back. Covered.
     - The Stop chain rule (rule table, tackler, arbiter, then parent): the new path hands the stop to a successor driver, which restarts that chain. This is the same kind of hand-over the existing build-changed row already makes, not a new settler. Covered.
   - **Import allowlist.** `stencilstore` is already on the list in `internal/sheddriver/seam_enforcement_test.go:38`. Covered.
5. **Commit messages**
   - `Root-Cause:` on `c3a14654d` names a defect the diff removes (the attempt written before the render). Covered.
   - `Root-Cause:` on `fdc24800a` also names one (`tackle`/`arbitrate` handing back on every judge error). Covered.
   - The two rewrap commits carry no trailer and need none.
   - No `Pattern-Departure:` trailer appears, and none is needed.
   - No PATTERN changes are declared, so none need to land.

**Findings**

- **F1 — LOW, consistency**
  - **Location:** `internal/sheddriver/drive.go:544-556`, the `handOverOnNewerBoardCopy` doc comment, and `internal/sheddriver/doc.go:75-81`.
  - **Summary:** Both texts list when a newer-copy refusal hands back: an unwired seam, an unreadable or running on-disk build, and a hand-over already recorded at the key. Neither mentions the case the code also hands back on: settle records that cannot be read.
  - **Evidence:**
    - The code hands back on that case at `drive.go:573-577` (`ReadSettleRecords` error → `return false, nil`).
    - `_lym/landing/summary.md:21` lists it as a bound.
    - The package doc and the function doc omit it.
- **F2 — LOW, consistency**
  - **Location:** `internal/shedarbiter/call_test.go:412-415`, the row `"the amendment target is named in the prompt"`.
  - **Summary:** The row now returns a constant target, so it no longer pins anything about when the target is read. No commit in the range carries a `Loosened-Check:` trailer for this.
  - **Evidence:**
    - The base row (`git show 710f6612d:internal/shedarbiter/call_test.go:405-418`) asserted that the target was read only once the attempt record existed.
    - D2 makes that order false by design, so the old assertion could not stand.
    - The trailer is still absent from every commit in `git log 710f6612d..HEAD`.
    - The test lens owns the severity call under "Loosened checks".

Tool calls:
1. grep over the repo's `.md`/`.go`/`.yaml` files and `pattern/` for the error type, the refusal's way forward, attempt-order wording and hand-over wording: to find docs, stencils and rules outside the manifest that describe the changed behaviour.
2. grep of `stencilstore` docs, `sheddriver/doc.go` hand-over lines, `stopclass` stale-build docs and `HandOver` nil checks: to check each describing site against the new path.
3. `sed` of `drive.go` `Deps` docs, `doc.go` rule list and class paragraph, and the base `call_test.go` amendment row with its `loomengine` uses: the manifest held these only in part.
4. grep of the `HandOverSeam` field docs: not in the manifest, needed to check whether any seam doc confines the on-disk build read to binary-eligible stops.
