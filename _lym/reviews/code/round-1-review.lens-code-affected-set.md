```yaml
lens: code-affected-set
outcome: reported
```

Task: the code-affected-set lens. For each change in the diff, find everything outside the changed lines that it forces, and report what the diff left wrong.

## Per-change affected set

1. **New key `beam.halt_chase_min`** (`config.go`, `keynames.go`, `template.yaml`, `doc.go`, `config_test.go`).
   - `gate_hold_min` is documented only in dobbyengine's `template.yaml` and `doc.go`, so no other config doc exists to update. The diff updates both: covered.
   - PATTERN-config-key-names: the refusal renders the key with `keyName(key.name)` and the test asserts `"beam.halt_chase_min"`. Covered.
   - `role-autonomy.md:66,90` and `orch-unattended-rules.md:20,38` name it in full. Covered.
2. **New `ChildReading.Halt` and `HaltReading`** (`runnotice.go`, `battencli/dobbynotice.go`). The only producer is `readNoticeChild` and the only reader is `severe.go`. The new field breaks no other constructor. Covered.
3. **New state record fields** (`RunState.Severe`, `State.SlackReachWarned`). They use `omitzero`/`omitempty` JSON under `internal/state`, which fits PATTERN-tolerant-records. `recordOwed` drops entries of runs no longer listed, which is consistent with the severe cleanup. Covered.
4. **New `Deps.Severe` seam** (`loop.go`, `beamcli/dobbydeps.go` `severeDeps`). The dobby wiring is the only constructor; a nil `Level` runs nothing. Covered.
5. **`slackProgramPost` extracted** from the wait reminders' `Post`. Both callers use it with unchanged behaviour. Covered.
6. **New `slackengine.Hub.MentionWindow`**. It is wired in `slackcli/wiring.go` and the `inbound_test` `fakeHub`; nil is allowed. `slackengine/doc.go` is updated. Covered.
7. **New prefix contract `[operator] severe halt &lt;slug&gt; &lt;key&gt;:`**. It is written by `dobbyengine/severe.go:24`, parsed by `slackengine/severemention.go:15`, and described in `role-autonomy.md:55-58`. The two Go literals are separate constants. Partly covered: see finding 2.
8. **New dobby lines to the orch** (the `[dobby chase]` line, the stall post line sent while the button is off, and the Slack reach warning). `role-autonomy.md` adds a `## Chases` section and the button-off rule. `orch-role.md` `## Notices` (lines 87-112) still lists only the old notices and dobby lines under "Only these reach you". Not covered: see finding 1.
9. **Role text relay rule** (`role-autonomy.md`).
   - "lym classifies no halt" is gone from every role text (grep found none).
   - `orch-role.md:114-115` still defers stamps to `role-autonomy.md`. Consistent.
   - The `severe halt` line in `glossary.md:31` ("the settlement table or the orch classifies") still holds.
   - `role-slack.md:4-24` says nothing that contradicts the new rules.
   Covered.
10. **Research note** (`orch-unattended-rules.md`). It is a dated report ("Read at commit `51f7afe85`") with a `## Built since` section added. Its "Written" line 11 ("The orch relays every severe halt itself") describes the snapshot it records, so it is no finding.
11. **Import allowlist plus the `Loosened-Check:` trailer** (`seam_enforcement_test.go`). The trailer says stopclass's one non-test import is `fmt`, and `internal/stopclass/stopclass.go` confirms `import "fmt"`. That is a measured cause, it brings in no lymcwd and no CLI package, and the Told-Geometry invariant holds. Covered.
12. **Declared PATTERN changes**: the directive declares none, so nothing to check.
13. **Commit messages**:
    - `494951dd`, `dda1a4707` and `4d05604aa` match the diff they carry.
    - `ed69d16d3`'s trailer is judged under item 11.
    - No `Pattern-Departure:` trailer appears.
    Covered.

## Findings

1. **MEDIUM · consistency · `contracts/orchrole/orch-role.md:87-112`.** The orch role's closed list of what reaches the orch ("Only these reach you") still omits the new dobby lines. Missing are the `[dobby chase]` line, the `[operator] severe halt` stall line sent to the orch while its button is off, and the dobby's Slack reach warning. An orch reading only `orch-role.md` meets mail the role says cannot arrive. The `[dobby chase]` line also carries none of the notice prefixes that route a line to "Investigating a stop". Evidence: `orch-role.md:87-89,94-103`. The new lines come from `severe.go` `chaseLine`, `chaseStall` and `warnSlackReach`, and `role-autonomy.md:59-70`.

2. **MEDIUM · consistency · `internal/dobbyengine/severe.go:24`.** The severe-halt prefix, a wire contract between the dobby (writer) and the Slack relay (reader), is declared twice: `severeHaltPrefix = "[operator] severe halt"` here and `SevereHaltPrefix = "[operator] severe halt "` in `internal/slackengine/severemention.go:15`.
   - The two literals already differ by a trailing space.
   - A change to one leaves the relay's mention unfired with nothing to catch it, since no test joins the two.
   - PATTERN-code-conventions ("Named constants": one named constant, declared once and referenced everywhere) arguably covers this string. If the handler reads a line prefix as a "name" under that rule, the rubric makes this BLOCKING.
   - The fix is a single declaration in a package both engines may import. Otherwise, a test in the dobby's wiring that runs a dobby-rendered line through the relay's header parse.

## Note for the code-correctness lens (outside this lens)

`creelcli/slackbridge.go:91-128` `RelayPostReady` refuses a Slack-bound post from a sender whose orch's button is off. If that refusal also reaches the dobby program's posts, then `Severe.Slack` in `chaseStall` fails while the button is off. The orch line never goes out, since it is sent only after a successful Slack post, and the severe halt post retries forever. I did not confirm whether program senders pass through `RelayPostReady`.

## Tool calls

1. grep over docs, role texts and glossary for `gate_hold_min`, `halt_chase_min`, the relay wording and `[dobby chase]`: to find the documents describing the changed key, prefix and lines, which the manifest lacked.
2. Read `orch-unattended-rules.md` whole and `orch-role.md`'s Notices section: the manifest held only the diff hunk of the first and nothing of the second.
3. Read stopclass's imports, `pattern/PATTERN-code-conventions.md` and the allowlist test head: to judge the `Loosened-Check:` trailer and the named-constant rule.
4. grep of `contracts` for slack-button wording and of Go code for the prefix literals: to find other role texts and duplicate declarations.
5. grep for `ForwardingOn`/"button is off": to find where a Slack-bound post is refused while the button is off.
6. Read `creelcli/slackbridge.go:60-130`: to see that refusal's scope, which no manifest file covered.
