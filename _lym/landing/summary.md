# Study: agents under tenter on the sandbox hub, steps 1 to 3 and 8

Adds `docs/research/area-trial-lyt.md` and its entry in `docs/research/README.md`.
The study records a trial that starts agents under tenter on the sandbox hub `lyt`, one step at a time.
The preamble and the index entry both read `status: open`: nothing has acted on the study yet.

## What the study found

- Step 1, the way out, is green.
  With `shuttle.tenting` off, an agent started unconfined.
  With it on, an agent started under tenter, its run record holding `tented: true` and its requests showing in tenter's proxy events file.
  With it off again, the next agent started unconfined, in a plain tmux shell chain with no tenter.
- Step 2, the start, is green: tented agents ran with seccomp and `LYM_TENTED=1` under an agent policy byte-identical to the shipped one,
  while the dobby and creel's daemon ran outside tenter.
- Step 3 is green for what was read.
  A small rename landed from a tented agent, a test-only change landed from a tented agent whose gate tier ran on the farm machine Septim and passed 16 of 16 discovered tests,
  and a third tented run reached Done with no commit and no discovered test.
  A board write from inside a tent, a records pull and the `runHostRecordsPull` refusals were not checked.
- Step 8 lists one host reached, the `anthropic` route, with 179 connections and no refused request.
  The list went to the tenter module's owner by mail.
- Steps 4, 5, 6 and 7 are not run.
  The probe for step 4 and the in-tent posts of step 6 never started, because the agent idled on a hold's question.
  Steps 5 and 7 had no task left under the cap of six sandbox tasks.

## Design decisions

- The sandbox hub's policy and host git policy were taken as already approved and byte-identical to the shipped ones, from the hub's own records, and not approved again.
- A task or profile setting for a sandbox run was made by the hub's orch, since a writer session may not set run settings.
- The probe's public output was narrowed to allowed or refused plus a refusal's text, with no file names, listings or contents.
  The probe ran none of its steps, so nothing of that was written.
- The report's findings that ask for a decision are in its last section; one follow-up note carries them.

## Merge danger

**Door:** two-way
**Blast radius:** docs
