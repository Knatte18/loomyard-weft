# A tented gate call on a tier subdir ran no test

`tented-gate-subdir-no-test` · Task · bug, gate · running · Code-Burler-Review

A tented agent's `lym gate test ./services/api` on a tier with `dir: services/api` ran no test.
The call failed in setup on `services/api/services/api: directory not found`
(docs/research/area-trial-lyt-steps-4-7.md).
Whether the path given or lym's handling of a package path inside a tier dir is wrong was not established.

Idea: reproduce it with a tier test over a hub whose tier sets `dir`, then fix the side that is wrong.
