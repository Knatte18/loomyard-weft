```yaml
lens: fix-consistency
outcome: reported
```

Task: fix-consistency check of the round's change set against its surroundings.

1. **MEDIUM**: the twin of F1/F3 in `docs/overview.md:2002-2003` (the Run-Shed paragraph) was left unchanged.
   - It still says "so a second driver is never stacked. The bootstrap itself is idempotent against a driver already alive."
   - The changed `Call` doc (`internal/battenshed/innerrun.go:353-356`) says "A live driver that holds no lock yet may get a second driver process started beside it."
   - The changed `InnerRunDeps.Spawn` doc (`internal/battenshed/deps.go:169-172`) says the same.
   - F5's new `driver_starting` sentence at `docs/overview.md:1288-1290` is in this same file, so the file now describes the yield-and-adopt path while still claiming idempotence against any live driver.

2. **LOW**: the new lines at `internal/loomcli/doc.go:108-109` ("refused with the retryable kind `driver_starting`, and the driver is left running") sit uneasily with the unchanged readiness paragraph a few lines below (about `:121-124`).
   - That paragraph names the driver lock as the Go driver's readiness signal, then says "A readiness refusal removes the driver strand, so the next start spawns a fresh one."
   - `driver_starting` is a Go readiness refusal that removes nothing and leaves the child running. The strand sentence needs to be limited to the loom (LLM) driver.

3. **LOW**: the rewritten safety reason in `internal/battenshed/innerrun.go:353` ("safe, because only one driver can hold the driver lock") covers only a Go driver.
   - `internal/loomcli/bootstrap.go:50-57` says a live loom (LLM) driver session is seen by its strand and takes no driver lock.
   - For an `llm`-seeded child, safety rests on the bootstrap's strand check, which the new text dropped along with the "idempotent" wording.

I found no other disagreement in `internal/battenshed/doc.go:53-55`, the `ErrChildDriverStarting` doc, the `childSpawnError` doc in `internal/battencli/wire.go`, or the resume refusal list in `internal/loomcli/doc.go`.

Tool calls (3, all read-only):
- grep for "idempotent", "never stacks" and "second driver" across the packages and docs: my context did not show other copies of the claim.
- grep for the refusal kinds and sentinels: my context did not show every site that lists them.
- sed over `docs/overview.md:1985-2008`, `internal/loomcli/doc.go:125-150`, `internal/battenshed/doc.go`, `internal/battenshed/deps.go:55-72` and `internal/battencli/wire.go:515-530`: my context lacked these spans.
