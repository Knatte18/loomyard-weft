# Moving beam keys off the board can race the prime commit across machines

`beam-move-board-drop-order` · Note · bug, config, board

Depends on: [`p0-is-the-hub-beam-value`](design-p0-is-the-hub-beam-value.md)

## Seen

Code-Review round 1 of `p0-is-the-hub-beam-value` raised F3 (MEDIUM).
The walk that moves beam keys from the board into the prime's `beam.yaml` drops them from the board and commits the prime in two detached pushes, in no set order.
A machine that pulls the board before its prime holds the move commit resolves every moved key from the template until its prime pulls that commit, with an older build and with the new one.
The run accepted the window under full autonomy.

## Idea

In the walk that commits the move, drop from the board only the keys the prime already sets (`PrimeSets`).
Drop a moved key on a later walk, once the prime's upstream branch holds a `beam.yaml` that sets it.
That keeps an older build's fallback until the prime commit is on origin; it needs a fabricengine call that reads a file at the prime's upstream ref.
