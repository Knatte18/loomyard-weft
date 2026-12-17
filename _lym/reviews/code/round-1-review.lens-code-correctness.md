```yaml
lens: code-correctness
outcome: reported
```

Code-correctness lens: I traced every function and branch the diff adds or changes with concrete inputs. One finding (LOW) and one NIT.

**Per function or branch, the case I ran and the result**

- **`hubregistry.SharedShortnameRefusal`**, `hubregistry.go:52`
  - Case: shortname `aa`, paths `[/a-LYMHUB, /b-LYMHUB]`.
  - Output: `hubs need distinct shortnames, but 2 hubs … read the shortname "aa": /a-LYMHUB, /b-LYMHUB; way forward: …`.
  - Every caller passes it only when there are at least two paths (the `Lookup` default case, `len(named) > 1` in peercli, the creelfake default case), so empty or single-path input never reaches it.
  - Correct.
- **`hubregistry.Records.Lookup`, default case**, `hubregistry.go:153`
  - Case: two live entries for `aa`.
  - The paths are sorted, the result is wrapped as `unresolvedError`, and `errors.Is(err, ErrUnresolved)` holds.
  - Correct.
- **`creelfake.Hubs.Lookup`, default case**, `testkit/creelfake/hubs.go:147`
  - Case: shortname added twice.
  - Returns `NewHubUnresolved` with the shared text.
  - Correct.
- **`peercli.hubToLink`, `len(named) > 1`**, `link.go:177-180`
  - Case: two live hubs named `x`.
  - `Prime` is never nil there, because `liveHubs` leaves out hubs whose prime does not read.
  - Output: `no hub is linked, since hubs need distinct shortnames, but 2 hubs … "x": /h1, /h2; way forward: …`. It reads correctly.
  - Correct.
- **`sandboxhub.Judge`, `HubPathErr` matching `ErrUnresolved`**, `judge.go:93`
  - Shared case: target `sb` with two live hubs. `recordedHub` wraps the `Lookup` error with `%w`, so the match holds, and the refusal carries the shared way forward once. Correct.
  - Zero case: target `sb` is listed in the caller's sandbox list, but no live hub has that shortname (its daemon never ran, or its directory is gone). The way forward is now only `run lym creel inbox in that hub once`. That is a step in the target hub, which a sandbox run session can't take, and the text doesn't name who takes it. The judge's own step, `name a hub this machine records under that shortname`, is dropped. Finding F1.
- **`sandboxhub.Judge`, `HubPathErr` not matching `ErrUnresolved`**, `judge.go:96`
  - Case: the Bolt record of the recorded hub reads another shortname (`ReadFacts`, `judge.go:307`).
  - It still appends the old way forward.
  - Correct, and unchanged.
- **`sandboxhub.judgeCaller`, `ErrUnresolved` branch**, `judge.go:153`
  - Case: the caller's own hub `ly` is shared. `recordedSandboxes` goes through `recordedHub` and `Lookup`, and returns `ErrUnresolved` wrapped. The shared way forward names both paths. Correct.
  - Case: the caller's own hub is unrecorded. The way forward `run lym creel inbox in that hub once` refers to the caller's own hub, which fits. Correct.
  - Case: a config load error. It does not match, so it falls through to the old branch. Correct.
- **`sandboxhub.RunMayWrite`, clone branch**, `sandboxhub.go:54-60`
  - Premise check: `target` is read from `hubPath`'s Bolt record (an empty target makes `Permits` return false). `recorded` is the single live hub reading `target`. If `hubPath` were a live entry, `Lookup` would have answered `ErrUnresolved`. So `hubPath` is an unrecorded or stale second hub that reads the same shortname, and "two hubs … read the shortname" is true.
  - Both paths come through `lymcwd`, which calls `EvalSymlinks` (`lymcwd.go:219`, `237`), so a symlink alias doesn't make a false "two hubs".
  - Alternative 1: write the recorded hub. Works.
  - Alternative 2: the operator deletes the recorded hub, then the next `Live` drops it because its Bolt record no longer reads; `lym creel inbox` in `hubPath` starts recording through the daemon's `recordHub`, and after that `Lookup` answers `hubPath`.
  - Correct, apart from a NIT below on where `lym creel inbox` runs.
- **`TestRunMayWrite` assertion**, `sandboxhub_test.go`
  - `(err == nil) != (tt.wantErr == "")` combined with `Contains` rejects both a missing error and a wrong text.
  - Correct.
- **`slackengine.channelKeeper.adopt`, hub-holder case**, `keeper.go:215-220`
  - Only the text changed; the arguments are unchanged.
  - Correct.
- **`hubview.Server.lookupHub`, `len(named) > 1`**, `pages.go:179-183`
  - Only the text changed, and `otherHubLinks` is unchanged.
  - Correct.

**Findings**

- **F1: LOW, design, `internal/sandboxhub/judge.go:93`**
  - The new pass-through also catches the zero-hub `ErrUnresolved`, not just the shared one.
  - A run session refused because its listed sandbox has no live record is now told only to `run lym creel inbox in that hub once`. That step belongs in the target hub: the session can't take it, and the text doesn't name who does.
  - The judge's previous, valid step for that case (`name a hub this machine records under that shortname`) is lost.
  - The goal asks to change only the shared-shortname case.
  - Evidence:
    - `judge.go:92-94`: the comment and the branch cover "no hub or several hubs".
    - `hubregistry.go:151`: the zero-case text.
    - `judge.go:302`: `recordedHub(target)` feeds `HubPathErr`.

- **F2: NIT, design, `internal/sandboxhub/sandboxhub.go:57`**
  - The text says to run `lym creel inbox in <hubPath>` with the hub container path. `lym` resolves its cwd from a worktree's anchor, so running it in the container itself likely fails; "in a worktree of that hub" is what's meant.
  - The existing zero-case text in `hubregistry.go:151` uses the same "in that hub" wording.
  - Evidence: `sandboxhub.go:57`; the PATTERN-cwd-resolution entry (resolution only from a worktree's `.lym-anchor`).
  - I did not confirm that a run from the container fails.

**Tool calls**

1. grep of `internal/lymcwd/lymcwd.go` for `EvalSymlinks`, and of `internal/creelcli` for the `inbox` wiring and `own.HubPath`. I needed to know whether a symlink alias could make `RunMayWrite`'s "two hubs" premise false, and how `lym creel inbox` records a hub; neither was in my context.

I created no throwaway repositories.
