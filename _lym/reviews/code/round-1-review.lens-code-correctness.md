```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff adds or changes through a concrete case, including empty, nil, boundary and failure inputs.

## Per function or branch: the case I ran, and whether it is correct

- **`langtable.CounterKindNamed`**
  - `""` and `"tap"`: index is -1, so it returns kind 0 and false. Every caller checks the bool (`counterKindOf`, `farmBar`, `newCounter`, `checkTierCounter`). Correct.
- **`langtable.ResultsFormatNamed`**
  - `""` gives `ResultsNone`, true. `"none"` and `"xml"` give false. Correct.
- **`gateslot.checkTierCounter`**
  - go-json with no results: loads. Correct.
  - vstest with no results: loads, because its results are optional. Correct.
  - pytest with no results: refuses `counter`. Correct.
  - vitest with no results: refuses. Correct.
  - trx on go-json: refuses "reads no results file". Correct.
  - junit on vstest: refuses "reads results trx". Correct.
  - junit on pytest with no `{args}`: refuses. Correct.
  - `results: xml`: the text is "want trx, junit or no results", the same as at the base. Correct.
  - `test_cache` on vstest: the text is "want counter go-json, or no test_cache". Correct.
  - Moving the check ahead of the `diff_only` check only changes which refusal a config with two faults sees first. No acceptance changes. Correct.
- **`wordList`**
  - 0 words gives `""`, 1 word gives the word, 4 words give "a, b, c or d". Correct.
- **`gateslot.Tier.ResultsFormat` and `Tier.CounterKind`**
  - A loaded tier always holds a declared value. An undeclared value reads as none or undeclared. Correct.
- **`gatecli.newCounter`**
  - `"tap"` errors and lists the declared kinds. Each of the 4 declared kinds builds its counter. Correct.
- **`counterKindOf`**
  - An undeclared counter gives the zero `counterKind`. Every caller nil-checks its function field, or the counter is refused at build. Correct.
- **`startInvocationResults`**
  - go-json share: share words are nil, so args are unchanged. Correct.
  - vstest trx with `MkdirTemp` failing: returns args with no TRX words, and the path is empty. Correct.
  - pytest junit with no caller file: makes a temp dir, and args are `--junit-xml=&lt;dir&gt;/gate.xml` then the call's args. Correct.
  - vitest junit share with a caller file: args are the 3 reporter words, then `--passWithNoTests`, then the call's args. Correct.
  - junit with `MkdirTemp` failing: path is empty, so `finish` reads `""`, the file is unread and the exit becomes 1. This is the base's pytest behaviour. Correct.
- **`invocationResults.finish`**
  - Format none returns exit with no flush, as at the base.
  - vstest trx whose dir is empty: now flushes, then returns exit. At the base it returned without a flush, but the flush only releases a pending last line early, which is harmless. Correct.
  - junit with a caller-named file: it is read, and `discard` does not remove it. Correct.
- **`junitCounter.readInvocation`**
  - vitest, unread, exit 0: returns 1 and records only the unread cause. Correct.
  - vitest, unread, exit 1: records exit 1 and the unread file. Correct.
  - pytest, unread, exit 5: returns 1. Correct.
  - pytest, read, exit 5 with 0 discovered: returns 0. Correct.
  - vitest, read, exit 1: stands. Correct.
  - `isNoTestsExit` with `noTestsExit` 0 never matches. Correct.
- **`junitCounter.RunMessages`**
  - vitest exit 1 gives "vitest of tier0 exited with code 1". pytest exit 4 appends ", a usage error". Correct.
- **`resultsArgsRefusal` and the owned-word functions**
  - Format none returns `""`. Correct.
  - vitest: `--outputFile`, `--outputFile=x` and `--outputFile.junit=x` are refused, and `--junit-xml=x` passes. Correct.
  - vstest: `--logger:trx` splits at `:` and is refused; `-l trx` is refused; `--logger console;…` passes. The behaviour matches the base. Correct.
  - pytest: `--junitxml=x` is refused. Correct.
- **`splitOptionWord`**
  - `--outputFile.junit=C:\x` cuts at the first `=`, because `:` comes after it. Correct.
- **`resultsFileLines`**
  - go-json: `runMessages` is nil, so it returns nil. vstest builds the same lines the base did. Correct.
- **`noTestNotice`**
  - vstest with 0 discovered gives a line. pytest and vitest give `""`. Correct.
- **`farmRunRequest`**
  - vitest share: the reporter words with `"$LYM_JUNIT_FILE"`, then `--passWithNoTests`, then the call's args. The results format is `junit`. Correct.
  - go-json share: no words, and the format is `""`. Correct.
  - pytest whole: the line is the same as at the base. Correct.
- **`runFarmAttempt`**
  - junit with `readInvocation` set: reads the farm file through the kind. Correct.
  - go-json: no results file. Correct.
- **`farmBar` and `farmcore.RunBar`**
  - For vstest with and without trx, vstest with 2 invocations, pytest and vitest with 1 and 2 invocations, and go-json with 2 invocations, the bar is the same as the base's bar. Correct.
- **`farmwire.RunRequest.AsksForJUnitFile`**
  - `"junit"` gives true. `""`, `"trx"` and unknown values give false. With false the farm sets no file, so the hub gets no verdict and runs the tier locally. Correct.
- **`farmserve` `runRequest` and `runSession.run`**
  - The JUnit file env and the results chunks are gated on `AsksForJUnitFile`. Correct.
- **`uvLockDependencies.settings`**
  - With root `/r`, it returns `UV_FIND_LINKS=/r/deps/uv-lock/wheels`. Correct.
- **`sharedDirNames`**
  - `deps/uv-lock` reduces to `deps`. A duplicate `deps` would be harmless. Correct.
- **`ramRoot.sweep`**
  - `pythonwheels` as a real dir is removed. As a symlink, `os.RemoveAll` removes only the link. `deps` is kept. Correct.
- **`linkSharedCaches`**
  - With `root/deps` missing: it is created, then the `deps/uv-lock` link is made. The shared directory's `pythonwheels` is left untouched. Correct.
- **`ownSharedParts`**
  - Moved unchanged. Correct.
- **`worktreeTree.Dependencies` retired-root removal**
  - With `fetchRoot` `.../farm/fetched`, it removes `.../farm/wheels`.
  - With `fetchRoot` empty, it skips.
  - A missing dir gives a nil error.
  - A symlink is removed as the link only.
  - A failure is logged as a warning and decides nothing.
  - It touches no directory a current-binary fetch writes. Correct.
- **`uvLockDependencies.archive`**
  - An empty `FetchRoot` gives an error naming the fetch root. Otherwise the wheel root is `&lt;fetchRoot&gt;/uv-lock`. Correct.
- **`scopeInvocations`**
  - Modules give `share: true`. Explicit targets, a whole run and no tests give no share. Red-first uses explicit targets (`redfirstpython.go:115`), so it never gets `--passWithNoTests`. Correct.
- **`junit_integration_test` record mode**
  - Lines from other runners are appended after the fresh pytest lines. `sources.txt` has no header line, so nothing is duplicated. Correct.

## Findings

None. Every case I ran gave the right result, and no failure path leaves state inconsistent.

One point I could not settle, so it is not a finding: the claim that a `--passWithNoTests` share whose files match nothing passes depends on vitest writing a JUnit file with zero tests. If vitest wrote none, `junitCounter.readInvocation` (`junitcounter.go`, the unread branch) would turn exit 0 into 1. No recording pins this case, and vitest is not on this machine, so I could not run it.

## Tool calls

1. `head` of `testdata/junit/sources.txt`, plus a grep of `junit_integration_test.go` for how `sources` is built: to check whether a header line would be duplicated in record mode. Only the diff's hunk context was in my context.
2. A grep of `internal/farmserve` for `cachePath(` and `.cache(`: to check that received files unpack below the nested `deps/uv-lock` directory. The unpack site was not in my context.

I created no throwaway repositories.
