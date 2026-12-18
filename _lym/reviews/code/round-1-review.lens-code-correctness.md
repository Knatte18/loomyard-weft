```yaml
lens: code-correctness
outcome: reported
```

Task: code-correctness lens. I ran each function and branch the diff changes against concrete inputs.

**Function and branch list**

1. `AnswererPrompt` (`internal/autonomyengine/answerer.go:108`), now calling `stencilstore.ReadForEngine`:
   - Seeded stencils dir and engine `claude`: `{{template "loom-fragment-timed-host"}}` is replaced by the fragment text with its leading comment removed (`engineblock.go:114-128`). The answerer header comment is kept and `Fill` then fills the markers. **Correct.**
   - Engine `""`: neither the answerer stencil nor the fragment includes an engine block, so the read succeeds (`engineblock.go:163` is never reached). **Correct.**
   - Stencils dir lacking the fragment: `readInclude` returns the error naming `lym stencil sync` (`engineblock.go:155-156`). It comes back wrapped as "read stencil autonomy-answerer". `startAnswerer` then returns it, and `offerAnswerer` reports false and logs the step, so the question goes to the orch. No state is left behind, because the record is written only after `Start`. **Correct.**
   - Nesting depth: answerer (2 levels) includes the fragment (1 level left), and the fragment includes nothing. **Correct.**
   - Before this diff, `Read` followed by `Fill` would have failed on the undefined template. The switch to `ReadForEngine` is required, and `TestModule_AnswersAQuestionAtEveryLevel` exercises the path (`answer_test.go:104-114`, which asserts one answerer starts). **Correct.**
2. `makeChangeList` (`internal/darnengine/spec.go:237-251`, code unchanged) reading either darn Step 4 fragment:
   - `ReadForEngine` resolves the new include at level 2 → 1. **Correct.**
   - Layout of the expanded text: **defect, see finding 4.**
3. Fragment rule against the gate's placement code: **defects, see findings 1–3.**
   - `--host farm` with the farm barred.
   - `--host farm` falling back after a farm attempt.
   - `--host farm` with several peers.
   - `--host farm` with no farm connected.
4. Registry row and marker row for `loom-fragment-timed-host` (`stencils.go`, `markers_test.go`): the embed path matches the new file, and the fragment has no `{{.X}}`, so its marker set is nil. **Correct.**

**Findings**

1. **MEDIUM, design**, `contracts/stencils/loom/loom-fragment-timed-host.md:7-9`. The fallback sentence says a `--host farm` call whose summary line names `host local` "shows that no farm serves the package". The gate prints `host local` for many runs whose language a connected farm does serve:
   - Per-run bars: a `memory_mb` tier, a build-only run, a results file, several counted invocations, an `-overlay` flag, a temp checkout, an unread toolchain, dependencies that cannot be sent (`farmroute.go:211-253`, `placeRun` `farmroute.go:279-284`).
   - A failed send that falls back to local slots (`farmroute.go:314`, `farmdoc.go:342`).
   - The one local rerun after a farm attempt with no verdict, a shortage, a crash or slice pressure (`farmroute.go:509-511`, `farmdoc.go:346-347`).

   In each case the fragment switches "the comparison's other calls" to `--host local`, which is two problems:
   - An earlier call of the same comparison may already hold farm times, and nothing says to repeat it. So the times end up from mixed hosts, which breaks the fragment's own first sentence.
   - A transient fallback moves every later call onto the loaded hub machine, which is the opposite of what the task asked for.

2. **MEDIUM, design**, `contracts/stencils/loom/loom-fragment-timed-host.md:4-5`. "One `--host` value" no longer means one host. Under `--host farm` the gate waits on every connected peer and picks the one `gateslot.ChooseMachine` expects to finish first (`farmdoc.go:244-250`). A throttled farm also runs with the throttle's parallelism (`farmroute.go:296-303`; `countersdoc.go:15-16` marks `farm-throttled`). So calls with the same value can land on `host farm:A` and `host farm:B`, or on a throttled and an unthrottled run. The fragment's stated reason ("times from different hosts do not compare") then fails silently. The old rule, `--host local`, did not have this problem. Nothing tells the agent to check that the `farm:&lt;machine&gt;` and throttle marks match across the compared calls.

3. **LOW, design**, `contracts/stencils/loom/loom-fragment-timed-host.md:5-9`. A `--host farm` call with no peer connected or expected does not print `host local`: it fails, naming each peer's cause (`farmdoc.go:249-250`). The fragment gives the agent no rule for that outcome. Under the darn rule "Run only the calls your parent's answer allows", the agent has no defined next step: retry, ask again, or go local.

4. **NIT, consistency**, `contracts/stencils/darn/darn-fragment-make-change-gated.md:71` and `contracts/stencils/darn/darn-fragment-make-change.md:37`. This is the first fragment included inside an indented list item. Two effects:
   - `ReadForEngine` trims a fragment's trailing newline only for engine blocks (`engineblock.go:128`, `177`; `stripLeadingComment` trims leading newlines only, `stencil.go:213-223`). The fragment file ends in `\n`, so a blank line appears inside item 3 before "The verify gate's test…" and "The gate run after the last edit…".
   - Fragment lines 2–6 land at column 0 inside the 3-space-indented item.

   The result still parses as part of item 3, so the effect is cosmetic in the agent's raw prompt.

**Tool calls**

1. `internal/stencil/stencil.go` `stripLeadingComment`, the fragment's last bytes, and the existing `{{template "loom-fragment-…"}}` include sites. The manifest did not show whether a fragment's trailing newline survives expansion, or how other fragments sit relative to list items.

No throwaway repository was created.
