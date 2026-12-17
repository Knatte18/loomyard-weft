# Decide on the fixture and git-layer findings of the git call sources study

`test-git-call-sources-decisions` · Note · feature

Depends on: [`test-git-call-sources`](design-test-git-call-sources.md)

The study `docs/research/test-git-call-sources.md` splits the tier2 git processes of `internal/battencli`, `internal/fabricengine`, `internal/boardengine`, `internal/pairteardown`, `internal/fabriccli`, `internal/beamcli` and `internal/landingshed` into fixture setup and code under test: 28,497 of 54,578, 52 percent, are fixture setup.

Findings that ask for a decision:

1. **Build pairs into hub templates once per test binary.** 70 percent of the fixture git, 19,828 processes or 36 percent of all seven packages' git, is pairs and one-repository or second-clone hubs built per test through production verbs (`hubforge.AddPair`, `AddPairWith`, `NewOneRepoHub`, `CloneSecond`). The study recommends one shared `hubforge` restructure that lets a test copy a hub already holding the pairs it needs. It saves only where tests share a template, as `internal/loomcli`'s move showed, so tests are first grouped by the hub they need.
2. **The production git layer's lookups.** `gitexec`'s `remote get-url` before each remote command and its `config --list` per directory are 20 percent of all git processes, on both sides; `gitrepo.Repo.HasUnpushed` adds 2,149 more. Cutting them, such as by reading the URL and config in process, is a production change and needs a decision.
3. **`internal/battencli` and `internal/fabriccli`.** Their code side is the larger, 57 and 60 percent; the study puts a per-package restructure after `internal/loomcli`'s pattern after the template restructure.
4. **Keep the census flags.** `internal/testkit/costkit`'s opt-in `-costkit.git-census` flags landed with the study so the count can be repeated after a restructure; decide whether to keep them.
