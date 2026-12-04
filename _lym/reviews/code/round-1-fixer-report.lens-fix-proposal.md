```yaml
lens: fix-proposal
outcome: reported
```

Task: challenge the reviewer's proposals that the fixer applied as proposed (F1, F2, F6–F11).

Finding (LOW): the F7 fix left sibling statements of the old "once per call" claim unchanged.
- `internal/gateslot/template.yaml:54` says "The build a gate.tiers.<tier> entry with shared_build runs once per call".
- `internal/gatecli/doc.go:252` says the build is "run once per call".
- `docs/overview.md:1093` says a hub's `build` step "runs once per call inside the slots of the first tier that sets `shared_build`".
- `docs/dotnet-hub.md:68` says lym "runs once per call before it".
- The fixed text now says a tier run sent to the farm builds again as its first command. The doc.go farm paragraph covers this at lines 268-273, but the three siblings above do not.
- The reviewer's F7 fix named only `template.yaml:17` and `PATTERN-gate-slot.md:25`, so the same defect survives at the other sites.
- `docs/dotnet-hub.md:109` is not shown by my grep, but the review says it states per-run building.

No other finding. I built no breaking case against F1, F2, F6, F8, F9, F10 or F11:
- F1: the fixer's own red-check showed both new rows fail with the local build removed.
- F10: `TestFarmBar` passed with the build-only row in the table.
- F2 (the door change), F6, F8, F9: text-only changes, with nothing in the diff that breaks them.
- F11: it adds a line before `reportBlocked`'s own "did not run" line. That is a mild redundancy, not a defect.

Tool calls (1):
1. A grep for "once per call" across `.md`, `.yaml` and `.go` files, to find siblings of the F7 text. My context held only the two sites the review named.

I created no throwaway repositories.
