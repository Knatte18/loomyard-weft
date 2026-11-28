# machinecli start tests drive the real kwinplace.Spawn through a recording wrapper

`machinecli-real-kwinplace-test` · Note · enhancement, testkit, termwindow

Depends on: [`kde-window-placement-build`](design-kde-window-placement-build.md)

## Seen

In the run of `kde-window-placement-build`, Code-Review round 1 finding F26:
the `internal/machinecli` start tests hand-write a stand-in for `kwinplace.Spawn` and for OpenWindow's answer, which `PATTERN-test-stand-ins` forbids.
The plan's card 14 asked for that stand-in, and no opener exists that can answer placing true without a real Konsole.

## Idea

Drive the real `kwinplace.Spawn` from the machinecli tests through a recording wrapper that passes each call on,
in a tier1 test with a lymbin-built `lym` and a hub fixture, possibly rebuilt on `hubforge`.
Add a test opener that answers placing true without a real Konsole, then drop the hand-written stand-in.
