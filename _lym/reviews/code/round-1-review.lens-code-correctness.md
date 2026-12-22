```yaml
lens: code-correctness
outcome: reported
```

Task: run the code-correctness lens over the changed code in `c0bd9b424..HEAD`.

**List: function or branch, case run, result**

| Function or branch | Case run | Result |
|---|---|---|
| `machinesetup.Report` | No hubs: own items, claude, token and accounts only, `Items` non-nil. | correct |
| `machinesetup.Report` | `HubNeeds` fails for one hub: it goes to `UncheckedHubs` with a warning, the other hubs go on. | correct |
| `machinesetup.Report` | Unknown farm toolchain: warning, later rows still added. | correct |
| `Result.Complete` | Empty items and no unchecked hubs: true. One `refused` or `below floor` item: false. One unchecked hub: false. No code can produce the removed `n/a` state any more. | correct |
| `machinecli.hubSetupNeeds` | `PrimeOfHub` fails or `gateslot.LoadConfig` fails: error returned with zero needs, which `Report` shows as unchecked. | correct |
| `machinecli.hubSetupNeeds` | `shuttle.yaml` does not parse: no longer read, so the hub is checked. The change description states this. | correct |
| `machinesetup.HostDeps`, `newCommand` | Fields and the subcommand removed; no nil seam is left that `Report` calls. | correct |
| `langtable.parseTent` | Empty block: zero `Tent`, nil settings. Settings only: map filled. A `restore` key is described as refused as an unknown field; I did not run that case. No shipped row holds the key. | correct |
| `sandboxhub.Judge` | Board write with zero-value tenting facts: passes flags, shape and slug, gives `board upsert -- <payload>`. | correct |
| `sandboxhub.Judge` | `config shuttle --set tenting=true`: admitted by `judgeKey`'s confinement branch. `tenting=false` and an unset: refused by the same branch. | correct |
| `sandboxhub.Judge` | `config` with no mode flag: refused by `judgeConfigRead`. | correct |
| `sandboxhub.ReadFacts`, prime does not resolve | Row with a slug: `TaskWorktreesErr` refuses it. | correct |
| `sandboxhub.ReadFacts`, prime does not resolve | Prime write row with no slug, such as `board upsert`: the judge now admits it, where `TentingErr` used to refuse it. `Run` then calls `childDir`, which calls the same `primeOf`, and returns an error with a way forward before any child starts. Nothing is written. | correct |
| `sandboxhub.ReadFacts`, `taskWorktrees` fails | Error kept as its fact and used only by `judgeSlug`. | correct |
| `sandboxhub.HelpText` | Two `section` calls and no format arguments left over. | correct |
| `githubclient.ErrNoTentRoute` | `LYM_GITHUB_API_URL` unset: same sentinel, `errors.Is` still matches. | correct |
| `prebuild_integration_test.go` wrapper write | Write succeeds or fails: the read lock is released before the error check, so `t.Fatal` never exits holding it. | correct |
| `header_linux_integration_test.go` `replaceBinary` | First and second call: `bin+".new"` is absent each time because the rename moved it. The source is streamed, the fork lock is held only during the copy, and a copy failure ends the test. | correct |
| `newSandboxHub` in `smoke_broker_sandbox_test.go` | No tenting set: `WriteShortname` still leaves a file for `SeedBoltConfig` to commit, so the commit has content. | correct |
| `strandbroker` `TestDecide` facts | Field removed; `Judge` reads no missing fact. | correct |
| Deleted exports: `ShippedAgentPolicy`, `DefaultTokenPaths`, `StateDirUnder`, `ConfigDirUnder` | `go vet` compiled the changed packages and `cmd/lym`, tests included, with no dangling reference or unused import. | correct |

**Findings**

None.

I ran no tests. The result rests on reading the code and on `go vet`.

**Tool calls**

1. `go vet` on the 13 changed packages that still exist and `cmd/lym`: my context held no compile result for the tree.
2. `internal/sandboxhub/runner.go` and the broker's calls into `sandboxhub`: the manifest lacked the runner, which decides what happens when the prime does not resolve.
3. `hubforge.SeedBoltConfig` and `fabricengine.WriteShortname`: needed to check that the fixture commit is not empty once the tenting write is gone.

I created no throwaway repository.
