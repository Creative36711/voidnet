# VoidNet protocol draft v0.1-draft

This is a draft of the MVP contract, not implemented and not verified for compatibility. Here `must` means a mandatory requirement for a future compatible implementation. Ed25519 and a dedicated profile are chosen deliberately; **ordinary Nostr relays are incompatible and are not required to accept these events**. Similar WebSocket framing does not provide compatibility. A relay with explicit VoidNet support is required.

## Version and freeze

The event's `v` field and the first frame of a connection explicitly contain `voidnet:0.1-draft`. An unknown version is rejected, not interpreted as the current one. Before the freeze, incompatible draft changes are recorded in the change history, and the documentation, examples, and future vectors are updated at the same time; builds of different draft revisions are not required to interoperate. Before public use, draft revisions must be identifiable by commit SHA. After the freeze, the profile value and its semantics are unchanged; an incompatible change receives a new version identifier, separate vectors, and migration rules. Signed old events must not be silently re-signed.

## Identity, hash, and signature

A key is created by the system CSPRNG. Ed25519 (RFC 8032): `pubkey` — 32 bytes lower-case hex, `sig` — 64 bytes lower-case hex. The key must not be published or logged: Unix directory 0700, file 0600; on Windows, the current user's ACL. Key encryption on disk is not guaranteed. The identifier is the SHA-256 of the UTF-8 RFC 8785 JCS serialization of the array:

```json
["voidnet:0.1-draft","<pubkey>",1700000000,1,[["t","hello"]],"Привет",0]
```

Order: version, pubkey, created_at, kind, tags, content, pow_nonce. `id` is the 32-byte SHA-256 in lower-case hex; Ed25519 signs the raw 32 bytes of the id, not the hex string. `id` and `sig` are not part of the hash. String values are not normalized. This is an illustration with a placeholder, **not a test vector**.

## Event and strict parsing

The object contains exactly the fields `v`, `id`, `pubkey`, `created_at`, `kind`, `tags`, `content`, `pow_nonce`, `sig`. `v` is `voidnet:0.1-draft`; `created_at` — non-negative Unix seconds, `kind` — integer 0–4, `pow_nonce` — integer 0…9007199254740991. All JSON numbers are integers in this range. Fields are required; zero values are not equivalent to missing ones. `tags` — up to 64 string pairs, each string up to 1024 bytes UTF-8; order is significant. `content` — a string up to 65536 bytes UTF-8. The input JSON event size is up to 131072 bytes. The format of `id` and `pubkey` is exactly 64 lower-case hex, `sig` — 128.

Before storing and displaying, the node checks byte limits, valid UTF-8 and Unicode, absence of repeated key names at all JSON levels, the exact set and types of fields, ranges, and the kind schema; then it recreates the JCS, verifies the id, and checks PoW and Ed25519. Strict parsing is also applied to JSON inside `content` and to wire frames; extra text after JSON, unknown fields where an exact set is defined, malformed surrogates, NaN, and Infinity are rejected. A duplicate id must not overwrite the event. Verification does not mean program safety.

| kind | `content` |
| --- | --- |
| 0 | JSON string of an object with mandatory `name` (string up to 128 bytes) and `wallets` (object with optional string fields `btc`, `usdt_trc20`, `usdt_ton`, each up to 256 bytes). Other fields are not allowed; an empty wallets object is allowed. Addresses are the author's assertions, not verification of their ownership. |
| 1 | UTF-8 text of a signal. |
| 2 | JSON string of the module manifest below. |
| 3 | UTF-8 text of a request for a tool or a task; payout terms are outside the protocol. |
| 4 | JSON string of an assertion object, an assertion revocation, or a text review, below. |

Tags are `[name,value]` pairs: `t` — a label, `parent` — the id of the parent event (no more than one). `t` is repeatable. `parent` is 64 lower-case hex; the absence of a reference is allowed and does not forbid a fork. Unknown tags are stored without execution. `dep` is reserved and rejected in v0.1-draft: downloading, building, and executing dependencies are not defined. Composition uses independent events and explicit IPC.

### Kind 2 manifest

The nested object contains exactly `name`, `runtime`, `entry`, `files`, `permissions`. `name` — a non-empty string up to 128 bytes; `runtime` — `oci`; `entry` — an array of 1–32 strings up to 1024 bytes each, without NUL; the first element is an absolute path inside the container. The array is passed exactly as argv, without an implicit shell or interpolation. `files` — an array of 1–64 objects with exactly `path` and `text`: relative POSIX path, up to 256 bytes, without empty segments, `.`, `..`, backslash, and NUL; paths are unique; a file path cannot be an ancestor of another file (`a` and `a/b` are invalid). Writing symlinks and other special files is not supported. `text` — a UTF-8 string, the total size is limited by `content`. Permissions — a unique array of `network`, `read`, `write`, `ipc`, may be empty. The permissions themselves and the concrete resources are always confirmed by the user; the manifest does not select the image.

### Kind 4: assertions and revocations

Exact objects of the nested JSON: `{"type":"trust","subject":"<pubkey>"}`, `{"type":"revoke","assertion":"<id>"}`, or `{"type":"review","subject":"<pubkey>","text":"..."}`. Identifiers in lower-case hex as above; review text up to 4096 bytes. `trust` asserts the event author's trust in the subject. `revoke` revokes only the specific `trust` event signed by the same author; a revocation is permanent for the specified id. A new assertion requires a new event. A text `review` does not change trust and is not a revocation of an assertion. A revocation of an unknown id is stored and applied if the assertion arrives later; a reference to an event by another author or to a non-trust event has no effect. Repeated assertions are independent: to end all of them, each one must be revoked. Applying a revocation does not depend on `created_at`.

## Local trust policy

The local state of a pubkey is one of `neutral`, `trust`, `block`. `block` from any state sets block and erases direct trust. `trust` from neutral sets trust, from trust changes nothing, from block fails with an error: an explicit `block --remove` is needed first. `trust --remove` changes only trust to neutral; `block --remove` changes only block to neutral; in other cases remove is a no-op. After unblocking, the previous trust is not restored. Signed assertions never change the local state. The circle = the own pubkey, directly trusted keys, and the subjects of non-revoked available signed assertions made by directly trusted keys. Exactly one hop; assertions of subjects do not extend the circle further. A local block excludes the author from display and execution, and also excludes his assertions and excludes him as a subject from the circle; there is no global deletion or ban. Text reviews do not affect the circle. The node requests kind 4 of each direct contact, but cannot know about a missing revocation: results have the status "according to available data", completeness and timeliness are not guaranteed. A change of the circle locally recalculates the lens; trust does not grant sandbox permissions.

By default `feed` shows the circle; own events do not imply that the remote network is empty. In the absence of directly trusted contacts the client reports: "No directly trusted contacts; own events are visible. Open feed: void feed --raw". `--raw` explicitly disables the trust lens, but local block keeps priority. Execution from an untrusted author requires an additional explicit confirmation; block forbids execution until the block is removed.

## PoW and validation

Difficulty is the number of leading zero bits of the raw id bytes. The draft minimum is 16; the receiving node may require more and state this in the rejection. The author changes `pow_nonce` until the threshold is reached, then signs the id; when exhausted, another signed field is changed. The 0.5–1 s target from the concept requires measurements and is not guaranteed for a fixed difficulty and different devices. PoW does not eliminate spam.

## Relay and direct peer

One WSS profile is used by a relay and by a direct node reachable at a pre-shared address. After the WebSocket upgrade both sides first send `["HELLO","voidnet:0.1-draft"]`; before the HELLO exchange other frames are forbidden. A mismatching version closes the connection. Frames are UTF-8 text JSON arrays, no more than 262144 bytes; binary and malformed frames close the connection. TLS and pin for a direct peer are described in the [architecture](02-architecture.md#network). A direct peer works as a bidirectional neighbor: each side can send REQ and EVENT and respond to them. After verifying and storing a new event, the node delivers it to matching local live subscribers and sends EVENT to all configured connected neighbors except the source; neighbor confirmations are not awaited for the initial OK. Recently seen ids are kept in a separate bounded set for at least 24 hours or until the limit of 100000 ids is exhausted, after which the oldest are evicted; a repeat in this set is not retransmitted. This limits loops but, under eviction, failures, and network splits, does not guarantee delivery or the absence of repeats.

- Publication: `["EVENT", event]`; if verified, stored, and accepted by the local policy — `["OK", id, true, ""]`, otherwise `["OK", id, false, "reason"]`. A positive response applies only to the responding node.
- Request: `["REQ", subscription_id, filter]`; the id is 1–64 ASCII letters, digits, `_` or `-`, unique within a connection. A repeated REQ with the same id replaces the previous subscription. Allowed optional filter fields: `ids`, `authors`, `kinds`, `tags`, `since`, `limit`, `cursor`, `live`. `ids` and `authors` — non-empty arrays of up to 64 exact hex id/pubkey; `kinds` — up to 5 integers 0–4, `tags` — up to 64 exact strings of the value of the `t` tag; array fields, when present, are non-empty. Within each array OR, between different fields AND. `since` is inclusive; `limit` 1–500, by default 100; `live` boolean, by default false.
- History is sorted by `created_at` descending and, on equality, by id ascending. `cursor` — an object exactly `{"created_at":N,"id":"<id>"}`; only records strictly **after** it in the specified order are returned. `limit` limits the history of one page. Responses `["EVENT", subscription_id, event]`, then `["EOSE", subscription_id, next_cursor, truncated]`. `next_cursor` is the cursor of the last returned event only if the server knows that its available selection has a next page; otherwise `null`. `truncated` is a boolean: true on a truncation known to the server of its policy or internal budget, otherwise false; it is not evidence of network completeness. On a known truncation the server may return a cursor together with `truncated:true`, if the next available page can be requested. A cursor does not apply to future live events.

  | Situation | `next_cursor` | `truncated` |
  | --- | --- | --- |
  | The selection available to the server has ended, no known truncation | `null` | `false` |
  | A next page is available | cursor of the last event | `false` |
  | Truncation known to the server by policy/budget | cursor if continuing is possible, otherwise `null` | `true` |
  | The client has exhausted its own budget, the server still offers a page | the server cursor is saved by the client | the server value does not change; the client reports truncation separately |

  The server does not know about events it has never seen, or about someone else's deletion. `null,false` means only the end of its known available selection, not network completeness. Pages are separate requests to a changing database, not a global snapshot: insertions and deletions during pagination may affect the result.
- With `live:true` the node registers the subscription before selecting the first page of history and buffers new matches until EOSE, then sends them; duplicates are possible, the client removes them by id. For subsequent pages the client uses separate subscription ids with `live:false`; a repeated REQ with the id of the live subscription would replace it and is not permissible for this scenario. The live connection remains open throughout pagination. On buffer overflow or termination of the subscription, `["CLOSED", subscription_id, "reason"]` is sent; the client reconnects and repeats the selection. A connection may drop without notification; no mechanism guarantees completeness, especially for backdated events and under the operator's storage policy. For closing by the client: `["CLOSE", subscription_id]`. Request error: `["CLOSED", subscription_id, "reason"]`.

## What still has to be proven

Before the freeze, publish real positive and negative vectors with input bytes, canonical bytes, keys for tests only, id, PoW, and signatures; include Unicode, duplicate fields, ranges, nested JSON, invalid signatures, revoked assertions, boundaries, and wire frames. Verify with at least two independent implementations. The illustrations in this document are not such vectors; tests have not yet been performed.
