```yaml
lens: code-correctness
outcome: reported
```

Task: check the correctness of each branch the diff changes (code-correctness lens).

**Branches traced:**

- **`TestCommand_PullHubFromATaskPair` setup** (`internal/fabriccli/hubpull_integration_test.go:55-58`). Correct.
  - Case run: a `"."` copy, then `AddPair(t, h, "task")`, then `CloneSecond`.
  - `AddPairWith` runs `Topology.Add` and then `CoalescePushBothAt` (`internal/hubforge/hub.go:501-507`), so both branches of the pair reach the copy's own bares before `CloneSecond` clones them (`hub.go:346`). That is the same order `buildTemplateIn` uses when it adds `TemplatePairSlug` (`internal/hubforge/template.go:225-227`).
  - The old template checked the board against its upstream tip after the add (`template.go:231`), so the add leaves the board pushed on a copy as well.
  - Failure path: a failed add or push calls `tb.Fatalf` on the test's own `t`, so the test stops before it reaches any step.
  - Renaming the pair from `pair` to `task` changes no assertion. The test asserts sides and the prime's name (`hubpull_integration_test.go:84-89`), and only the runner's cwd names the slug (`:79`).
- **`TestCommand_HubWithoutItsBoltNamesTheResetClone/TwoRepository`** (`reconcile_missingbolt_integration_test.go:41-48`). Correct.
  - `h.Container`, `h.Path` and both bare URLs come from the copy's `hubAt` rebase (`template.go:528-536`). So the expected refusal strings name the copy's paths, never the template's.
  - `push --all` on the copy's `PrimeRecords` reaches the copy's own records bare, because `relocateHub` rewrote the remote URL and verified it (`template.go:593-616`).
  - The clone into `h.Container` hits an existing hub at `h.Path`: `Container` is `<tmp>/container` and the hub sits under it, as it did in the template.
- **`/TwoRepositoryWithUnpushedRecords`** (`:49-55`). Correct.
  - The case depends on the prime records holding commits origin lacks.
  - The template was built through the same `cloneHub`, which leaves the reconcile commit amended locally and unpushed (`hub.go:416-433`). Relocation copies that state.
  - `commitRelocatedBinding` amends and pushes only the board (`template.go:475-480`), not the prime records.
- **`TestWorktreeSeam_CloneAndPullVerbs`, its three copies** (`worktreeseam_integration_test.go:39-47`). Correct.
  - Each copy gets its own `tb.TempDir()` root and bares (`template.go:455-462`). So `CommitOnBare` on `failing.CodeBare` and the upstream push on `pulled` touch neither the template nor the other copies.
  - The copies are taken before `InstallWorktreeSeam` (`:59`). Only a first-use template build would run `CloneAndWire`, and it runs at the first `CopyHub`, before the seam, so the seam's recorder sees no fixture event.
  - The `pulled` case removes and re-creates the rendered file in the copy's prime (`:149-155`), which exists because relocation copied it.
- **Tier-1 run**: all three tests passed (`--- PASS` for each, `ok internal/fabriccli 6.421s`). The handler ran this in the inherited context.

**Findings:** none.

**Tool calls:** none. I created no throwaway repository.
