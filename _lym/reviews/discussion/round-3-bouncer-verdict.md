---
verdict: CONTINUE
rationale: "Round 3 carries two BLOCKING findings: F6 (credential-readable-after-launch-check, consistency, gating because it cites a violation of the declared PATTERN-tent-exits text) says revivalLine's checkStart passes no guarded paths, so a revived tent can read the new credential directory; F7 (tented-landing-host-step-unread, design, new) leaves what a host-shell lym loom step does on a run halted at Finalize as an Open risks line. Findings fell from 16 to 5 to 2 and every other open key resolved, so the loop is progressing, not circling."
---

## Verdict: CONTINUE

The latest round has two BLOCKING findings, and the decision rule says CONTINUE while any BLOCKING finding remains.

- **F6** (`credential-readable-after-launch-check`, carried from round 2's F2). It is labelled `consistency`, but it cites a violation of the declared `PATTERN-tent-exits` text: a revived tent can read lym's tokens, and the declared carve-out covers only a token an older lym writes mid-session. That makes it gating under the prompt's constraint rule. Its severity stays BLOCKING, and I have not relabelled its class.
- **F7** (`tented-landing-host-step-unread`, new). This is a `design` BLOCKING finding about a deferred research question. Every tented landing's way forward depends on a host-shell `lym loom step` rerunning Finalize on a halted run, and the record leaves that fact to Plan.

**Why not CIRCLING.** The round-2 ledger marked `credential-readable-after-launch-check` as resolved, so the facts do not list it as open in an earlier round. The round-3 review says it is still open: F2 got a partial fix (the new-directory probe), and only the revival path remains. None of the keys the facts list as open in an earlier round is still open:

- `account-omitted-on-revival` closed with F3 resolved.
- `receiver-rule-switch-and-launch-record` closed with F4 resolved.
- `alert-line-program-chosen-host` closed with F5 resolved.

The count of findings keeps falling, from 16 to 5 to 2, so this is progress.

**Departures.**

- I made no relabels.
- The review has no `## Focus departures` section, so there is nothing to ratify.
- I corrected the ledger's status for `credential-readable-after-launch-check` from resolved to open, because the round-3 review carries it as F6.
