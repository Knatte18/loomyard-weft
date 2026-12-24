```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens over the diff at HEAD, 829d6a5aa. I traced the code and ran no test or build.

**Functions and branches, with the case I ran**

| Function or branch | Case | Correct |
|---|---|---|
| `withoutCode` | Explicit targets, red-first's exported checkout included | Yes: returns before any git read |
| `withoutCode` | Scope `marked` | Yes |
| `withoutCode` | `--card` whose named package does not exist | **No**, F1 |
| `withoutCode` | `guards` set to an empty, non-nil map | Yes: skips the guard scan and plans no guard run; `--guards` under a non-Go scoper is still refused |
| `lacksCode` | Row with no source extension (`none`) | Yes: false |
| `lacksCode` | Last file removed, unstaged | Yes: the index still lists it, so the tiers run |
| `lacksCode` | Last file removed, staged | Yes: the base holds it, so the tiers run |
| `lacksCode` | Untracked first file | Yes: the tiers run |
| `lacksCode` | `Files`, `changeStart` or `TreeFiles` fails, or HEAD is unborn | Yes: logs a warning and the tiers run |
| `lacksCode` | The only code is in a submodule | **No**, F3 |
| `lacksCode` | Hub row has no code, but a tier runs another language | **No**, F2 |
| `changeStart` | `--base` given; parent known; no parent (HEAD); merge base unreadable | Yes; the no-parent bound is declared |
| `changeStart` | `--tier0-base` after a merge-in | Yes: uses the merge base with the parent, which still holds a package the task removed |
| `noCodeLine` | go, with an empty runner list; typescript | Yes |
| `planTierRuns` | `noCode` with a target-taking tier, `noTests` and `shared_build` | Yes: no invocation and `buildOnly` false |
| `planTierRuns` | `noCode` with a command that takes no targets | Yes: runs as before |
| `scopeInvocations` | `noCode` with `carry: false`, whole or nested modules | Yes: none |
| `unrunNestedLine` under `noCode` | A nested module is present | Yes: no line |
| Empty run through `runListed` and `recordPass` | No invocation | Yes: exit 0, no slot, no green entry |
| `IsCodeFile` | `a.go`, `testdata/a.go`, no extension, root file | Yes |
| `IsCodeFile` | Tracked source only under a directory named `coverage` or `target` | **No**, F4 |
| `parseRow` | Runner extension with no dot | Yes: refused |

**Findings**

**F1: MEDIUM, design, `internal/gatecli/nocode.go:20`**
- **Summary:** A `--card` call whose card names a package that does not exist passes with nothing run, in a repository with no code.
- **Case:** The repository holds only `go.mod`, and card 1 creates `lib/lib.go`, but the file was never written. The card scope's modules are `./lib`. `withoutCode` exempts only `targets` and `marked`, so `noCode` is set and `scopeInvocations` returns nil at `tiers.go:398`, before it reads `sc.modules`. The card gate is green. Before the diff, the tier's command ran on `./lib`.
- **Why it matters:** `CardPackages` deliberately keeps a missing written directory listed; it drops one only when a later card removes it (`internal/planparser/targetdirs.go:144-147`). The record says the gate stays red "when a named target matches nothing".
- **Fix direction:** Also exempt a `scopeCard` scope whose `modules` are not empty.

**F2: LOW, design, `internal/gatecli/tiers.go:210`**
- **Summary:** `noCode` reads the hub row's extensions only, but it also silences a target-taking tier that runs another language's tests.
- **Case:** A `go` hub with no Go file yet has a tier with `counter: vitest`, command `npx vitest run {targets}` and `.ts` tests. `lacksCode` is true, so that tier passes without running, where it ran before.
- **Evidence:** `docs/languages.md` says "a tier names one counter kind, whatever row the hub names". The bounds in `doc.go` do not mention this case.
- **Not checked:** I found no shipped preset that mixes languages this way.

**F3: LOW, design, `internal/gatecli/nocode.go:38`**
- **Summary:** Code inside a git submodule is not seen, so a repository whose only code is there passes with nothing run.
- **Case:** `src` is a submodule holding `.ts` files. The index and `TreeFiles` list only the path `src`, which has no extension, and `ls-files --others` does not enter the submodule. Vitest over `src` would have run those tests.
- **Evidence:** `internal/gitrepo/treereads.go:115` (a submodule is listed as its commit) and `:586-613`.
- **Not checked:** This comes from reading the code and from known git behaviour, not a run. I did not establish whether lym supports submodule hubs.

**F4: LOW, design, `internal/langtable/langtable.go:497`**
- **Summary:** `IsCodeFile` drops tracked source under any path element named like a tool directory, and that error ends in a silent pass.
- **Case:** A TypeScript repository whose only files are `src/coverage/index.ts` and its test, or a Rust workspace whose only crate is `crates/target`. Every file is excluded, so `lacksCode` is true and existing tests do not run.
- **Evidence:** The tool-path lists in `internal/langtable/languages.yaml` (`[node_modules, coverage, .vitest]` and `[target]`), matched against every element at `langtable.go:499-501`.

**Tool calls (2)**
1. Read `dotnetscope.go`, `scopecards.go`, part of `scopekind.go` and `CardPackages`. My context lacked the closing-lines reader of the plan, and whether a card's missing package stays in the scope.
2. Searched for submodule support and for hubs whose tiers use another language's counter. My context lacked evidence of how reachable F2 and F3 are.

I created no throwaway repository.
