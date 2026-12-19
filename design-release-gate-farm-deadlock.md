# Release gate deadlocks under gate_host farm after every landing

`release-gate-farm-deadlock` · Task · bug, gate, farm · running · Code-Burler-Review

## Problem

With `beam.gate_host: farm`, the deploy after testtiming-redundancy-capped landed on 2026-12-19 failed at its release gate:
tier5 found no peer that could take it, since Septim farm runs an older lym build and refuses this hub until a verified release reaches it.
That release is only written after the release gate passes, so every landing that changes the build deadlocks the same way.
See `tools/deploy/main.go`, which calls `lym gate test --wait --gate release` with no host.

## Scope

When the farm refuses a release-gate call only because it lacks the release being signed, run the release gate where it is, then let the signed release reach the farm.
Every other gate call keeps `gate_host: farm` and never falls back to this machine.