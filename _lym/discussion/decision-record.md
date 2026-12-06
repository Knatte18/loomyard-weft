## Goal

```markdown
## Seen (orch, 2026-12-06, lyt area trial step 2)

The trial on the sandbox hub `lyt` (`/home/knatte/Code/lym-test-LYMHUB`) cannot start a beam inside its area. Two faults:

1. `lym s` from a host shell in the prime is refused: "is an area hub, over which lym refuses from outside its area".
   `internal/areacli/guard.go` exempts `lym area`, `lym reed attach`, `lym help`, `lym config area` and `lym beam start`, but not `lym s`,
   although the README names `lym s` as the way to start the prime's dobby and orch and attach.
   The way forward it names, "a shell window of the hub's server", has no verb that opens one from a host shell.
2. `lym beam start` from the host shell then fails inside the area:
   - `open ~/.local/state/lym/claude-accounts/ledger.json.lock: permission denied` (take the worktree's account reservation),
     and the same for `registry.json.lock`;
   - `git ls-remote origin` fails: `hostkeys_foreach failed for ~/.ssh/known_hosts: Permission denied`, `Host key verification failed`.
     lyt's origin is `git@github.com:Knatte18/lym-test.git`; the ssh agent socket is `$SSH_AUTH_SOCK` (`/run/user/1000/gcr/ssh` on Neve).

`lym area show` on lyt lists the derived contract.
It grants nothing under the Claude config directories (`~/.claude`, `~/.claude-account<n>`, `~/.claude.json`),
nothing under `~/.local/state/lym/claude-accounts`, read only on `~/.local/state/lym/hubs`,
and nothing for ssh: no `~/.ssh/known_hosts` read and no connect to the ssh agent's socket.
So an agent inside could not log in to Claude, take an account or push to an ssh origin, even past this first refusal.

## Work

- `lym s` over an area hub from a host shell starts the beam inside the area, as `lym beam start` from a host shell does,
  then attaches as the host form of `lym reed attach` does.
  The refusal's way forward names the verbs a host shell can run.
- The derived hub contract grants what lym and the agents' tools need to run a beam and a run:
  - write on lym's Claude account state (`claude-accounts`) and on each Claude config directory and file lym's accounts use;
  - read on `~/.ssh/known_hosts` and connect on the ssh agent socket `$SSH_AUTH_SOCK` names, never a read of a private key;
  - write on any other lym state path a beam start writes outside the hub, found by reading the code paths of `lym beam start`, a run's start and its landing.
  Each grant is derived, not added through the area file, and `docs/area-contract.md` lists it.
- A test boots an area on a temp hub and runs a beam start's account reservation and an ssh known_hosts read inside it.

Out of scope: the rest of the lyt trial steps; the orch goes on with them once this lands.
```

## Scope

## Decisions

## Constraints

## Auto-mode assumptions

## Open risks

<!-- lym:carry-over Code-Review -->
- Code-Review, round 1: closed by an accepted circling decision; a finding below was addressed by the round's fixer or is still unfixed.
  Review: _lym/reviews/code/round-1-review.md; fixer report: _lym/reviews/code/round-1-fixer-report.md.
  - F1 (class decision, severity MEDIUM, open in rounds 1)
  - account-reservation-test-missing (class scope, severity MEDIUM, open in rounds 1)
  - claude-config-dirs-not-granted (class decision, severity MEDIUM, open in rounds 1)
  - lym-s-over-area-hub-untested (class design, severity MEDIUM, open in rounds 1)
<!-- /lym:carry-over Code-Review -->

## Acceptance criteria
