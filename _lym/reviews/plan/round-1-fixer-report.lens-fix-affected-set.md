```yaml
lens: fix-affected-set
outcome: reported
```

Task: rerun each finding's set search and check the fix covers every member.

Unchecked findings: none. I reran the searches for F1, F2 and F3.

no findings

- **F1:** `lym loom validate-plan` returned ok: true after the fix, so no card's Create target still resolves in the tree. That covers card 6's four targets and every other card's.
- **F2:** I searched `docs/` and the doc.go files of `gatecli`, `farmserve` and `gateslot` for statements that card 8 makes untrue.
  - `docs/gate-farm.md:166` and `internal/gatecli/doc.go:556` are now card 8 targets.
  - `docs/gate-farm.md:129` ("ends with no verdict on the farm") and `:187` are general and stay true.
  - `internal/farmserve/doc.go:223-244` is card 6's text, already built.
  - `farmdoc.go` was already an Edit target.
- **F3:** I searched the plan for claims about refused, gap or incomplete chunks.
  - Card 7 (`07-farm-results-relay.md:36`) says a body that does not decode is dropped and the hub reads the file as missing. Card 8's new nil-return path agrees: the gap leaves the file incomplete, so the attempt has no verdict.
  - Card 7 (`07-farm-results-relay.md:43`) says the receiver's error ends the run. Card 8's new text agrees, since it returns an error only when writing the file fails.
  - `00-overview.md:13,34` ("a missing file read as no verdict") stays true.

Throwaway repositories created: none.

Tool calls:
- grep over `docs/` and the three packages' doc files for junit and stays-on-hub lines: needed the full set of docs F2 covers, which my context did not hold.
- grep over `_lym/plan/*.md` for refuse, incomplete, gap, ReceiveResults and no-verdict claims: needed card 8's sibling cards for F3, which my context did not hold.
- `sed` over card 7's relay paragraph and grep over `farmdoc.go`: needed the exact text card 7 states about dropped chunks and the receiver error.
- grep over `docs/gate-farm.md` for no-verdict and counter lines: needed to see whether any other line in that doc goes stale.
- `sed` over `docs/gate-farm.md:122-132`: needed the context of the no-verdict sentence at line 129.
