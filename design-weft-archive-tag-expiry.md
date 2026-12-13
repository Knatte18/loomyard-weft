# Expire the archive/ tags of weft on origin

`weft-archive-tag-expiry` · Task · enhancement, fabric, pattern

Depends on: [`tented-verbs-via-broker`](design-tented-verbs-via-broker.md), [`bolt-squash-daily`](design-bolt-squash-daily.md)

The `archive/` tags hold 181.3 MiB of weft history no branch reaches, measured on 2026-12-11 against weft's origin.

PATTERN-pair-remote keeps every `archive/<slug>/*` tag on origin forever, since only housekeeping expires local tags.

An expiry of those tags on origin is a larger saving than the board branch's squash.