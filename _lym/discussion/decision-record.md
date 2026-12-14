## Goal

```markdown
Imported from [issue #457](https://github.com/Knatte18/loomyard/issues/457).

**What happened.** "The tier1 gate on the farm twice killed the `cmd/lym` test binary at the 4096 MB memory limit while the C# fixture compile ran."
"The same tree passed with `--host local`."

**Why it is abnormal.** The same tree gets a different gate verdict by host, and the farm failure says nothing about the change under test.

**What to do.** Find why the `cmd/lym` tier1 binary exceeds the limit on the farm during the C# fixture compile, then raise the farm limit for it or bound the compile's memory.

Provenance: tent-git-host-runs/burler-code-r1.md
```

## Scope

## Decisions

### Added after Discussion (parent, 2026-12-14): No test seam: the farm-only dotnet memory excess

Decision: The fix caps the C# fixture compile at -maxcpucount:1 with DOTNET_gcServer=0 and adds no red-first test.

Rationale: The excess follows the farm host's processor count and memory; no test on the gate host fails on the merge base, and the changed test is the compile test itself.

## Constraints

## Auto-mode assumptions

## Open risks

## Acceptance criteria
