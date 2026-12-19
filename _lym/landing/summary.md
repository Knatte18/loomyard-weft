# Name tenter policy keys that lag the shipped one; quiet .claude line

A tented start reads the hub's approved `_tenter/grants.yaml`, never the agent policy the binary ships at `internal/tenting/agentpolicy/grants.yaml`.
So a shipped policy change, such as `network.local_tcp: allow`, reaches no hub until someone edits that file and the operator approves it, and nothing said so.
Separately, every tented start in a worktree without `.claude` printed a line saying the `worktree-claude` read-only entry matches no existing path and is skipped.
That line came out on every gate call and told nothing the policy does not already say.

## What changes

- **Policy lag notice.**
  `tenting.AgentPolicyLag` compares the hub's grants file with the agent policy embedded in the binary.
  It returns the dotted keys where they differ, such as `network.local_tcp` or `grants.claude-rm-guard`.
  Comments and key order do not count.
  The prime's dobby already reads the hub's tenter policy once a minute while tenting is on.
  Now it also posts a line to the orch that names the file, the shipped policy and the differing keys.
  The way forward is to bring the keys in line and have the operator approve the file.
  The line goes out once for each distinct set of keys, the first read after a deploy included, and is forgotten once the lag is made good.
  The dobby state's `tenter_policy` record gains a `lag` field holding the line last posted.
- **Missing `.claude` line.**
  `lym tenter` now writes tenter's own lines through `tenting.WithoutSkippedReadOnlyLines`.
  That writer drops the line for a read-only entry under `missing: skip` whose path is absent.
  The confined program's own stderr goes straight to fd 2 and is untouched, and every other tenter line passes through.

## Design decisions

- The lag goes to the orch and not to the operator, since the orch writes the policy and the operator only approves it.
  Nothing edits an approved file.
  The line says that a key the hub sets on purpose stays as it is.
  Hubs legitimately differ in their network block (see `docs/tenter-network.md`), which is also why the line goes out once per set of keys and not at every read.
- The lag check lives in the existing tenter policy watch, after its fingerprint read, so it runs only while tenting is on.
  A failed lag read posts nothing.
  A failed lag post records the fingerprint but not the line, so the change line is not posted twice and the lag line goes out again at the next read.
- The shipped policy is embedded with `go:embed`, so the comparison uses the policy the running binary was built with.
  `PATTERN-sole-parsers` now lists `AgentPolicyLag` as the reader of that comparison.
- The notice is dropped for every `missing: skip` entry, not only `worktree-claude`.
  `missing: skip` itself states that the path may be absent.
  This needs no tenter change, since lym owns the writer tenter prints its lines to.
  If tenter rewords the line, the notice simply comes back.
- `agentPolicyFile` is exported as `tenting.AgentPolicyFile` so that the notice can name it.
- The research report `trial-step3-rer-c9a015-decisions` stays `open`, because its `session_bytes` and sandbox findings are still unanswered.
  Its preamble and index entry name this change.

## To check by hand

- On a tented hub whose `_tenter/grants.yaml` differs from the shipped policy, restart the prime's dobby and confirm that the orch gets one `[tenter]` line naming the differing keys.
- Run a tented gate call in a worktree without `.claude` and confirm that the `worktree-claude` line no longer appears.

## Merge danger

**Door:** two-way
**Blast radius:** tenting
