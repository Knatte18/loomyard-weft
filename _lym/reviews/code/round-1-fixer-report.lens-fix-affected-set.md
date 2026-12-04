```yaml
lens: fix-affected-set
outcome: reported
```

Task: affected-set check of the round-1 fix.

Findings left unchecked: none of the set-premised ones. I searched for F5, F7, F6, F10 and F4, and checked F1 from context. F2 and F3 have no set to rerun, and F8 and F9 are not the fixer's.

1. **LOW**: F6/F7 changed text (`farmchoice.go` refusal, the `docs/overview.md` farm passage). Their sibling in `internal/gatecli/farmdoc.go:137-141` was not reached.
   - It still says "A farm request names the dependencies of the hub's language that the worktree names".
   - It also says without qualification that "A .NET package the farm needs and the global packages folder lacks refuses the call".
   - `farmDependencies` also sends each `gate.farm.toolchains` language's dependencies. For an extra .NET language, `runFarmAttempt` warns and leaves the group out instead of refusing (`farmattempt.go:442-447`).
   - A search of `farmdoc.go` for "toolchains", "other language" and "besides the hub" found nothing, so no other passage there covers the extras.

No other gaps:
- **F10:** both `toolchainStream` constructors (`connection.go:229`, `update_test.go:405`) set a spool.
- **F4:** the only readers of `Farm.Toolchains` are `farm.go:154` and `farmchoice.go:247`, and both get the validated list.
- **F7:** `farmlisten/doc.go:28-30` already names the extra toolchains.

Tool calls (4 of 6):
- grep for "left out / cache lacks" wording across docs, `doc.go` files and the template: searched for F5 twins not in context.
- grep for "hub's language / provisions the farm / toolchain distribution": searched for F7 twins not in context.
- grep for `toolchainStream`, `.spool`, the refusal text and `Farm.Toolchains`: reran the F10, F6 and F4 searches over all of `internal`.
- grep in `farmlisten/doc.go` and `gatecli/farmdoc.go`: those passages were not in context.

No throwaway repositories created.
