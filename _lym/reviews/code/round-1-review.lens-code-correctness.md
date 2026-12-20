```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens on the viewcli fold diff.

**List: each function or branch, the case I ran, and whether it is correct**

- **`TestViewHalts_HeaderSwitchesAndInboxActionsAct`, the `t.Failed()` guard** (`actions_linux_integration_test.go:159-163`)
  - Ran a header step that fails through `t.Errorf`, for example a missing inbox count of 1 at `header_linux_integration_test.go:139-141`. `checkHeaderSwitches` returns, `t.Failed()` is true, and the inbox steps do not run. Correct.
  - Ran a header step that fails through `t.Fatal`. The goroutine exits inside the helper and the inbox steps never start. Correct.
  - Ran a header pass with no failure. The flow goes on to `checkInboxActions`. Correct.
- **`checkHeaderSwitches`, the state it hands on** (`header_linux_integration_test.go:50-267`)
  - Level: it goes from halts to full and then back to halts under the held lock. Line 264 asserts halts after the re-exec, so the inbox's "Halts others settle" split (`actions:216`) sees the same level `seedHaltedRun` set. Correct.
  - Tenting on an enforcing kernel: the loop writes true and then false (`:160-189`). The held-lock write of true then fails, because `shuttleFile` is chmod 0 (`:226`) and line 233 asserts a refusal. The file is left at false. The explicit chmod to `0o644` (`:230`) and both `permkit` cleanups restore the mode. Their LIFO order sets 0 and then the original 0644, which is correct.
  - Tenting on a kernel without tenter's grants: both writes are refused with 422 and the file is untouched. Correct.
  - Board lock: `release()` is called on both paths (`:227`, `:262`) and is idempotent against its cleanup (`:86-96`). The inbox steps' children therefore do not wait on the lock. Correct.
  - Outcomes: the header's tenting refusal lands in the header server's own state home (`:100`). The inbox server uses a fresh state home (`actions:192`), so `outcomes()` returning 0 (`actions:238`) and `len(got) == 1` (`actions:245`) still test only what the inbox posts did. Correct.
  - Inbox count of 1 (`:139`): the header steps run before `checkInboxActions` records the two parent asks (`actions:180-190`). The asks therefore cannot raise the count. Correct.
  - Header server lifetime: the server keeps running until test cleanup, alongside the inbox server. It is idle (no write in flight after `sameServer`), its state home and port are its own, and it is handed the same hub only for reads. I found no interfering effect.
- **`checkInboxActions`** (`actions:171-271`): the flow is unchanged apart from the shortname `halts`. Every route (`/h/halts/p/inbox`, `/a/answer`, `/a/decision`, `/a/resume`) matches the shortname written at `actions:153`. Correct.
- **`checkHeaderSwitches` routes**: `/h/halts/header`, `/autonomy`, `/a/tenting`, `/end` and `/l/now` all match the same shortname. Correct.
- **`seedRun` with `SkipPush: true`** (`hubs_test.go:272`)
  - In `AddPairWith` (`hub.go`), the push becomes a no-op. The only other effect of `SkipPush` in Add is `warpDefaultBranch`, which matters only under `AdoptLocal` (`add.go:487`). `seedRun` does not set it, so the pair it builds is unchanged.
  - The view's origin reads (`runs.go:83`, `:106`) are gated on `inputs.OwnedElsewhere`. Every seeded run apart from `TestListHubs`'s `owned-run` is local, so no assertion depended on the push.
  - For `owned-run`, `TestListHubs:94-99` commits, runs `CoalescePushBothAt` with zero options and fetches. The first push of both branches therefore happens there, and the "pushed " assertion (`hubs_test.go:206`) needs a non-zero `PushedAt`, which that push supplies. Correct, and the summary reports the package's tests passing.
  - Error path: an Add failure is still fatal through `tb.Fatalf` in `AddPairWith`. Correct.

**Findings:** none. Every changed function and branch I ran gave the right result, reported its errors and left a consistent state.

Tool calls:
1. Grepped `internal/viewcli/header.go` for the autonomy write, to confirm that the level switch runs only a config-setting child (`hubgeom.SetAutonomy`) and starts nothing that acts on the halted runs. The manifest had not read `header.go`.

No throwaway repository was created.
