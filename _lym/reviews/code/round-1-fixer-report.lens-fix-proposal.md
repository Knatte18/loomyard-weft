```yaml
lens: fix-proposal
outcome: reported
```

No findings.

Each proposal held when I built a case against it:

- **F1:** The new outcome text sits in the preamble and the index entry, and the two read word for word the same. The study's `status`, `date`, `commit` and `by` keys and its body are unchanged, as the proposal required.
- **F3:** `openToEveryUser` is called only on `dist`, which `os.Mkdir` made, and on `target`, which `os.Rename` moved from `dist`. Neither root is a symlink, so skipping symlink entries cannot skip the root. A link inside the tree stays as it is. A link to a file inside the distribution still gets opened through its own walk entry. A link to a file outside it was not meant to be touched.
- **F4:** Falling through to `RemoveAll(target)` and `Rename(dist, target)` is sound. `dist` was already opened at `provision.go:550`, and `storeToolchain` holds `toolchainStoring` across the swap. The replacement runs only when opening the kept copy fails, which is the case where that copy is already unusable for the run user.
- **F5:** The new sentence matches the code. `serve.go:447-452` opens each kept version at a root-mode start, and `provision.go:556-557` does the same on a send of a version already kept.

Calls made:
1. Read `internal/farmserve/serve.go:435-464`, to check that the root-mode start repair F5's sentence describes exists. My context did not hold `serve.go`.

I created no throwaway repository.
