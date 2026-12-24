```yaml
lens: code-affected-set
outcome: reported
```

Task: as the `code-affected-set` lens, find what the diff's changes force outside the lines it touches.

**List: per change, the set found, covered or not**

The diff changes comments only, so no signature, output, key, message, file shape or behaviour changes. The set for each change is the other statements of the same claim.

| Change | Set found | Covered |
|---|---|---|
| `WriteCarryOver` blank line | `discussionparser/doc.go:30`, `carryover.go:1`, `carryover.go:60`; `rulings.go:62` and `:80` already carry their own exception | yes |
| kwinplace script lock hold | `doc.go:8`, `:11`, `:65`; `runner.go:164`, `:212`, `:283`, `:294`, `:313` | yes |
| kwinplace homes taken and kept | `doc.go:44`, `:78-82`; `homeread.go:32`, `:52`, `:119-121`; `places.go:167`, `:246-248`; `flow.go:290` | yes |
| kwinplace arm and first show | `doc.go:52-58`, `arm.go:19-25` | yes |
| `disarmed` | `flow.go:157`, `:218-221` | yes |
| `Retile` errors | `retile.go:117`, `:190`; `seat.go` `seatUntiled` | yes |
| `decodeReport`, `planWindow`, `recordedExec` | their own bodies, `runner_test.go:2` | yes |
| `Reset` refusals and `Finished` | `ResetResult`, `resetRefusal`, `resetOverAbsentState`, `commitReset` | yes |
| same, outside the package | `weavercli/reset.go` help text | **no, finding 1** |
| `runVerify`, `Halts`, `RunDeps` | `haltOnBudget`, field comments at `verify.go:66-110`, `checkDeps` at `run.go:106`, `loomshed/doc.go:79`, `loomshed/verifygate.go:113` | yes |
| `finishRun` rungs | `nextFixerRung`, `lostFixersOnRung`, `FixerState.Reentry` | yes |
| `commitRecords`, `JournalEntry`, `stopRecordedStrands`, `planDirDisplay` | `stepOrDefault`, `BatchPromptInputs.PlanDirDisplay` | yes |
| `SetSparse`, `SetValues`, `KV`, `SetResult` | `yamlengine/doc.go:39-66` and `:83-95`, `openMapEntryNode`, `SetEntries`, `configengine/doc.go:109-111`, `configcli.go:656` | yes |
| `FollowTemplate` units | `follow`, `configsync.go:478` | yes |
| `layers.go` header, which operations share the unit notion | `yamlengine/doc.go:12-14`, `:27-30` | **no, finding 2** |
| `Move` paths | `MoveKeys`, `MoveBetween`, caller `configsync/crossmove.go:172` | yes |
| `walkAndExpand` | `Resolve` | yes |

- **Stencil wording:** the diff changes no stencil.
- **Declared PATTERN changes:** none are declared, and `PATTERN.md` is untouched.
- **Repository rules:** I found no rule document that describes a changed claim.
- **Commit messages:** all four commits carry a `Root-Cause:` trailer that names a comment defect the diff fixes. There is no `Pattern-Departure:` trailer.

**Findings**

1. **LOW, consistency**, `internal/weavercli/reset.go`, `resetCmd`'s `Long` text.
   - **Summary:** The help says `finished` is carried "when the call only completed an earlier reset's commit". The diff corrected this same claim in `ResetResult.Finished`.
   - **Evidence:** `internal/weaverengine/reset.go:201-204` returns `Finished: true` after only removing a marker with nothing left to commit. The corrected field comment is at `reset.go:69`.
   - **Fix limit:** The text is a string literal, so editing it changes a code line. The record's added entry holds "only while the diff changes no code line". The sound fix is to leave it and report it to the parent.
   - **Not wrong:** The help's "It refuses, changing nothing" holds for the three cases it lists. The lock and merge checks run before any strand is stopped, and after a stop every dirty path counts as the run's own.

2. **LOW, consistency**, `internal/yamlengine/doc.go:13-14`.
   - **Summary:** The package doc still says each layer operation "takes openMaps and, where it reads units, a wholeEntries flag", with `DropTemplateEqualNames` as the only exception. That is the package-level form of the claim the diff corrected in the `layers.go` header.
   - **Evidence:** `RemoveKeys` takes no `openMaps` (`layers.go:463`). `Prune` reads units, as the corrected header at `layers.go:4` now says, but takes no `wholeEntries` (`layers.go:427`).
   - **Fix:** Name `RemoveKeys` as taking neither argument, and `Prune` as taking no `wholeEntries`.

**Tool calls**
1. Read `internal/weavercli/reset.go` and searched the repository for reset, budget-only, script-lock and home claims. My context held only grep lines of that caller, and no search outside the packages.
2. Searched `internal`, `cmd`, `docs` and `pattern` for descriptions of the yamlengine and carry-over operations. My context held none from outside their packages.
3. Searched the changed packages, `configengine` and `weavercli` for sibling statements of the corrected claims. My context lacked `strand.go`, the `configengine` docs and most tests.

I created no throwaway repository.
