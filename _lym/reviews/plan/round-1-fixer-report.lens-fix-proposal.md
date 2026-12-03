```yaml
lens: fix-proposal
outcome: reported
```

Lens: fix-proposal — test whether the reviewer's proposals the fixer applied as written still hold up.

**One finding (MEDIUM, card 22, from F4).** It concerns the sentence "`configengine.Dirs` gains an opener seam, nil meaning `os.Open`, through which configengine opens every layer file".
- **Summary:** adding a func field to `configengine.Dirs` makes the struct non-comparable. Any existing `==` or `!=` on a `Dirs` value then stops compiling, and the card names neither these sites nor their change.
- **Evidence:** two test sites compare values named after dirs with `!=`. One is `internal/shuttlecli/cli_test.go:1278` (`gotDirs != wantDirs`), the other `internal/fabriccore/failedpush_test.go:205` (`dirs != tt.wantDirs`). I did not check whether either value is a `configengine.Dirs`; my last tool call ran out first. If either is, card 22 needs those tests under **Edit:**. The other choice is to hold the opener outside `Dirs`, for example in a field on a pointer. The seam tests listed under **Uses:** do not cover this.

**Proposals I challenged and found sound:**
- **F15 (drop the relay's `RootCheck` exemption):** I tested whether the relay, once it no longer counts as exempt, gets the `GuardPath` guard installed in `lymcwd.resolveCore` and is then refused at its own hub reads. It is not. `runRelay` locates the prime with `lymcwd.NamedWorktree` (`internal/lymcwd/lymcwd.go:101-112`), which never reaches `resolveCore`, and its cwd `/` resolves no hub.
- **F7 (the "worker retries" claim):** it holds. A refused spawn sets `spawnFailed` and returns `codeConnectFailed` (`internal/creelengine/outbound.go:370-371`). `countHubStart` runs only on a successful spawn, so the refusal never trips the start cap.
- **F8 (`claudeengine` asks `Records.IsAreaHub`):** this adds no import cycle. `hubregistry` already imports `areaengine`, and `areaengine`'s deps include no `shuttleengine` or `claudeengine`.
- **F3 (`orchengine.WithPresence` dials the verb):** this adds no cycle either. `areaengine`'s deps do not include `orchengine`.

I created no throwaway repositories.

Tool calls:
1. `go list -deps` of `areaengine` and `hubregistry`, a grep of `runRelay`, and a grep of `outbound.go`. I needed the import graph and the code paths behind the F3, F7, F8 and F15 proposals.
2. `outbound.go:362-385` and `runRelay`'s lymcwd use. I needed how a failed spawn is handled and how the relay finds its prime.
3. A grep for `NamedWorktree`'s body. I needed to know whether it reaches `resolveCore`.
4. `lymcwd.go:101-113`. The grep did not show the body.
5. `NamedWorktree` read in full. This confirmed it calls no resolver.
6. A grep for `Dirs` value comparisons. I needed to know whether F4's new func field breaks an existing comparison.
