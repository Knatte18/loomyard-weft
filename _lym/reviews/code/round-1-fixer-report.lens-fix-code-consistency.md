```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check that the F2/F3 doc fixes agree with their surroundings and cover every sibling site.

Findings whose set I left unchecked: none. One search covered both F2 and F3. The only two sites that listed which programs count are `internal/gatecli/farmdoc.go:226` and `docs/gate-farm.md:310`, and both are fixed. `internal/gatecli/farmroute.go:369` and `contracts/stencils/beam/beam-fragment-board-tidy-upkeep.md:17` say only "a program the farm run carries", so they still agree.

**LOW**: `internal/gatecli/farmdoc.go`, the added line "Such a language counts only when the farm request carried its dependencies."
- **Summary:** it can be read as "only when they were sent", which the code does not hold, and it words the criterion differently from the F3 text ("could read the dependencies its lock files name").
- **Evidence:** `internal/gatecli/farmattempt.go:571-580` drops an extra language's dependencies from the run request when this machine cannot send them. `toolchains` was fixed earlier, from the read in `farmDependencies` (`farmchoice.go`), so that language's programs still count as carried.
- **Scope of the error:** the sentence is true only if "farm request" means the lease request.

Tool calls:
- One `grep` across the repo's Go, Markdown and template files for the carried-program rule and `farm.toolchains`, because my context held only the sites the review named.
