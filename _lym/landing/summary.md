# Start the triage agent and plan draft offers through lym board verbs

The triage agent now starts through a verb, `lym board triage start`, and the dobby only concludes it.
The record that verb writes holds everything the conclusion needs, so the dobby keeps no agent entry of its own.
The autonomy module's draft offers now come from a read-only verb, `lym board release-offers`,
and an offer goes out again when one of its entries' `revised` time changes, not when a digest of the entries changes.

## The triage agent's package and record

`internal/triageagent` is new.
It holds the agent's prompt, launch spec and start, all moved out of `internal/dobbyengine`,
the item wording a triage line and the prompt share, and the triage record.
The record names:

- the strand's GUID and name, and the starter;
- the line's level, its notes with their new and due marks, and the sweep flag;
- the start, the deadline and the attempt directory;
- the release flag and each note's waits;
- the owed hand-on, the mark that the hand-on was mailed, and the mark that the strand was ended.

`Start` writes the record under its lock, held from before the launch,
and refuses while any record stands, whether its strand is live or ended.
That way an owed hand-on is never overwritten.
`ReadRecord` is the record's sole parser, and the board reads it through `BoardListing`.
The board's guard now also refuses the strand's writes once the record marks it ended.
`checkTriageStrand` reads that mark through the new `TriageRecord.Ended`.

## lym board triage start

The verb takes `{"notes":[{"slug","new"?,"due"?}],"sweep"?,"level"?}` and runs in the prime or a beam, whose dobby concludes the agent.
It reads each listed note again and leaves out, under `left_out` with a reason, each note that:

- has a `note-to-task` cell, at the note's own level and cell overrides, that answers no `module`;
- is no open note under the worktree's beam;
- is a Sketch, or parked;
- carries outsider text or a `triage_skip`;
- is a feature note the operator keeps, or is titled `Decision for <slug>:`.

It starts the agent over the remaining notes, writes the record and prints the strand, the report path, the listing and `left_out`.

It refuses:

- a run agent's session;
- any machine but the worktree's owner machine;
- a worktree whose own level gives the module no `note-to-task` step, with the way forward to put the notes to the operator;
- a payload all of whose notes it left out, with `refusal: no-note`;
- any start while a record stands: `refusal: agent-live` while the strand lives, `agent-ended` once it has ended.

## The dobby

Where `note-to-task` answers `module`, the dobby's own triage and sweep steps run the verb as a child of the dobby.
The child runs in the dobby's worktree, through `selfexec.LymBinary`, and the dobby logs it and waits on it.
While a record stands, a line the agent would take does not go and its notes stay fresh, as before.
How the dobby acts on the verb's result:

- An `agent-live` refusal holds the line the same way.
- A `no-note` refusal drops the line and mails nothing.
- Any other refusal posts the line to the orch with the refusal quoted.
- Notes the verb left out are recorded as listed, so they do not start a line on every tick.
  The triage step marks them seen or due-listed, and the sweep step records them as swept.

The dobby concludes the agent from the record:

- It marks the record ended before it stops the strand.
- An owed hand-on is stored on the record and mailed by the path it takes today, retried until it goes out.
  Once mailed, the record marks it so, and no retry or restart mails it twice.
- Once the notes enter the triage memory, the record is removed, so the next line starts an agent.
- An agent an older build kept in the state record's `triage_agent` entry is carried onto the record, replacing the bare record beside it, and concluded.
- A record with no such entry is removed with no mail when it does not decode or names no deadline or attempt directory.
  Its notes were never marked, so they stay fresh.

## lym board release-offers

`autonomyengine.PlanReleases` plans what `planOffers` and `offerDrafts` planned before.
It works from the drafts the raddle store lists as filed, the type and module labels, the project bundled fixes go to and the wait graph.
It also names every draft and the drafts a park holds, which the offer step needs to keep and drop its waits.
The verb prints that plan, with the `revised` time of the draft, or of the project and each draft member, and writes nothing.

The module's offer step now reads the verb as a child, in place of opening the board itself, and reads it again as it mails an offer.
The relay record keeps the `revised` key of each offer in place of a digest.
A digest an older build stored is converted to the `revised` values of its first read, so no standing draft is offered again.
The module's `Board` and `Beam` seams go, since the verb now decides both.

## Design decisions

- The payload's `level` is optional and defaults to the worktree's own, so an orch or the operator can start the agent by hand.
- The verb also refuses a worktree that is neither the prime nor a beam.
  No dobby runs there to conclude the agent.
- A strand whose liveness does not read counts as live, so the caller keeps the line rather than mail it.
- The dobby's test drives the start seam through `triageagent.Start` with a fake shuttle.
  The record it concludes from is therefore the one the verb writes.
  It runs at tier0, the lowest tier that fits, since it starts no process.
  The verb's own test runs at tier1 over a hub fixture.

## Merge danger

**Door:** one-way
**Blast radius:** triage
