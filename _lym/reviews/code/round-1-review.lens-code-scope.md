```yaml
lens: code-scope
outcome: reported
```

code-scope lens: trace each change in the diff to the decision record's goal points, and each goal point to the changes that build it.

**Per change**
- C1, `contracts/orchrole/role-autonomy.md` Releasing notes (lines 244–247): the released line is reported in the pane, never opens with `[operator]` and never goes to Slack. Traces to G2 and G3.
- C2, `contracts/orchrole/role-autonomy.md` Reaching Slack (lines 308–313): names the four action lines as the only ones posted to `<shortname>:SLACK`, and keeps every other status line in the pane. Traces to G1, G2 and G3.
- C3, `contracts/orchrole/role-triage.md` full-stamped release step (lines 33–34): the same pane-only released line. Traces to G2 and G3 (the full-stamped triage steps).
- C4, `contracts/orchrole/role-slack.md` (lines 22–23): under `halts` or `full`, a status line is not meant for the operator. Traces to G2 and G3 ("any stencil or doc"). It is also forced, because line 21's "open every reply meant for the operator with `[operator]`" would otherwise still read as covering a released line.
- C5, `internal/creelengine/slackpost.go` removes `ReleasedPhrase` from the constants and `slackKindPhrases`, and `slackpost_test.go` drops its "Released" row. Traces to G1 ("Slack gets … nothing else"), so this is forced. The kind-phrase list names the lines that reach the Slack relay, and `operatorWaits` in `internal/reportengine/digest.go:21` already leaves released out.

**Per decision (goal points of the board entry; the record has no `Added after Discussion` entries)**
- G1, Slack gets a knock-off, a held run, a split ready and a merge ready, and nothing else: C2 and C5.
- G2, the released line and any other status line stay pane-only, never open with `[operator]`, never go to `<shortname>:SLACK`: C1, C2, C3 and C4.
- G3, change the autonomy and triage texts (Releasing notes, Reaching Slack, full-stamped triage) and any stencil or doc that tells the orch to post a released line, keeping the relay's `[operator]` filter: C1, C2, C3 and C4.
  - A repo-wide grep finds no other text telling the orch to post `[operator] released`.
  - The filter is kept: Reaching Slack still says "so the hook's filter on turn replies never loses one", and `docs/overview.md:1059` and `:2261` are unchanged and still true.
- G4, remove the matching section of heddle `orch-rules` once this lands: built by no change, correctly. `orch-rules` is a heddle entry in the hub's records, which `lym orch rules` writes (`internal/orchcli/rules.go:22`). It is not a file in this repository, and the decision schedules it for after landing. The diff makes no change for it, in or out of scope.

**Findings:** none. Every change traces to a goal point or is forced by one. Every goal point this repository can carry is built.

**Tool calls**
- One repo-wide grep (all file types) for `[operator] released` / `released <slug>`, plus a read of `internal/orchcli/rules.go` and a listing of `internal/heddleengine`. The manifest's grep covered only some extensions and directories, and did not show whether `orch-rules` content ships in this repository.

I created no throwaway repositories.
