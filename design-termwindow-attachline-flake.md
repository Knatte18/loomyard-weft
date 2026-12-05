# termwindow TestAttachLine exit-0 case fails now and then in a landing gate

`termwindow-attachline-flake` · Task · bug, termwindow · running · Code-Burler-Review

## Seen (board tidy 20261205T175408Z)

`TestAttachLine_EndsOrKeepsTheShellByAttachStatus/a_stub_exiting_0_ends_without_the_shell` (tier2, `internal/termwindow`) failed in the landing gate of `area-access-probes` (`bbfccc5a6`), and passed on a second run of the same head.

## Idea

Find what the case races with and make it hold, or say why it cannot.
