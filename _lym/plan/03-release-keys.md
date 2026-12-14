# Card 3 — release-keys

**Create:**
- `plan:internal/lymrelease#EncodeKey` -> `func EncodeKey(key ed25519.PublicKey) string`
- `plan:internal/lymrelease#ParseKey` -> `func ParseKey(text string) (ed25519.PublicKey, error)`
- `plan:internal/lymrelease#EnsureKey` -> `func EnsureKey(dirs Dirs) (ed25519.PublicKey, error)`
- `plan:internal/lymrelease#PrivateKey` -> `func PrivateKey(dirs Dirs) (ed25519.PrivateKey, bool, error)`
- `plan:internal/lymrelease#Pin` -> `type Pin struct`
- `plan:internal/lymrelease#ReadPin` -> `func ReadPin(dirs Dirs) (Pin, bool, error)`
- `plan:internal/lymrelease#WritePin` -> `func WritePin(dirs Dirs, pin Pin) error`
- `plan:internal/lymrelease#ClearPin` -> `func ClearPin(dirs Dirs) error`
- `plan:internal/lymrelease#Trust` -> `type Trust struct`
- `plan:internal/lymrelease#Trusted` -> `func Trusted(dirs Dirs) (Trust, bool, error)`
- `plan:internal/lymrelease#Refusal` -> `type Refusal struct`
- `plan:internal/lymrelease#ReadRefused` -> `func ReadRefused(dirs Dirs) (Refusal, bool, error)`
- `plan:internal/lymrelease#RecordRefused` -> `func RecordRefused(dirs Dirs, refusal Refusal) error`
- `plan:internal/lymrelease#TestTrusted` -> `func TestTrusted(t *testing.T)`

**Extends:**
- `internal/lymrelease/doc.go`

**Uses:**
- `internal/lymdirs#ReleaseKeyFileName`
- `internal/lymdirs#ReleasePinFileName`
- `internal/lymdirs#ReleaseRefusedFileName`

**Intent:** Add the release key, the pin, the trusted-key rule and the refused-serial record to `internal/lymrelease` (D3, D6).

- `EnsureKey` creates the machine's ed25519 key when the credential directory holds none, writing the private key to `lymdirs.ReleaseKeyFileName` there with mode 0600 through a temporary file renamed into place, the directory made 0700;
  it returns the public key, the existing one when a key is there.
  `PrivateKey` reads the key and reports false with no error when there is none.
  `EncodeKey` and `ParseKey` render a public key as standard base64 of its 32 bytes and parse it back, refusing another length.
- `Pin` names the trusted machine and its public key; `ReadPin`, `WritePin` and `ClearPin` read, replace and remove the pin file in `Dirs.PinDir`,
  through `internal/state` with the lock beside the file (`PATTERN-lym-files`, `PATTERN-tolerant-records`).
  `WritePin` and `ClearPin` also remove the refused-serial record, since a refused serial holds only until the pin changes.
- `Trusted` is the trusted-key rule: with a pin it returns the pinned key, even when the machine also holds a key;
  with a key and no pin it returns the machine's own public key;
  with neither it reports false, and the machine is not linked.
  `Trust.Own` is set whenever the trusted key equals the machine's own public key, a pin of its own key included,
  so a signer that pinned its own key still never installs an offered release (D6).
- `Refusal` holds the serial whose probe failed and its cause; `RecordRefused` and `ReadRefused` write and read it in the pin directory, through `internal/state`.

The package doc gains a paragraph on the key, the pin as the receiving machine's whole trust root, the trusted-key rule and the refused-serial record.

`TestTrusted`, tier0, over a `Dirs` in `t.TempDir()`, has rows: neither key nor pin is not linked; a key alone trusts its own key with `Own` set; a pin of another key beside a key trusts the pinned key with `Own` clear; a pin of the machine's own key trusts it with `Own` set;
a written pin clears a recorded refusal, and `ClearPin` leaves the machine trusting its own key again.
It adds about half a second to a tier0 run.

**ImpactSummary:** New code in lymrelease beside a package-doc paragraph; it edits no existing symbol, and its callers arrive in later cards.
