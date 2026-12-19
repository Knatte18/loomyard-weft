# A beam bring-up acts on the prime orch strand name when its own strand is unlisted

`beam-orch-strand-unlisted-name` · Task · bug, orch, creel · draft

Depends on: [`test-cut-cli-misc`](design-test-cut-cli-misc.md)

## Seen

`orchStrandFullName` in `internal/orchcli/start.go` names an unlisted orch strand `<shortname>:orch`, with no slug, also inside a beam.
A beam bring-up therefore withdraws and releases creel steps on the prime orch name; a test showed `withdraw:tst:orch` where the beam is `b`.
`OrchStrandOf` (through `orchroute.StrandOf`) answers `<shortname>:<slug>:orch` for a beam, so the two disagree.
No test pins either behaviour. Found by the test-cut-cli-misc weaver.

## Idea

Build the unlisted name through `orchroute.StrandOf`, so a beam bring-up acts on its own orch strand, and pin the beam case in a test.
