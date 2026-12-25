# MVP CLI — interface design

The client is not implemented yet. All examples are targets, not test results. `<id>` and `<pubkey>` are placeholders for text that must be replaced, not literal shell arguments. Success is exit 0, an error is a non-zero code and a message on stderr. The main commands, except `init` and `about`, require a running `void up`.

## Initialization and network

`void init` creates the key, configuration, and DB without overwriting existing state; interrupted initialization and stale IPC are handled according to the [architecture](02-architecture.md#processes-and-local-ipc). Directory: `$XDG_DATA_HOME/voidnet`, otherwise `~/.local/share/voidnet` on Unix; `%LOCALAPPDATA%\VoidNet` on Windows. The directory and local IPC are protected as in the [architecture](02-architecture.md#processes-and-local-ipc).

Example `config.json` (the addresses and fingerprint are for demonstration only and are not an available bootstrap):

```json
{"relays":["wss://relay.example.org/voidnet"],"peers":[{"url":"wss://peer.example.org:7443/voidnet","tls_sha256":"aaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaaa"}],"network_mode":"socks5-only","socks5":"127.0.0.1:9050","min_pow":16,"cache_max_bytes":536870912,"cache_ttl_seconds":2592000,"oci_image_digest":""}
```

`network_mode` is `direct` or `socks5-only`, the second requires `socks5` in host:port form; DNS for the proxy address itself is not performed; use a numeric IP. All remote names are resolved by the proxy. `peers` use certificate pinning, `relays` use system TLS verification. `min_pow` is not lower than 16; `cache_max_bytes` and `cache_ttl_seconds` are positive integers, by default 536870912 bytes and 2592000 seconds. The byte limit counts the sum of the lengths of the stored UTF-8 JSON of unpinned events, not the physical size of SQLite and indexes; disk space must be monitored separately. `oci_image_digest` is an empty string until prepared, or `sha256:` and 64 lower-case hex of a verified local image; an empty value does not permit `run`. `void up` opens the local IPC and maintains the network until Ctrl-C. The absence of remote nodes is shown explicitly.

For incoming peer/relay in `direct` mode: `void up --listen <host:port> --tls-cert <path> --tls-key <path>`. The WSS path is `/voidnet`, the listener uses the same wire contract and local storage; the certificate and key are provided by the operator. Publish the address and the SHA-256 fingerprint of the certificate via a trusted channel. In `socks5-only`, `--listen` is forbidden. A direct connection requires reachability of the address; there is no automatic NAT traversal.

## Feed and publishing

- `void feed [--tag <tag>] [--author <pubkey>]` — history and live feed with the circle-of-trust lens; `void feed --raw [--tag <tag>] [--author <pubkey>]` explicitly shows the raw feed without the trust lens, but with local blocks. Specified author and tag are combined with AND; the local node requests matching events from neighbors within budget and reports truncation. The boundary of local history and live is defined by the [architecture](02-architecture.md#processes-and-local-ipc). With an empty list of direct contacts the client explains how to open `--raw` and does not claim that the network is empty.
- `void publish <path> [--tag <tag>] [--fork <id>] [--id-only]` — `.txt` as kind 1, `.json` as a kind 2 manifest. `--fork` adds `parent`; publishing without it is allowed. `--id-only` prints only the id to stdout after confirmation by a peer/relay; diagnostics remain on stderr.
- `void profile publish <profile.json> [--id-only]` — kind 0 per the profile schema; `void request publish <request.txt> [--tag <tag>] [--id-only]` — kind 3. Both commands perform PoW, signing, and publishing without writing a program.
- `void inspect <id>` — verified fields and code without execution. If the id is absent locally, the node requests it from configured peers/relays; on failure it reports that the event is unavailable, not that it does not exist.

Publishing gives `local` with the id on stderr after the write, then `accepted` or `unconfirmed`; all its variants share a common 60 s deadline, including PoW. `accepted` means a positive OK from at least one peer/relay before the deadline. Refusals, disconnects, timeouts, a late OK, and cancellation are handled per the [process contract](02-architecture.md#processes-and-local-ipc); when stored, the local copy remains. No status guarantees global delivery.

## Trust, revocation, and storage

- `void trust <pubkey>` and `void block <pubkey>` assign the local state. `block` erases direct trust; `trust` for a blocked key returns an error until an explicit `void block --remove <pubkey>`. `void trust --remove <pubkey>` and `void block --remove <pubkey>` remove only the corresponding state, otherwise a no-op. Unblocking returns neutral, not the previous trust. Block excludes the key both as an author and as a circle participant, regardless of signed assertions.
- `void endorse <pubkey> [--id-only]` publishes a signed kind 4 `trust`; `void revoke <assertion-id> [--id-only]` publishes its revocation only if the original assertion belongs to the own key. `void review <pubkey> <review.txt> [--id-only]` publishes a text review that does not change trust. Publishing these events requires node confirmation as above.
- `void pin <id>` and `void pin --remove <id>` pin/unpin the local copy; a missing id is requested first, failure is an error.
- `void tip --event <id>` first looks for the event locally, and if absent requests it by id from neighbors; on failure it returns an error, otherwise it extracts the author's pubkey. `void tip --author <pubkey>` sets the author directly. The explicit flags remove the ambiguity: id and pubkey have the same hex format. Then the node requests kind 0 by author from neighbors within budget, takes already known local profiles into account, and shows the profile with the maximum `created_at`, breaking ties by the smallest id. It reports the absence of a profile to the user and notes truncation or unavailability of neighbors; the result may be incomplete or have a false timestamp. Addresses are not verified, no transfer is performed.
- `void about` shows the implementation and profile version, MIT, and support details; as long as there are no addresses, it reports their absence.

## Execution

`void run <id> [--read <path>]... [--write <dir>] [--connect <host:port>]...` requires a verified kind 2 that is not locally blocked, and outputs the content and the concrete permissions. The user confirms the run and each requested access. An untrusted author requires an additional confirmation; block forbids the run. If the manifest requests `ipc`, `run` fails with an error before launch: only the command below is used for it. The module's stdin is EOF; no TTY is allocated to the module. The MVP provides no non-interactive confirmation. Consent, cancellation, and outcomes via local IPC are governed by the [process contract](02-architecture.md#processes-and-local-ipc).

`void pipe <producer-id> <consumer-id>` runs two separate modules with `permissions:["ipc"]` and connects the stdout of the first to the stdin of the second. Separate confirmations and error handling are defined in the [sandbox](04-sandbox-security.md#composition-of-two-separate-scripts). If the runtime, image, Linux profile, or restrictions are unavailable, `run`/`pipe` return an error without a host fallback.
