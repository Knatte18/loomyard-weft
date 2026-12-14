```yaml
lens: forced-edits
outcome: reported
```

Lens: forced-edits, on the hub-view-frame plan (overview and cards 1–8).

**Findings**

1. **LOW, card 5 / PATTERN-lym-files: the new state-dir name gets no bullet in the pattern background.**
   - Card 5 creates `plan:internal/lymdirs#HubViewDirName`, a new directory under the per-user lym state directory.
   - `pattern/PATTERN-lym-files.md:80-115` ("Machine-wide state") lists each directory there, one bullet each: `HubsDirName`, `ClaudeRegistryDirName`, `HostWaitDirName`, the reed and broker directories and so on.
   - No card adds a bullet for the hub view's directory. Card 5 extends only `internal/lymdirs/doc.go`.

2. **LOW, card 1 / hubgeom `doc.go`: the doc goes under `Extends` although the move falsifies one of its lines.**
   - `internal/hubgeom/doc.go` says "The tellers do I/O only for Board and run state that no Location carries, and spawn nothing."
   - `PrimeOfHub` reads the hub directory and resolves worktrees through `fabricengine.PrimeName`. That is I/O outside board and run state.
   - So `doc.go` belongs under `**Edit:**`, with the line saying `PrimeOfHub` is a resolver, not a teller, or naming its I/O. Only adding a line leaves the claim wrong.
   - Card 1 also says `hubgeom` already imports `fabriclayout`. The pre-read confirmed only `lymcwd` and `fabricengine`. This needs no edit, but the claim is unverified.

3. **LOW, card 7 / PATTERN-cli-cobra: the new deviation line covers only part of the set.**
   - Card 7 adds "`viewcli` uses `internal/hubview`, with no `viewengine`".
   - Under cards 6 and 7, `viewcli` also calls `hubgeom`, `hubregistry`, `fabricengine`, `fabriclayout`, `boardengine`, `standalonestate`, `selfexec`, `proc` and `logger`.
   - The deviation lines at `pattern/PATTERN-cli-cobra.md:74-78` name every package such a CLI calls. The `machinecli` line is one example.

4. **LOW, cards 4 and 5 / `Uses`: `internal/boardserve#Run` is the wrong reference.**
   - Card 4 cites boardserve only as the model for its request checks, which live in `internal/boardserve/server.go` (`Server.ServeHTTP`, `contentSecurityPolicy`), not in `Run`.
   - Neither card reads `boardserve#Run`; it is only a model. Listing it adds a false dependency edge.
   - Card 5 copies `hardenFile` from boardserve, which lives in `internal/boardserve/state.go`, `owneronly_other.go` and `owneronly_windows.go`. Card 5 names none of these.

5. **LOW, card 5 / Create targets: the owner-only helpers it adds are not declared.**
   - Card 5's Intent adds "a Linux and a Windows helper of the package's own" that make files owner-only. boardserve's counterparts are `owneronly_other.go` and `owneronly_windows.go`.
   - No `**Create:**` handle declares the helper, so the plan gate cannot see the new files or symbol.
   - The rule is that every new member a card creates is declared as a `plan:` handle.

6. **LOW, D4 / `docs/design/gui/spec.md`: the design spec goes stale.**
   - `docs/design/gui/spec.md:29-31` gives layout URLs as `/l/now` and `/l/cost`. D4 replaces them with `/h/<shortname>/l/<layout>`.
   - Its Panel sizes table (lines 220-234) has no `hubs` panel. Card 3 gives that panel a smallest size of 3×2.
   - No card updates the spec. Card 7's `docs/hub-view.md` becomes the second, divergent statement of the URL scheme.

7. **LOW, PATTERN-research-preamble: the study this task acts on keeps its old preamble.**
   - `docs/research/gui-contents-research.md` is the study behind the hub view. `docs/design/gui/spec.md:7` builds on it, and its line 1 is "What an interactive hub view should hold".
   - PATTERN-research-preamble says a change that acts on a study updates its preamble and its index entry in `docs/research/README.md`. That rule is test-marked.
   - No card lists either file.

8. **LOW, D17 / card 8: the new glossary line makes "board viewer" a forbidden word that existing text uses.**
   - Card 8's line makes "board viewer" a "Never:" word.
   - Existing operator-facing text uses it for the board server: `internal/boardcli/serveopen.go:50`, in the refusal "the board viewer and its server are the operator's tools".
   - The glossary tells agents to flag a ruled-out word, and the card changes neither that text nor the line.
   - I did not check whether any scan reads the glossary's "Never:" words.

9. **LOW, card 7 / `cmd/lym/main_test.go`: no row pins how the root marks the new verbs.**
   - `cmd/lym#TestRunCommand_MarksOnlyARunsOwnVerbs` (`cmd/lym/main_test.go:202-232`) pins which root commands the root marks as a run's own process, which a pause holds.
   - Operator verbs such as `board get`, `machine name` and `reed attach` have rows reading false.
   - No card adds `view open` or `view serve`. A pause holding `lym view serve` would show only in production.
   - I did not read `runCommand` itself, so it is unconfirmed whether the root's default would mark them.

**Calls made**
- Read `internal/configreg/keynames_enforcement_test.go` (head and `buildKeyNameIndex`): the pre-read gave the rule but not how list-valued template keys are indexed.
- Read lines 100-160 of the same file and grepped production literals for `layouts`: to see whether a bare `layouts` would be flagged. It is not, since a one-word name counts only as "`layouts` key".
- Grepped `machinecli/doc.go`, `boardcli/opener_linux.go`, tests reading docs, lymdirs usages and `jsonhelp`/`main_test` rows: to check the spawn-logging, doc and root-command lists the pre-read did not cover.
- Read lines 200-240 of `cmd/lym/main_test.go` plus a `runCommand` grep, and the overview's Other docs section: to find the run-verb marking test and the docs index.
- Read lines 200-240 of `cmd/lym/main_test.go`: the run-verb rows that a new root subtree might need.
- No sixth call. The `runCommand` source and a glossary never-word scan stay unread.
