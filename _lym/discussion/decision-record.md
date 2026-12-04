## Goal

````markdown
Imported from [issue #393](https://github.com/Knatte18/loomyard/issues/393).

## What happened

`lym gate test --host farm --tier 1 --all`, run once by a review fixer with an installed lym at revision `ca3938339`, ended on the farm machine septim before any test ran.
The Go compiler segfaulted while building a test package.
The call reported:

```
gate test: tier1 all host farm:septim wait 0.9s discovered 0 passed 0 failed 0 skipped 0 wall 19.1s exit 1
gate test: started 0 test binaries in tier1
gate test: failure report, every failure of this call:
tier1 (exit 1) on the farm machine septim; repeat it there with --host farm
  its output:
    # github.com/Knatte18/loomyard/internal/landingshed [github.com/Knatte18/loomyard/internal/shedengine.test]
    unexpected fault address 0x0
    fatal error: fault
    [signal SIGSEGV: segmentation violation code=0x80 addr=0x0 pc=0x59a15b]
```

The top of the compiler's stack:

```
runtime.sigpanic()
internal/stringslite.HasPrefix(...)
strings.HasPrefix(...)
cmd/internal/obj.(*writer).StringTable.func1(...)
cmd/internal/obj.(*Link).traverseSyms(...)
cmd/internal/obj.(*writer).StringTable(...)
cmd/internal/obj.WriteObjFile(...)
cmd/compile/internal/gc.dumpLinkerObj(...)
```

The tier ran with `GOFLAGS=-trimpath -p=16 -timeout=20m -parallel=12`.
The cause of the fault (the machine's hardware, its Go toolchain or its build cache) was not investigated.

## Why it is abnormal

A compiler crash is a fault of the farm machine or its toolchain, not of the tree under test.
The call reports it as an ordinary tier failure with exit 1 and advises repeating it on the farm, with nothing marking it as infrastructure.
The fixer was allowed that one call, so the proof it was meant to give was lost.

## What to do

- Check septim: memory, the Go toolchain and the build cache.
- Have the farm gate recognise a toolchain crash (`unexpected fault address`, `fatal error: fault` inside `cmd/compile`) and either retry it, on another machine where one is available, or report it as an infrastructure failure distinct from a test or build failure.
- Record which machine faulted, so repeated faults on one machine are visible.

Provenance: task `farm-dotnet-on-path`, note `burler-code-r1.md`.
````

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - farm-attempt-crash-path-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
