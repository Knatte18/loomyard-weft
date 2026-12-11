# One failed status or events read kills a working cold fixer and spends an attempt

`gatefixer-await-error-kills` · Task · bug, gate · running · Friction-Reflect

`rowWrap.wait` (`internal/gatefixer/rowgate.go:332-344`) treats any error `Await` returns as the fixer's death.
It stops the strand, then marks the record `dead` with reason `died`.
`Await`'s `classify` (`internal/gatefixer/await.go:65-95`) returns an error for any failed read along the way.
That covers a reply stat that fails with anything but not-exist, an events file read or parse in `TurnEndedAfter`, and a failed `reed` status read in `StrandLive`.

What goes wrong: one transient read failure while a healthy fixer works kills that fixer.
The gate then reports that the cold fixer ended without a reply.
`rowStore.budget` (`internal/gatefixer/rowstore.go:119-132`) counts every terminal record but an interrupted one as spent, so the glitch also uses up one of the visit's fixer attempts.

Fix in one line: retry a failed poll on the next tick, up to a bound, before ending the fixer.
