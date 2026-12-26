```yaml
lens: fix-code-correctness
outcome: reported
```

Task: check the correctness of the code this fix changed (`optionWord` and the split condition in `scopeInvocations`, the extended test row, and the doc and comment statements about them).

**LOW: the `optionWord` comment in `internal/gatecli/tiers.go` claims more than the pattern does.**
- **Changed text:** "An absolute path does not match."
- **Evidence:** `^(-|/[A-Za-z]+(:|$))` matches a one-segment, letters-only absolute path such as `/src` or `/work`, through the `/[A-Za-z]+$` branch.
- **Effect:** `all_targets: "/src /tests"` would go into one `dotnet test` command and not be split.
- **Likelihood:** a test directory at the filesystem root is very unlikely, so narrowing the sentence is enough, for example to "an absolute path of two or more segments, or with a dot in it, does not match".

No other findings. I traced these:
- **Switches and paths:** `-c`, `/p:X=1`, `/m:4` and `/nologo` match, while `/home/x/A.csproj`, `A.sln` and `Release` do not.
- **Blank value:** with no words or one word, the single invocation is kept, and the nested-module invocations are still appended after it.
- **Extended test row:** it fails with the slash branch removed, as shown by the parent's red-check run. F2 adds no test, as the review asked.
- **Farm sentence in `docs/dotnet-hub.md`:** it agrees with the `BarResultsFile` and `BarCountedInvocations` cases in `placement.go`.

No further tool calls, and no throwaway repositories created.
