# Gate fix reply

Fixed every comment line the report named, in `internal/shuttleengine/claudeengine`, by breaking or rewording at sentence boundaries:

- `config.go`: retired keys comment on `ConfigSpec`.
- `doc.go`: five-hour window admission sentence.
- `forecast.go`: file header, the `rateOf` doc and the `refusal` doc.
- `pickorder.go`: `weeklySpendScore` doc on reachable headroom.

Only comments changed, committed as `fix: break the account pacing comments at sentence boundaries`.
`lym gate test --gate darn-write` exited 0 afterwards.

Left unfixed: none.
