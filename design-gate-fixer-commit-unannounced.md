# gate test's cold fixer commits on the caller's branch unannounced

`gate-fixer-commit-unannounced` · Note · bug, gate, stencil

Imported from [issue #557](https://github.com/Knatte18/loomyard/issues/557).

`lym gate test --gate card` answered with a cold fixer's reply, and the fixer had committed on the calling agent's branch.

From two agents of one run:

> the branch then held commits this session had not made [...] Neither the spawn prompt nor the gate's help I read says that the gate commits, so the section first read as text to distrust.

> `lym gate test --gate card` answered with a fixer's reply: the fixer had committed [...] not the card's subject with ` (fix)`.

This is abnormal because a test verb changes the branch without the caller having been told it may, so the caller can take the "Cold fixer reply" section for untrustworthy text.
The fixer's commit subject was also not the card's subject with ` (fix)`, which the agent expected.

What to do:

- State in the spawn prompt and in the gate's help that the gate may run a fixer that commits.
- Make the fixer's commit subject follow the card's subject with ` (fix)`, or document the subject it uses.

Provenance: peer-join-and-roles/weaver-05-role-decides-runs-a1.md, peer-join-and-roles/weaver-07-peers-learned-a1.md
