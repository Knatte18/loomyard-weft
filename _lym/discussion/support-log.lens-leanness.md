```yaml
lens: leanness
outcome: reported
```

Task: review the decision record and support log through the leanness lens, for content to move or cut.

**Findings**

1. **MEDIUM, D13 and Open risks (last bullet): the same point is stated twice, and the two disagree.**
   - D13 says that where the RAM root is too large for a busy laptop, `lym peer ram-root` sets a smaller one. The last risk says the RAM root is never sized under 16 GB.
   - `docs/gate-farm.md` confirms the floor: `lym peer ram-root <MB>` takes 16384 MB or more. On a 16 GB laptop D13's remedy does not exist, and D13 also takes away the swap relief.
   - Fix: state the floor in D13's bound and cut the risk bullet, or decide what a machine under the floor gets.

2. **MEDIUM, D3 against D8: one flag has two meanings.**
   - D3 uses `lym peer block <machine> --remove` to forget a peer's old key. D8 defines `--remove` as lifting a block.
   - Under D8's wording, the way forward for a reinstalled machine does nothing, since that machine was never blocked.
   - Fix: define the forgetting once, in D8, and have D3 refer to it.

3. **MEDIUM, Auto-mode assumptions, third bullet: a requirement is filed as an assumption.**
   - "A run cut by a crashed peer service is retried as any lost farm run is" is behavior that D6's relay introduces. It has no evidence and no acceptance bullet.
   - Fix: move it into D6 or D7, with the existing path it relies on (`farmcore.AttemptEndOf`, for an attempt that ran nothing), and cut it here.

4. **MEDIUM, Acceptance criteria, live trial: the steps go into the wrong document.**
   - The record has the run write the trial's steps into `docs/gate-farm.md`. That is the durable setup page, while the steps name Neve, Septim, OSL46 and one release, and go stale once the trial is done.
   - Fix: keep the steps in this record, as the board entry asks, and drop the instruction to copy them. The result still becomes a study under `docs/research/`.

5. **LOW, D3 rationale: deliberation that repeats the support log.**
   - "Today's exchange has no proof of a key, which was tolerable only while a yes stood behind it" is support log Interview turn 2.
   - The requirement, a key proof on every connection, already stands in D3's bullets, so cutting the sentence loses nothing.

6. **LOW, D14: some table rows repeat other decisions.**
   - The `revoke` row repeats D8's "takes the place of `lym peer revoke`", and the `serve` row repeats D1.
   - Fix: keep the table as the one place for replacements and cut the sentence in D8.
   - The table also leaves out `lym gate farm replace-listener` and `lym gate farm start --repin`, whose basis D6 and D7 remove.

7. **LOW, Constraints: two bullets describe the state of runs, not the design.**
   - The tent bullet ("now landing") goes stale when `tent-out-5-rest` lands. Only "adds no tent check" needs to stay.
   - The `restrict` bullet partly repeats D5's bound. Its sshd(8) evidence is worth keeping, and could sit in D5.

8. **LOW, Auto-mode assumptions, second bullet: repeats D10.**
   - The pick is also in the support log's Question ledger. Cut it here.

9. **LOW, Open risks, `farm-faults-are-infra-faults` bullet: a work order, not a risk.**
   - "This work updates them" is guidance for the plan writer. Move it to the notes for the plan writer.

10. **LOW, D1 `--own-user`: the condition is too narrow.**
    - It is described for "a machine whose recorded mode is another". A WSL distribution with no farm user has no recorded mode, and today it needs the own-user switch too.
    - Fix: say "whose mode is another or not recorded".

**Checked and kept**

- The long first item under Open risks stays: the board entry requires the record to state what a single yes adds.
- D16's glossary lines stay, since the writer's prompt asks for them.
- D2's role table stays, since it settles the operator's three named machines.
- The Notes for the plan writer are short and in the right section.

No further tool calls were made.
