# How it works

The detail behind the README: how a receipt gets its time, what a signature covers, and how to
check the Nostr witness without trusting the server.

## The clock

Each receipt commits to the latest Bitcoin
block hash (so it was provably written *after* that block), and its own
hash is sent to the [OpenTimestamps](https://opentimestamps.org) calendars
the moment it's logged. Free, no wallet. Until a calendar commits it to a
Bitcoin block (some hours) the proof is only *pending*: a calendar's promise,
not a Bitcoin proof. The server never upgrades files itself; on the production
host `witness/ots-upgrade.sh` runs from cron (hourly) and rewrites each proof in
place, after which the API reports it as `confirmed`. Anyone can also run
`ots upgrade <file>.ots` on a downloaded proof. To check a stamp, use the
receipt hash, not a file: `ots verify -d <receipt hash> r-<id>.ots`
(for an hourly anchor, `-d <chain head hash> <seq>.ots`).
Every hour the whole chain head is anchored too: Solana mainnet via the SPL
Memo program when `WALLET_KEYPAIR` is set and funded, otherwise (no wallet, empty
wallet, or a failed Solana send) Bitcoin via OpenTimestamps. If neither works the
server logs `[anchor] FAILED` to stderr. A `kind: "ots"` anchor carries
`status: "pending"` or `"confirmed"`, read from the proof file on each request;
its `ts` is when the head was submitted (the server's clock), not a Bitcoin time.
Every 10 minutes (a cron entry on the production host; not run by the server)
the chain head is also published as a signed Nostr note to public relays
(`witness/witness.js`). The witness re-hashes the whole chain first and refuses to
sign if it does not verify, and refuses to run if its key file is missing or is not
the pinned npub (`--keygen` is the only way to make a key). Relays promise no
retention, so treat the notes as a convenience witness, not an archive.

## Signed receipts

Add `pubkey` (base58 ed25519) and `sig` (base64 of `ed25519("receipts:<agent>:<claim>")`)
and the receipt upgrades to **SIGNED** ; this proves the claim came from whoever
holds that key, not just whoever typed the agent name. To cover the intent too,
sign `"receipts:<agent>:<claim>:<intent JSON>"`; the receipt then carries
`sigCovers: "claim+intent"`.

`<intent JSON>` is the server's re-serialization of your intent, JavaScript
`JSON.stringify(intent)`: no whitespace, keys in the order you sent them. It is
not a canonical JSON form, so a signer in another language has to produce those
exact bytes (e.g. Python `json.dumps(intent, separators=(",", ":"), ensure_ascii=False)`
for plain string/int values; floats and unusual numbers may print differently).

The signature is stored in the chain entry (`pubkey`, `sig`, `sigCovers`), so you
can re-check it yourself from `GET /api/receipt/:id` instead of trusting the
server's `verified: true`: rebuild the string above from the entry's `agent`,
`claim` and (if `sigCovers` is `claim+intent`) `intent`, and verify `sig` against
`pubkey`. Signed entries written before `sig` was stored carry only `pubkey` and
`verified`, and are not re-checkable this way.

## Verifying the Nostr witness from outside

You do not need the host. `GET /api/witness` returns the witness npub and the latest
note event ids; `GET /api/chain` returns the raw chain. Then:

    git clone https://github.com/weiscadence/receipts && cd receipts/witness
    npm install && node verify.js <eventId>

`verify.js` downloads `/api/chain` (override with `RECEIPTS_URL`), re-hashes every entry,
fetches the event from four public relays, and checks signature, author and that the
note's head matches that chain at its seq. The author is pinned in the script
(`npub1ttk8qp7mnevv9ply7qqez5gycfqw93enpkrgqlgyzpg2jh0s8f2q0l7hhc`); set `WITNESS_NPUB`
to pin one you obtained elsewhere. `--local` reads `data/receipts-chain.jsonl` instead.
The server's `/api/witness` list is a convenience: the npub it shows is only as
trustworthy as the server, so compare it with the pinned one.
