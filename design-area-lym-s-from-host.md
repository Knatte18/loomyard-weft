# lym s is refused over an area hub from a host shell

`area-lym-s-from-host` · Note · bug, cli, reed

## Seen (orch, 2026-12-06, lyt area trial step 2)

- On `lyt` with its area started (`lym area start` answered ok), `lym s` from a host shell in the prime is refused:
  "is an area hub, over which lym refuses from outside its area".
- `internal/areacli/guard.go` exempts `lym area`, `lym reed attach`, `lym help`, `lym config area` and `lym beam start`, but not `lym s`,
  although the README names `lym s` as the way to start the prime's dobby and orch and attach.
- The way forward the refusal names, "a shell window of the hub's server", has no verb that opens one from a host shell.

## Idea

Make `lym s` work over an area hub from a host shell:
start the beam inside the area as `beam start` does, then attach as the host form of `reed attach` does.
Make the refusal's way forward name the verbs a host shell can run.
