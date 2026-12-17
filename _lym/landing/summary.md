# Study the instructions stated in more than one agent text

Adds a study, `docs/research/one-instruction-per-job.md`, and its entry in the research index.
No code, prompt or spec changes.

The same job is often explained to several agents, each time in separate words, and the copies drift apart.
The study finds twenty-two such jobs across the stencils, the orchestrator's role files, the specs, heddle's shipped layer and the shipped skills.
For each it lists the copies with their lines, where they differ, who reads them, and one shared text with its home and how each reader loads it.

Its main findings:

- In eleven places the copies have drifted apart or contradict each other.
  For example, the writer that makes a change is never told that its hub-wide config writes are refused, though the design and plan writers are.
- Most copies can become a fragment the stencils include.
  Review rubrics, the Bouncer's stencils and the arbiter's are read without include support, so that needs a small loader change first.
- Text the orchestrator also needs fits a spec printed by its own verb, as the triage and entry-type rules already are.

The study also proposes a PATTERN entry, `PATTERN-one-job-text`, and a scan with two checks:
a line repeated word for word in two texts, and a job's telling phrase outside the text that owns the job.
It ends with six follow-up changes in order and five open decisions, each with a recommendation.

## Design decisions

- The entry-type and triage rules are left out, since they were merged into shared specs already.
  The autonomy stencils are named where they repeat another text but get no proposal, since they are being redesigned.
- The PATTERN entry is proposed in the report and not added, because its scan does not exist yet.
- The counts of repeated lines come from throwaway scripts that are not committed; the report states what they counted.

## To check by hand

- The passages were compared by likeness in words and then read.
  A job explained in wholly different words in two places can be missing from the list.

## Merge danger

**Door:** two-way
**Blast radius:** docs
