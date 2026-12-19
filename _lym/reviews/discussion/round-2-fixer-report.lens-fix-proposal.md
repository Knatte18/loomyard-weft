```yaml
lens: fix-proposal
outcome: reported
```

I challenged the reviewer's proposals that the fixer carried out (R2F1–R2F4). Three findings.

1. **MEDIUM** — D2, the new generation pin bullet: "the tier0 test of `adoptPaneGenerationLocked` taken from `internal/reedengine/generation_test.go` … today these answers reach the absent and unidentifiable verdicts".
   - The proposal makes this a pin for the extraction's calls, but it conflicts with two other parts of the artifact:
     - D2 still says "Each extraction's calls are pinned by a tier0 test of D5's per-verb-family set".
     - D5 says the per-verb-family test asserts the calls "of every verb whose decision D2 extracts".
   - The named test is neither of these, and it asserts no tmux calls. In `generation_test.go`, a grep finds no call assertion (no `calls` or `wantCalls`) in or near `TestAdoptPaneGenerationLocked_RefusesAnUnprobeableRecordedSession` at :163. The deleted Open risks said the same: "`generation_test.go` asserts no tmux calls today".
   - So that test cannot "pass unchanged" as a sequence pin. It would first need call assertions, or D2 must say that the per-verb-family test takes it in.

2. **MEDIUM** — D6 Recovery, the extended orphan bullet: "whose refused resume leaves no second session, whose down names the session it abandons without killing it, and whose named remedy clears the refusal, each a step of that subtest".
   - The subtest now runs `down` and `kill-session`, and it asserts the whole session set of the socket. In `smoke_staterecovery_test.go`, the resume-refusal step checks `len(names) != 1 || names[0] != originalSession`.
   - D4 says such a subtest "takes its own hub and key" and must not share a server. Today's test gets both from `hubforge.CopyHub` and `tmuxkit.KillOnCleanup`.
   - The proposal names no own hub and key (D4) for this subtest, unlike the matching CLI lifecycle addition, which says "on a hub of its own (D4)". A plan writer could put it on the shared Recovery server, and the single-session assertion would then fail.

3. **LOW** — D4, the new sites sentence: "`-g destroy-unattached` and `-s exit-unattached` in `internal/reedengine/tmuxconf.go`".
   - The sentence before it, which lists the boot writes, never names `destroy-unattached`. So the sites list cites a write the list leaves out.
   - The status-format, bar and bindings `-g` options and the `-s` claim get no site.
   - Per `tmuxconf.go:75-91` (`bootGuardArgv`), the claim is also in `tmuxconf.go`, and the `destroy-unattached` write is reed's own.

The tmuxrec rationale claim holds. Every recording under `internal/testkit/tmuxrec/testdata` holds `rename-window` (2 each), `list-windows` (6–9), `status-format` (4) and a window-size pin (1).

No throwaway repositories were created.

Tool calls:
- Listed the tmuxrec testdata and counted `rename-window` and `list-windows` per recording, to check the new rationale claim; my context lacked the recordings.
- Read `smoke_staterecovery_test.go:197-340`, to check what the folded orphan steps assert and how they set up; my context held only the grep line numbers.
- Read `tmuxconf.go:70-92`, to check the sites the D4 proposal cites; my context held only the grep hits.
- Counted `status-format` and window-size calls per recording, and grepped `generation_test.go` for call assertions, to check the rationale claim and the generation pin's premise.
