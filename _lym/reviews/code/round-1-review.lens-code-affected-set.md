```yaml
lens: code-affected-set
outcome: reported
```

**Lens code-affected-set**: what the diff's changes force outside the lines it touches. I found two LOW consistency findings and no other gap.

**Per change: the affected set and whether it is covered**

1. **`HostGitStartRefusal` replaces `fmt.Errorf("%w: %w", HostGitRefusal(..), err)` at `checkHostGitStartUnder` and `asRefusal`.**
   - Every call site of `asRefusal` now gets the new text: `hostgit.go:148`, `:302`, `:408`, `:490`, `:563`, `:612`, `hostgitrequest.go:164`, `:250`, `:254`, `:498`, `hostmerge.go:415`, `:426`, `hostrecords.go:150`, `:154`, `:168`, `:171`, `:178` and `merge.go:281`. Covered.
   - `CheckHostGit` gives the new text to `shuttleengine/tenterreach.go:182` (`checkHostGit`, launch and revival) and to the `gitshimstart.go` shim check. Covered in code.
   - `errors.Is(err, tenting.ErrRefused)` still matches. The cause is still wrapped with `%w`, and `HostGitRefusal` exports no sentinel that callers compare. Covered.
   - Tests:
     - `shuttleengine/tenter_test.go:142` asserts the text for a missing policy, which that path keeps. Covered.
     - `broadhostgit_linux_test.go:127-135` asserts the policy refusal before the approval, which it keeps. Covered.
   - Docs:
     - `docs/overview.md` is updated. Covered.
     - `fabricengine/doc.go` and the `CheckHostGit` doc are updated. Covered.
     - `pattern/PATTERN-tent-git-writes.md` gets a new bullet for operations, but its launch and revival rule at :143-145 does not mention the new refusal. **Finding 2.**
     - `shuttleengine/doc.go:79`, `tenter.go:6`, `:343`, `:677`, `:753`, `gitshimstart.go:71` and `tenterreach.go:161-164` describe only the refusal for a missing or unapproved policy. They are still true but incomplete; they are folded into Finding 2.
2. **`runCheck` now goes through `StartThroughReplacement`.**
   - It reaches `Check`, `CheckLine` and `CheckSockets`, and through them `shuttleengine` `checkStart`, `tenterreach.go:246` and `gatecli/redfirstcheckout.go:241`. Covered in code.
   - The doc comments of `Check` (`tenting.go:708`), `CheckLine` (`:771`), `CheckSockets` (`sockets.go:61`) and `runCheck` (`:796`) still say the function starts tenter under c once. **Finding 1.**
3. **`Runner.startOnce` is split into `startOnce` and `startShell`, with the retry added.**
   - The Runner's callers are `newRunner` and `addInOwnStart`. The `runner.go` header describes the shell started once per wrapper start, which still holds. Covered.
4. **The research outcome changes in the `area-trial-sandboxes-round-3.md` preamble and in `README.md` line 400.** They agree with each other, as the research-preamble rule requires. Covered.
5. **Repository rules, commit messages and departures.**
   - The only commit, `febba343b`, carries a `Root-Cause:` trailer. It has no `Pattern-Departure:` or `Loosened-Check:` trailer, and none is needed: the test diff only adds.
   - The directive declares no PATTERN changes, so nothing needs to land in `PATTERN.md`.
   - The diff changes no stencil.
   - `gitexec` already imports `tenting` (`runner.go:25`), so no new import edge appears.

**Findings**

- **Finding 1. LOW, `consistency`. `internal/tenting/tenting.go:796` (also `:708`, `:771`, `sockets.go:61`).**
  - Summary: `runCheck`, `Check`, `CheckLine` and `CheckSockets` still say they start tenter under c once, but `runCheck` now starts it up to `replacedBinaryStarts` times. `runCheck`'s own doc contradicts itself: its first line says once, its last line says the start is made again.
  - Evidence: `tenting.go:796` and `:802`, `tenting.go:708`, `tenting.go:771`, `sockets.go:61`, and `missinglayer.go:17`.
  - Fix: drop "once" from these docs, or state that a start refused because its binary was replaced is made again.
- **Finding 2. LOW, `consistency`. `pattern/PATTERN-tent-git-writes.md:143`.**
  - Summary: the launch and revival rule still names only a policy that is missing or not approved. Through `CheckHostGit`, a launch or revival is now also refused with the new text for a layer missing since the approval. `docs/overview.md:872` was updated for this; the pattern background was not.
  - The same gap sits in the comments at `shuttleengine/doc.go:79`, `tenterreach.go:161-164`, `tenter.go:6`, `:343`, `:677`, `:753` and `gitshimstart.go:71`.
  - Evidence: `pattern/PATTERN-tent-git-writes.md:143-145`, `tenterreach.go:182`, and `docs/overview.md` diff line 872.

Outside my lens: the session's own check start in `shuttleengine/tenter.go:210` (`refusedStart`) still gives a missing-layer refusal the approval as its way forward. That refusal is under the agent policy, not host git, so I left it to scope.

**Tool calls**
1. Grepped `shuttleengine` for its uses of `CheckHostGit`, `ErrRefused` and the "missing or not approved" text, plus the comments saying tenter starts once. The manifest did not cover the launch callers' docs.
2. Read `shuttleengine/tenter.go:180-245` (`checkStart`) and grepped the tests and docs that assert the old text. They were not in context.
3. Read `pattern/PATTERN-tent-git-writes.md:138-150` and the `runner.go` header. Only the diff's hunk of the pattern file was in context.

I created no throwaway repository.
