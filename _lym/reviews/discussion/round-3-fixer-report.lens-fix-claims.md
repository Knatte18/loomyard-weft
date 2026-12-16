```yaml
lens: fix-claims
outcome: reported
```

The fix-claims lens checked every claim the fix added about the code, in `decision-record.md` (Scope, D2, D3, D5, D6, D7, D8, D12 and the D3 criterion) and in `support-log.md` (Round 3 line, "Facts read for the operator-only step", Q13, the new rejected alternative).

These claims hold at HEAD:
- `stopclass.Settle` stamps `operator` for `ClassOperatorStep` at `halts` and `full` (`internal/stopclass/stopclass.go:184`, the operator-always row at `:160`).
- A pause hold keeps its reason, and only a resume naming the slug lifts it (`lym tender pause --help`).
- The run relay holds a `settle: operator` halt today, through the hold seam in `internal/autonomyengine/held.go` and `module.go:63-66`.
- Under `pause.Covered`, the knock-off watch reads no stall and chases none, and the nudge is only carried over (`internal/dobbyengine/knockoff.go:376`, `:447`).
- The run notices return nothing under cover (`internal/dobbyengine/runnotice.go:322`).
- `KnockOffPrefix` opens the knock-off posts of both lym and an orch (`internal/slackengine/knockoffmention.go:31-33`; `contracts/orchrole/orch-role.md:210` gives the orch's `[operator] knock-off <slug>:`).
- The `user` label and the rule that closing the note done ends the wait match `internal/boardengine/userstep.go` and `dependency.go:90`.

Findings:

1. **MEDIUM** — D3, the new bullet: "Today `classOf` gives that class only to an awaiting stop that awaits the operator, so a tenter refusal reaches the orch as another class." The support log says the same: "so nothing detects a run waiting on an approval today."
   - Summary: the claim leaves out that the orch classes `operator-step` stops itself. So a tenter refusal can already reach the operator through an orch-classified knock-off; detection is not absent.
   - Evidence: the comment on `ClassOperatorStep` at `internal/stopclass/stopclass.go:43-45` reads "The orch classifies it, with one exception that the driver classes itself." Also `contracts/orchrole/orch-role.md:207-210` ("Relay a knock-off you classify yourself … opens `[operator] knock-off <slug>:`").
   - What the gap is: only the driver's `classOf` has no tenter case. The sentence should be narrowed to say that.

2. **LOW** — D3's opening and the D3 criterion: a run "whose launch tenter refuses" is said to halt the run with a class.
   - Summary: D3 states this as fact. The support log itself marks unverified how a failed launch surfaces as a stop, and the shuttle doc says only that "no session starts".
   - Evidence: `internal/shuttleengine/doc.go:75` ("A start tenter refuses fails the launch with `lym tenter approve` as the operator's way forward, and no session starts.").
   - What the gap is: nothing shows the failed launch becomes a halt that `classOf` sees. The D3 bullet should say this is to be confirmed, or name it as a requirement on the stop path.

Tool calls beyond my context:
- Read `stopclass.Settle`, `lymClassOf` and `runnotice.go:310-330`, to check the Settle verdict for `operator-step` and the run notices' pause cover, which my context lacked.
- Grepped the nudge handling in `knockoff.go` and the orch's classification lines in `contracts/orchrole`, to check that the nudge is suppressed under cover and who classes operator steps.

I created no throwaway repositories.
