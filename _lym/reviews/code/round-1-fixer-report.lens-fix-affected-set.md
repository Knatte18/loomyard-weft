```yaml
lens: fix-affected-set
outcome: reported
```

No findings. This was the fix-affected-set lens over F1, F3, F4 and F5.

- **F1:** one grep for "not starting on the farm" and "does not start" under `docs/`. The preamble outcome (`docs/research/farm-dotnet-live-trial.md:11`) and the index outcome (`docs/research/README.md:243`) are updated and match. The remaining "does not start" hits are the study body (`farm-dotnet-live-trial.md:34`) and the index summary line (`README.md:240`). Both describe what the trial observed, and the review says to leave the body unchanged. The other hits are unrelated studies.
- **F3 and F4:** the same grep also listed every caller of `openToEveryUser`: `provision.go:550` (the fresh distribution), `provision.go:557` (the kept copy) and `serve.go:448` (the root-mode start repair). All three now go through the symlink-skipping walk. F4 changed only the kept-copy branch, so `serve.go:448` is unchanged. It returns its own error, and the review did not touch it.
- **F5:** `internal/farmserve/doc.go` names both the root-mode start and the send of a kept version. They are the only two repair sites, `serve.go:448` and `provision.go:557`.
- **Left unchecked:** F2, which is decision-class and held by the parent.

Throwaway repositories created: none.

Tool calls:
1. One `grep` over `docs/` and `internal/farmserve`, because the context did not hold the other mentions of the dotnet fault or the other callers of `openToEveryUser`.
