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

## Rulings

<!-- lym:ruling arbiter-r1-4d1253 -->
- Ruled by arbiter on 2026-12-14, on finding F1, at round 1 at Code-Bouncer of run farm-tier1-cmd-lym-oom: Option (b): keep -maxcpucount:1 and DOTNET_gcServer=0 as the record decision prescribes and accept that they leave the farm tree over the limit; the fixer adds a new commit, never an amend, with a Root-Cause trailer naming lym.test's own ~3 GB plus a Go link process (646-659 MB) as what passes 4096 MB, and the change description and comments claim no memory bound.
  Follow-up work outside the run, filed as the board note farm-tier1-cmd-l-followup-4d1253 (Bring the cmd/lym tier1 test binary under the farm memory limit).
<!-- /lym:ruling arbiter-r1-4d1253 -->

<!-- lym:ruling arbiter-r2-c37209 -->
- Ruled by arbiter on 2026-12-14, on finding F1, at round 2 at Code-Bouncer of run farm-tier1-cmd-lym-oom: Commit 08b36acaa's Root-Cause trailer meets ruling arbiter-r1-4d1253. It names lym.test (3032-3055 MB) plus the Go link process (646-659 MB) as about 3.7 GB of the 4168-4209 MB tree that passed 4096 MB. That is the correct reading of the ruling's phrase "what passes 4096 MB", since those two figures alone sum to 3678-3714 MB. F1 leaves no further fixer work.
<!-- /lym:ruling arbiter-r2-c37209 -->
