```yaml
lens: fix-code-correctness
outcome: reported
```

Task: checked the correctness of the code the fix changed.

**Findings**

1. **MEDIUM**: `internal/sheddriver/drive.go` `arbitrate`, `strings.Cut(err.Error(), "; way forward:")`. It drops everything after the first way forward, including a second failure appended behind it.
   - **Evidence:** `internal/shedarbiter/call.go:325` builds `arbiter: start the arbiter agent: <err>; way forward: …`. Line 331 wraps that as `%w; stopping the arbiter strand <guid> also failed: <stopErr>`.
   - **Concrete case:** the start fails and stopping the strand also fails. The parent's question reads only "start the arbiter agent: <err>" and never says a strand may still be running. The full text survives only in the stop report's rules.
   - **Why it matters:** the review rejected "arbiter question while an untracked arbiter may still run" precisely because "the embedded error already names that stopping the strand failed". The change breaks that premise.
   - **Test gap:** the `TestGoDriver_Settle` row has the way forward only at the very end of the error, so it does not catch this.
   - **Fix:** remove only the way-forward clause and keep what follows it. Trimming the `HandBackWayForward` text itself would do that.

2. **MEDIUM**: `bouncer-fragment-decide-operator.md` and the new `decideVerbs` "none" line. A marked round's brief now forbids any circling verb unconditionally, but that same brief can still reach the arbiter.
   - **Evidence:** the driver relays past the arbiter only while the level reads `full`. The summary says "a level lowered after the escalation sends the round to the arbiter again". The brief was rendered once, at escalation, and is not re-rendered.
   - **Concrete case:** the operator lowers `beam.autonomy`, which is the first way forward, and the driver runs before the operator's accept. The arbiter gets "Run no circling verb, and skip the resume step", or "- none: …" for cause decision. `loom-template-arbiter.md` still tells it "Its decide options still name the verbs that close the segment", which is now false for this brief. Before the fix the brief named accept.
   - **Possible resolutions:** word the fragment and the verb line as conditional on the level still being full, or note in the arbiter stencil that such a brief names no verb.
   - **Not verified:** I did not check that the arbiter is in fact eligible for every such round at level `true`.

The other changes held when traced:
- the two new reads in `awaitsOperator` and their rows;
- the three cases of `bindingCapName`;
- the closed-scope texts in the notice and the Reason;
- the new fragment's registration;
- the F9 and F10 tests.

Tool calls (2, both read-only):
- grep for "way forward" and `errors.Join` across the arbiter packages: my context lacked how arbiter errors are composed.
- grep of `internal/shedarbiter/call.go` for error construction: my context lacked what lines 325 to 331 wrap.

I created no throwaway repositories.
