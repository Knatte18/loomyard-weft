## Goal

```markdown
## Goal

The second pilot of the comment rewrite, `rewrite-pilot-2`, listed comments that the code may contradict, and left them unchanged.
Check each against the code as it stands now, and correct those that are false.
Most were never verified, so a listed comment may be right: leave it then.
Where the comment says what the code should do and the code is wrong, report the code as a bug and change neither.
Some stand in the list twice, and line numbers may have moved.

The lists below are the leads' own, one section per area.

## short-area-01


The workers left these as they were.
I checked each against the code.

- `internal/kwinplace/flow.go:146`: the field comment says `disarmed` "reports that the script armed before the launch has been unloaded",
  but `disarm` sets `run.disarmed = true` before it calls `f.Disarm`, so the flag is set also when the unload fails.
- `internal/kwinplace/homeread.go:32`: "its entry does not record it on" does not hold for an entry with no home:
  the condition `desktop == entry.LastDesktop && home != ""` (line 141) keeps a window on its last desktop then.
- `internal/kwinplace/homeread.go:118`: "it was not last recorded on" fails for the same reason.

Two more were reported by the worker of short-006 and are not contradictions, by my reading:

- `internal/discussionparser/partsplice.go:43`, carry-over blocks of `## Open risks`:
  `dropCarryOverBlocks` itself looks only in that section (`locateOpenRisks`), so the comment holds.
- `internal/discussionparser/partsplice.go:1`, "implements two functions":
  the file has two exported functions, `SectionBullets` and `SplicePart`.
  The wording is loose, not false.


## short-area-02


As the workers reported them; I did not judge them.
Paths are under `internal/`.

- `kwinplace/report.go:54`: says `decodeReport` calls handle with the JSON of each line,
  but the signature passes handle a decode function.
- `kwinplace/planner_test.go:119`: says the title is "T<n>", but the code sets `"T" + strconv.Itoa(n) + "!"`.
- `kwinplace/runner_test.go:29`: says each call is answered with a recording,
  but `run` and `unloadScript` return `nil, nil` (lines 129 and 136).
- `kwinplace/runner_test.go:43`: says `scripts` are the scripts loaded,
  but line 115 also records scripts whose load is then refused.
- `kwinplace/runner_test.go:83`: says `answer` returns the recorded standard output of one call,
  but `run` and `unloadScript` use no recording. The line number is the worker's.
- `kwinplace/retile.go:118`: says a query error means no window was placed on its home,
  but the query at line 190 runs after windows are placed.
- `weaverengine/git_test.go:111`: says the branch is created "when absent",
  but line 116 runs `checkout -b` unconditionally.
- `weaverengine/render.go:3`: says the attempt reads no whole file of the run's records,
  but `journalText` (line 255) reads the whole journal into the prompt.
- `weaverengine/journal.go:31`: says the text opens with the report's journal,
  but line 38 leaves an empty journal out.
- `weaverengine/record.go:402`: says the way forward is "re-step the row",
  but line 408 uses `stepOrDefault(reentryStep)`, so a told step replaces it.
- `weaverengine/record.go:25`: says a failed write of the attempt's own yields the fault outcome,
  but the failed save returns `out` unchanged (line 136).
  The first line number is the worker's.
- `weaverengine/record.go:79`: says a failed, lost or needs-parent attempt keeps its journal entry,
  but line 126 journals only when a report parsed.


## short-area-03


These are the workers' claims, which I have not verified.
All are left unchanged.
Lines are current unless the text says otherwise.

- `internal/weaverengine/run_test.go:366`: "setup prepares the fixture's index or runner", but the `RejectedMerge` case's setup changes the git fake.
- `internal/weaverengine/run.go:822`: `finishRun` says "A failure goes to one verify fixer on the next rung"; a lost fixer can be retried on the same rung, and a re-entry fixer jumps to the last one.
- `internal/weaverengine/run.go:758`: `planDirDisplay` says it spells the plan directory relative to the panes' directory; outside that directory, or when `filepath.Rel` fails, it returns it unrelativized.
- `internal/yamlengine/layers.go:3`: "Every operation ... shares one notion of a unit", but `RemoveKeys` and `DropTemplateEqualNames` do not use the unit rule.
- `internal/yamlengine/layers.go:160`: "It never scaffolds from the template, which only decides which keys are known", but the template also decides how a value is written.
- `internal/weaverengine/resume.go:82`: every fixer with a recorded outcome is stopped, says the comment; line 97 also skips a fixer with no record.
- `internal/weaverengine/reset.go:46`: `ReadPlanAt` "returns the plan file name", but it returns bytes. The worker may have misread "the plan file name as the records commit rev held it".
- `internal/yamlengine/follow.go:46`: a unit is descended into while each side holds "a mapping or nothing there", but the code descends only when the file holds a mapping.
- `internal/weaverengine/state.go:152`: "A key the type does not know is kept, never refused", but `json.Unmarshal` drops unknown keys and `SaveState` writes only the struct.
- `internal/weaverengine/run_fixture_test.go:550`: says `drop` removed the verified-tree entries, but `drop` only appends the command to `dropped`. This is a fake, so the comment may be right about what it stands for.
- `internal/weaverengine/verify.go:48`: "Run refuses any other nil seam", but the field comments say nil is valid for `DriftAmendments`, `DropPass` and `MergeParent`.


## short-area-04


These are the workers' findings, left as they were; the lead did not verify them against the code.

- `internal/yamlengine/resolve.go:45`: the docstring says "every scalar leaf node" is expanded, but mapping keys are not;
  the loop at lines 62-64 expands the values only.
- `internal/yamlengine/set.go:23`: says a `KV` value is a scalar, or a YAML flow list for a list key.
  `SetEntries` requires a JSON object for an undotted key, and open-map keys also take flow mappings.
- `internal/yamlengine/set.go:31`: says `Unknown` lists keys absent from the template's leaf and list keys.
  `unknownKeys` is also given `openMaps`, `perNameMaps` and `entryLeaves`,
  and keys under those are accepted without being template leaves.
- `internal/yamlengine/set.go:101`: the `SetValues` docstring makes the same claim, against `Any key P.<name> is known`.
- `internal/yamlengine/set.go:120`: says a pair under an open map sets `<name>` to the scalar value.
  `openMapEntryNode` gives a flow mapping or list for a value starting with `{` or `[`.
- `internal/yamlengine/set.go:216`: says every key but a per-name entry key has a real node in `templateNode`.
  New open-map names are appended by `mapping.Content = append(...)`, and shaped keys are created by `setShapedValue`.


## long-area-01


The workers reported these and left them as they were.
Paths start at `internal/`, and line numbers are those after the reviews.
The lead found each sentence at its line but did not check the claim against the code.

- `discussionparser/carryover.go:77`: "Every line outside the written entry stays byte-identical",
  but removal drops a blank separator line before the entry and append inserts one.
- `kwinplace/doc.go:8`: the script lock is said to be held until the script has left KWin,
  but `Arm` releases it on return while the arm script stays loaded (`runner.go`, `defer scriptLock.Release()` and `kept = true`).
- `kwinplace/doc.go:44`: a window left where it opened is said to take no home,
  but in off mode `placeLocked` records it with `Unanchored` false and `updatePlaces` rehomes it.
- `kwinplace/doc.go:51`: the window is said never to show on the active desktop first,
  but `arm.go` logs that with no desktop planned it opens where KWin puts it.
- `kwinplace/homeread.go:32`: `movedWindow` is said to stand in a tile,
  but `planMovedWindows` also returns an untiled window that is on its home.
- `kwinplace/homeread.go:119`: "Such a window stands in a tile of a desktop it was not last recorded on" differs the same way.
  The same block has a `parentOf` line that describes a parameter of another declaration.
- `kwinplace/places.go:248`: an entry naming a newer window of the worktree is said to be left unchanged,
  but the loop re-homes it before the newer-window check.
- `kwinplace/planner_test.go:119`: the title is said to be `"T<n>"`, but the code sets `"T<n>!"`.
- `kwinplace/retile.go:117`: an error from a query is said to mean no window was placed,
  but the query after the applies returns the report with windows already placed.


## long-area-02


These are the workers' findings; I did not check them against the code.
Line numbers are as the files stand now, and paths start at `internal/`.

- `weaverengine/reset.go:79`: the `Reset` docstring says "It refuses, changing nothing",
  but `settleRecordedStrands` stops strands before the later refusal "no batch recorded a start commit".
- `weaverengine/reset.go:81`: it says a reset over an absent state file is refused unless a marker's commit is pending,
  but a marker with nothing pending is removed and the call returns `Finished: true`.
- `yamlengine/follow.go:46`: `FollowTemplate` says a unit is descended into when the file holds "nothing there",
  but the code requires the file and the template to hold mappings.
- `yamlengine/follow.go:55`: it says a unit copied in from the template carries none of its comments,
  but updated units keep the file's comments.
- `weaverengine/verify.go:181`: `runVerify` says a budget-only run halts with no fixer,
  but `haltOnBudget` merges the parent and verifies again when a merge can help.
- `weaverengine/verify.go:183`: "A rerun that passes halts on the first run's budget findings alone" has the same problem.
- `weaverengine/verify.go:174`: the `Halts` field comment has the same problem.
- `weaverengine/render.go:4`: the header says the attempt "reads no whole file" of the run's records,
  but `journalText` reads the whole journal.
- `weaverengine/run_fixture_test.go:581`: the comment says `dropped` holds the commands whose entry "drop removed",
  but the fake only records the command.
- `yamlengine/move.go:29`: `Move` says its paths are relative to the prefix moved under,
  but `MoveBetween` has no prefix and uses paths from the root.


```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-24): No test seam: the task corrects comments only

Decision: The run changes comments and docstrings alone, so no test can fail before the change and pass after it. A case where the code is wrong is reported and its code left unchanged. The entry holds only while the diff changes no code line.

Rationale: The board entry has the run correct false comments and change no code, so there is no behaviour to test

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - kwinplace-doc-homes-paragraph-incomplete (class design, severity MEDIUM, open in rounds 1)
  - setsparse-open-map-value-ignores-shapes (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
