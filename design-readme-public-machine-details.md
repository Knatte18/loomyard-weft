# Board README publishes the farm address and account usage

`readme-public-machine-details` · Task · bug, board, farm · running · Code-Burler-Review

## Seen (2026-12-03)

The board README in Bolt is pushed to `Knatte18/loomyard-weft`, a public GitHub repository.
Its hub settings table shows the farm's listen address and port (`on, listening at 0.0.0.0:45027`),
the machine name, and each account's usage with its reset times.
`hubgeom.farmText` writes the farm line.

## Idea

Render only what a reader of the repository needs: the farm as on or off, without its address.
Weigh each other row of the settings table, such as the account usage and the machine name,
and keep a row that describes one machine out of the rendered README when the Bolt remote can be public.
