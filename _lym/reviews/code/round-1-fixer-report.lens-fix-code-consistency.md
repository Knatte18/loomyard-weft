```yaml
lens: fix-code-consistency
outcome: reported
```

Task: check the F1/F2 doc and comment edits for consistency with their siblings.

No findings.

- **F1 (docs/dotnet-hub.md:140-141):** The rewrite now agrees with lines 168-170 of the same file. I found no other doc that still says Finalize takes no carry. Searches for "no such carry", "exact tree it lands" and "only a pass of its exact tree" over `docs` and `internal` found nothing stale.
- **F2 (internal/gatecore/green.go:47-55):** The new `ExactTreeOnly` and `OpenGreen` comments match the `greenRun.exactTreeOnly` comment at `internal/gatecli/green.go:399-403` and the wording at `internal/gatecli/doc.go:326`. The other `ExactTreeOnly` uses (`internal/gatecli/green.go:445`, `:537`, `:602`, `internal/gatecli/scope.go:847`) carry no prose that needs updating.
- **Sets left unchecked:** none.

I ran `cd` once before the grep; it changed nothing, and I used absolute paths after that. I created no throwaway repositories.

Tool calls:
1. `grep` over `.go` and `.md` files for the stale wording. My context lacked the repo-wide set of sibling statements. The `cd` made it search the wrong place, so it returned nothing.
2. `grep` for "no such carry", "exact tree", "own tree" and `ExactTreeOnly` over `docs` and `internal`, by absolute path. This redid call 1 correctly.
