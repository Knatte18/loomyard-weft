# A lym verb inside a tent never starts a hub daemon that dies with the tent

`daemon-in-tent` · Note · bug, shuttle, creel, farm

Depends on: [`tenter-config-dir-in-bolt`](design-tenter-config-dir-in-bolt.md)

## What was seen

A lym verb a tented agent calls starts a detached daemon when none answers:
creel's daemon, the board pusher, the run pusher, the farm listener and the farm start (`proc/proc_linux.go` `Setsid`).
Started inside a tent it lives in the tent's PID namespace and dies with the session,
and a farm listener there sits behind the tent's network, so the farm cannot reach it.

## Idea

A lym verb running inside a tent never starts a hub daemon itself:
it asks an unconfined lym process, such as the dobby, to start it, or fails with a way forward naming `lym beam start`.
lym knows it runs inside a tent from an environment variable tenter sets or lym's own launch sets.
