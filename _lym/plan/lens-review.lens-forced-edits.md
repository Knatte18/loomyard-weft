```yaml
lens: forced-edits
outcome: reported
```

forced-edits lens: what each card's change forces outside its named members.

**Findings**

1. **MEDIUM, Card 7: a use of the moved constant is not listed.**
   Card 7 turns `farmserve`'s `updateProbeBound` into `farmwire.UpdateProbeBound`. Its only use, `internal/farmserve/update.go:432` (`context.WithTimeout(u.ctx, updateProbeBound)`), sits in `internal/farmserve#updater.probe`, which no card lists. If the card deletes the constant, the build breaks there. The gate's `caller-uncovered` check would not catch it, because the card lists the constant under Edit with no delete or re-sign.
   Fix: add `internal/farmserve#updater.probe` under Edit, or state that `updateProbeBound` stays as `= farmwire.UpdateProbeBound`.

2. **LOW, Card 6: help text that the probe verb makes false is not listed.**
   - `internal/quarrycli/cli.go` `Command`'s `Long` says quarry answers "four read-only repository queries … glyphs, resolve, toc and expand" and that "Every answer is quarry's own rendering, emitted verbatim". The probe adds a fifth verb that answers with an `output.Ok` envelope.
   - The file header `cli.go:1` names the four verbs.
   - `internal/quarrycli/cli_test.go:1` says "Command()'s exact child set", and the comment on `TestCommand_ExactChildSet` says "exactly the four verbs".

   Card 6 lists `Command` and the test, but its Intent does not mention rewriting these texts, so they stay stale.

3. **LOW, Card 1: the background file is not updated for the new directories.**
   `pattern/PATTERN-lym-files.md`'s "Machine-wide state" section lists every directory under the per-user state directory, each by its `lymdirs` name: hubs, Claude registry, host wait, reed launch and identity, broker runs, git shim, autorun approval, lym-host and tenter-git. Card 1 adds `ReleaseDirName` and `ReleasePinDirName` there, and the key file in the credential directory. No card adds bullets for them. Card 4 edits that file only for the fslink paragraph.

4. **LOW, Card 10: the new hub event kind has no stated importance or actor.**
   Card 10 creates `hubevents#KindReleaseRefused` but does not place it in `internal/hubevents/importance.go:16` `importantKinds` or in `routineKinds`, and does not name the draft's Actor. So whether a refused release reaches the operator's digest depends on an actor the card leaves open. D6 has the event explain a down farm. The card should state the kind's importance or the actor.

5. **LOW, Card 12: two file-level comments are not covered.**
   - The package doc moves from `tools/deploy/main.go` (lines 1–21) to the new `doc.go`. Card 12 lists only `tools/deploy#run` under Edit. No member glyph spans `main.go`'s package comment, and the Intent says "takes the package doc from main.go", so the removal from `main.go` has no target.
   - On Card 5, the same gap: `internal/machinecli/cli.go:1`'s header says the group has "its `name`, `start` and `setup` verbs", and the `release` group falsifies it.

6. **LOW, Cards 10 and 12: `docs/overview.md` misses the new verbs.**
   `docs/overview.md:1269-1281` describes `lym gate farm pair`, `start` and `listen` one by one. No card adds `lym gate farm replace-listener`, the signed-deploy release route, or the farm listener's release install. A Review criterion asks that the deploy's own doc no longer claim to be the only install route, and `docs/overview.md` is the other place that describes the farm verbs.

Tool calls made:
1. Grep for `greetAs` callers, the `TestDecodePairing` file, package clauses, `farmCmd`, `RecordEvents` and `updateProbeBound` counts: needed the callers and glyph packages.
2. Grep for `updateProbeBound` uses and hub event kind tables: needed the constant's use site and any kind registration.
3. Grep `hubevents` importance and `shuttleengine` `tentGuards`: needed the kind classification and the tent guard over the user state directory.
4. Grep docs and code for the "four verbs" wording and the deploy "only route" wording: needed the prose the new verbs make false.
5. Read `farmCmd` and grep for other mirror references: needed the farm group's verb list and other `mirrorFiles` users.
6. Grep `farmcore` test package clauses and the farm verbs in `docs/overview.md`: needed to check the `farmcore_test` handle and the overview's farm verb list.
