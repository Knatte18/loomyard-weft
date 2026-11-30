# Profiles carry review bounds for pawl, which has no review round

`pawl-profiles-inert` · Task · bug, profiles, pawl, board · running · Code-Burler-Review

## Seen (operator, 2026-11-30)

The README's Settings line reads "Default profiles: ... pawl `light` ...", and `lym board profiles` lists a `pawl` block with Code-Review bounds in every profile.
Pawl runs a beam: its rows are Preflight, Record-Write, Beam-Up, Beam-Await, Finalize and Beam-Down, with no review round (`docs/overview.md`, pawl recipe).
The pawl blocks and the pawl default profile in `internal/runprofile/template.yaml` set nothing that runs.

## Idea

- Drop the pawl blocks from the shipped profiles and pawl from the default profiles.
- The README's Settings line and `lym board profiles` list only recipes a profile acts on.
