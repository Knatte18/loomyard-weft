```yaml
lens: code-scope
outcome: reported
```

The fork reviewed the scope lens: each goal point of the board entry, traced against the diff's changes.

**Decisions** (`_lym/discussion/decision-record.md`, `## Goal`, the four `## Change` bullets; the record has no `Added after Discussion` entries):
- **G1.** The stencils ask for one `--host` value per comparison: `--host farm` when a farm peer serves the package's language, `--host local` only when no farm serves it or the record names local times.
- **G2.** Any other shipped instruction text that names `--host local` for agents gets the same rule.
- **G3.** The orch's answer to a measurement request (the autonomy module's reply) names the host the same way.
- **G4.** No gate call of a run passes `--host local` unless a rule above gives it.

**Changes and what they trace to:**
- **C1.** New `contracts/stencils/loom/loom-fragment-timed-host.md`, which states the rule. Traces to G1 and G4.
- **C2.** `darn-fragment-make-change.md` and `darn-fragment-make-change-gated.md` include the fragment in place of their `--host local` line. Traces to G1 and G4.
- **C3.** `autonomy-answerer.md` includes the fragment, and its header comment names the include. Traces to G3.
- **C4.** `internal/autonomyengine/answerer.go` reads the stencil with `ReadForEngine` instead of `Read`. Forced by C3: plain `Read` leaves the include unexpanded and `stencil.Fill` cannot run it.
- **C5.** `contracts/orchrole/role-run-calls.md` adds the rule to the orch's own answers. Traces to G3.
- **C6.** `stencils.go` registers the fragment, `markers_test.go` gets its row, and `jobtexts_list_test.go` lowers the darn pair's shared-line count from 36 to 35. Forced by C1 and C2.

**Decisions and the changes that build them:**
- G1: C1, C2.
- G2: no change. The diff edits no other text, and the Go-composed way-forward messages still name `--host local` (see the finding below).
- G3: C3 and C4 for the autonomy answerer, C5 for the orch.
- G4: C1, C2 and C3 together cover the stencils, but nothing covers the Go messages that tell a run agent to pass `--host local` (same finding).

Unrequested scope: none. Every change traces to a goal point or is forced by one.

**Findings**

1. **MEDIUM**, class `scope`, location `internal/gatecli/farmattempt.go:573-574` (also `internal/gatecli/closing.go:181`, `internal/gatecli/farmroute.go:716` and `internal/gatecli/farmroute.go:838`)
   - Summary: G2 and G4 are not built. These way-forward messages still tell a run agent to pass `--host local` with no condition that it is not making a timed call in a comparison, and the diff leaves them unchanged.
   - Evidence:
     - `farmattempt.go:573`: "if a restore leaves the refusal standing, pass --host local to run the tier on this machine"
     - `closing.go:181`: ", or pass --host local if the farm still lacks the package"
     - `farmroute.go:716` and `farmroute.go:838`: "re-run the same command with --host local"
   - `_lym/landing/summary.md` (Design decisions) keeps them on purpose, reading them as the no-farm-serves case. They are not that case: a package that is not restored, or a farm missing one program, is not "no farm serves the package's language". A timed call that follows them mixes hosts within one comparison, which the fragment forbids.
   - Fix: make each of these messages say that the call is not repeated with `--host local` when its times are compared with farm runs, or point it at the timed-host rule. Alternatively, record a ruling that excludes way-forward messages from G2.

2. **LOW**, class `scope`, location `contracts/orchrole/role-run-calls.md:105-107`
   - Summary: G3 is only partly built on the orch's side. The orch's restated rule leaves out the fragment's fallback (`contracts/stencils/loom/loom-fragment-timed-host.md:7-9`): a `--host farm` call whose summary line names `host local` sends the comparison's other calls to `--host local`. So the orch does not name the host "the same way" the answerer does.
   - Fix: give the orch role the fallback too, through a shared text both read.

**Tool calls:**
1. Grepped Go for `GateHostLocal` / `host local` outside `farmdoc.go`, to find every shipped Go message naming `--host local` for G2 and G4. The manifest had only `farmroute.go`.
2. Read `internal/gatecli/farmattempt.go:565-576` for the context of the refusal message, which the manifest did not cover.

I created no throwaway repository.
