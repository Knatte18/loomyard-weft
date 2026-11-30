---
dispositions:
  - id: F25
    disposition: fixed
  - id: F26
    disposition: fixed-differently
    reason: "D8 takes the peer's process as gone when its pidfd polls POLLIN or POLLHUP, rather than refusing a peer whose pidfd polls readable. Taking it as gone routes the peer through D8's existing rule, which still serves deliver and confirm to a gone peer, where the proposed wording refused every verb and contradicted that rule and the D8 criterion. Testing POLLHUP as well covers a reaped sender: pidfd_open(2) on Neve documents EPOLLHUP after the reap, and does not say whether EPOLLIN is also set then."
  - id: F27
    disposition: fixed
---

# Fixer report, discussion round 3

## Changes

- **F25** (`_lym/discussion/decision-record.md`, D3):
  - The supervisor now starts `lym area exec` with the area's environment, built before the exec and never its own.
    The launcher passes that environment to every process it starts.
  - The allow-list sentence now names that environment as the one the launcher, the server and every session and watchdog `boot` starts hold.
  - A new sentence states the same-domain `/proc/<pid>/environ` reason.
  - The Bound now reads "reaches no process of the area unless the list names it".
  - The D3 tier2 environment criterion now also requires that no `/proc/<pid>/environ` a pane can read of a process of the area holds a listed variable, including the pane's own, the launcher's, the server's and a watchdog's.
  - D11's "the server environment" is now "the area's environment".
  - Unverified, as the review says: the same-domain read itself, since there is no ABI 9 kernel to run it on.
- **F26** (D3 inside test, D8 peer check, Constraints, D8 criterion):
  - The inside test matches the scope name after removing a trailing ` (deleted)`.
  - The fdinfo check is replaced: after its `/proc` reads, D8 takes the peer's process as gone when its `SO_PEERPIDFD` polls `POLLIN` or `POLLHUP`.
    Polling sends no signal, so the signal scope does not apply.
    This is marked fixed differently in the frontmatter.
  - The fdinfo Constraint is replaced by two facts:
    - pidfd poll behaviour, read from pidfd_open(2) on Neve: readable at zombie, `EPOLLHUP` at reap.
    - Zombie-only cgroups count as empty and can be removed, read from cgroups(7) on Neve.
  - The Constraint names three facts as not read:
    - that `SO_PEERPIDFD` hands out a process (non-`PIDFD_THREAD`) pidfd;
    - that a reaped pidfd also sets `EPOLLIN`;
    - the ` (deleted)` suffix, as the review recalled it.
  - The D8 tier2 criterion adds the unreaped sender in a removed scope, with the request written by another holder of the inherited socket, set up through `cap-memory`.
- **F27** (D3 stop bullet, D17):
  - The stop bullet now has one order:
    1. `runproc` end verbs for in-area runs and hub processes;
    2. stopping the area's scopes, which ends only what step 1 left, plus the supervisor and its host-side children;
    3. the host lym processes and the creel daemon;
    4. `kill-server` last.
  - "It first" and the dangling ": D7 exempts `lym area`" are gone; the exemption now sits in the bullet's opening sentence.
  - After the self-check, the first pass also never signals the supervisor or its host-side children, whatever an agent-written record names.
  - D17's `PATTERN-child-processes` bullet gains that a stop of an area scope, like `kill-scope`, ends only leftovers no `runproc` end verb reached.

No test was added or changed; the target is a decision record, so there was nothing to red-check.

## Self-check

- fix-consistency, MEDIUM: D8's "refuses the peer" contradicted D8's deliver/confirm rule and criterion. Fixed differently: D8 now takes the peer's process as gone (see F26).
- fix-consistency, LOW: D11 still said "the server environment". Fixed.
- fix-consistency, LOW: the D3 environment criterion ran three clauses together with commas. Fixed: the clauses are split by a semicolon, and the redundant first clause is folded into the `environ` clause, which includes the pane's own.
- fix-claims, LOW: the Constraint did not back "reaped" readability. Fixed: D8 tests `POLLIN` or `POLLHUP`, and the Constraint names the reaped `EPOLLIN` as not read.
- fix-proposal, LOW: the stop's first pass could signal the supervisor or relay through a forged record. Fixed: the first pass excludes the supervisor and its host-side children.
- fix-proposal, out-of-lens note: the `## PATTERN changes` line for `PATTERN-child-processes` does not mention the scope stop. Not acted on: it raised no finding, and D17 carries the background change.
- fix-way-forward: no findings.

## Disputed

None.

## Deferred

None.

## Rulings

None.
