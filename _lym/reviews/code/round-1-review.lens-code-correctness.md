```yaml
lens: code-correctness
outcome: reported
```

Task: the code-correctness lens. I ran each function and branch the diff adds or changes, one concrete case at a time.

**Cases run**

- **`decodeTranscriptLines`, empty source:** `ReadString` returns `""` and `io.EOF`, so nothing is visited and it returns `(0, nil)`. Correct.
- **`decodeTranscriptLines`, blank line `"\n"`:** the byte is counted in `consumed` and the line is skipped. Correct.
- **`decodeTranscriptLines`, undecodable line that ends in a newline:** it is counted and skipped, the same as a whole read. Correct.
- **`decodeTranscriptLines`, last line with no newline:** it is visited with `terminated=false` if it decodes, and it is not counted, so a caller that resumes reads it again. Correct.
- **`decodeTranscriptLines`, last line that parses before its newline arrives:** it is visited, not counted, and read again once whole. Correct.
- **`decodeTranscriptLines`, read error part way:** the partial `raw` has no newline, so it is not counted. It returns `consumed` and the error. Correct.
- **`forEachTranscriptLine`:** it visits every decodable line, the unterminated last line included, and returns the same error as before. Its behavior is unchanged. Correct.
- **`latestTitle`, `os.Open` fails with ENOENT:** the error is returned and `SessionNameDrift` logs it at Debug. The stale scan stays in the map, and a later file fails `SameFile` or the head check. Correct.
- **`latestTitle`, `Stat` or `Seek` fails:** the error is returned, nothing is stored, and `SessionNameDrift` warns once and reports no drift. Correct.
- **`latestTitle`, nil receiver:** `load` returns the zero scan, so `continuesIn` is false and the whole file is read; `store` does nothing. Correct. It also does one 256-byte `ReadAt` that is never needed, which is harmless.
- **`latestTitle`, first read of an empty file:** offset 0 gives `headLength` 0, so no head read happens, and it stores `{offset 0, head nil}`. On the next call, `continuesIn` compares an empty buffer to nil, which counts as equal, so it continues. Correct.
- **`latestTitle`, file holds only an unterminated title:** the answer has the title, but the scan keeps offset 0 and `found=false`. The next call reads it again. Correct.
- **`latestTitle`, terminated title followed by an unterminated non-title line:** the answer is the terminated title. Correct.
- **`latestTitle`, unchanged file (offset equals size):** it seeks to the end, `consumed` is 0, and the head is already full. It returns the stored title. Correct.
- **`latestTitle`, decode error:** nothing is stored, so the next call resumes from the old offset. Correct, and it matches the old behavior of reporting no drift with a warning.
- **`latestTitle`, file shrinks between decode and the head `ReadAt`:** `ReadAt` returns `io.EOF` with n smaller than the buffer, so it returns an error and logs a Warn "could not read". This is a new spurious failure path; see finding 1.
- **`latestTitle`, file rewritten in place between decode and the head `ReadAt`, while the head is not yet full (offset under 256):** the stored head comes from the new content, but the offset and title come from the old content. Every later call passes `continuesIn` and keeps the stale title. Wrong; see finding 1.
- **`continuesIn`:** each of these branches returns false and resets: nil `file`, a different inode, size below the offset, and a `ReadAt` error. A rewrite with the same inode and the same head, at a size at or above the offset, continues. The region already read is then trusted, as the design accepts. If the offset lands mid-line, the fragment fails to decode and is skipped. That is no crash, but any title change inside the old region is missed. This is a design limit the board entry's "read only what was appended" accepts, so it is not filed.
- **`load` and `store` with overlapping calls on one path:** each call stores a scan consistent with its own read, and the last one stored wins. An offset can move backward, which only costs a re-read. A scan stored from an older inode is reset by `SameFile`. `head` is never changed in place, so a shared slice is safe. In production each watched session has its own engine (`shuttleengines.SessionNamers` is called once per `WatchNames`, `internal/reedcli/watchdog.go:369`) and one goroutine. Correct.
- **Constructors:** `New`, `NewFromConfig` and `NewForWorktree` all set `nameScans`. Correct.

**Findings**

1. **LOW, design.** `internal/shuttleengine/claudeengine/sessionname.go:159-165` (`latestTitle`, the head capture after decode).
   - **Summary:** the head is read with a second `ReadAt` after decoding, not taken from the bytes that were decoded. That leaves a race window.
   - **(a) Same-inode rewrite:** an in-place rewrite between decode and `ReadAt`, while the offset is under 256, stores a head that matches the new content with an offset and title from the old content. Later checks then keep a stale title.
   - **(b) Truncation:** a truncation in that window makes `ReadAt` return `io.EOF`. The check then fails and logs a Warn even though the transcript is readable.
   - **Evidence:** `sessionname.go:146-165`, where the decode at 146 and the head `ReadAt` at 161 are two separate reads of the file.
   - **Fix:** take the head from the bytes the decode consumed, or read it once before decoding and keep that copy.

Tool calls: none.
