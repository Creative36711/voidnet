# Genesis and the three beacons — target scenario

The repository does not yet have a client implementation, a release, a deployed relay, or a verified image. The commands and manifests below are a specification of a future user scenario, **not test results**. Running scripts requires a prepared Linux, a rootless OCI runtime, and a local image according to the [sandbox](04-sandbox-security.md); no digest has been published yet.

## Preparation and digital hygiene

Separate public keys and accounts from personal ones. Take into account time correlation, metadata, and relay/proxy logs: full anonymity is not guaranteed. Before publishing, check Git history, names, email, secrets, paths, and attachment metadata. `git archive` creates an export without `.git` but does not clean up already published history; a leaked secret must be replaced. Once an implementation exists, the example build `go build -trimpath -o void ./cmd/void` reduces path disclosure but by itself does not prove reproducibility. Verify release signatures and checksums independently.

## Nodes and relays

Relay mode is planned in the same binary: the operator sets `XDG_DATA_HOME` for a separate state directory on Linux, runs `void init`, in the created `config.json` sets `network_mode` to `direct`, and sets `cache_max_bytes` and `cache_ttl_seconds` to positive integers according to the [CLI reference](05-cli-reference.md#initialization-and-network), then runs `void up --listen <host:port> --tls-cert <path> --tls-key <path>` on a reachable node. The command with angle brackets is not copied literally: the address and paths must be substituted. The operator provides TLS, certificate verification, port availability, backups, and disk monitoring. The WebSocket path is `/voidnet`. This is the same direct peer/relay profile, not an ordinary Nostr relay. The recipient independently verifies the provided address and fingerprint. Alternatively, a compatible WSS relay with a verified certificate is used. There is no available reference relay today, and the procedure has not been tested for operability.

The creator and a second user each run `void init` separately, configure one compatible relay or a reachable direct peer with a pin, and run `void up`, each in their own terminal. The following commands are run in separate terminals of the respective nodes. The nodes use ordinary keys and rules, the creator has no special rights. SOCKS5-only does not open an incoming port and does not bypass the proxy.

## Profile: no invented addresses

On the creator's node, save `profile.json`:

```json
{"name":"Genesis","wallets":{}}
```

```sh
void profile publish profile.json
```

The creator has not provided verified addresses. An empty `wallets` means the absence of payment details, not an empty address for payment; when the owner provides verified addresses, they can be published as a separate kind 0 event and the reference updated. The profile has no network privileges.

## Beacon 1: a shared signal

On the creator's node:

```sh
printf 'Общий костёр VoidNet: кто на связи?\n' > beacon.txt
void publish beacon.txt --tag genesis
```

On the second node, `void feed --raw --tag genesis` must show the available signal; viewing can be stopped with Ctrl-C. Without `--raw` the trust circle operates by default, and before contacts are added the feed may not show the author. This does not prove that the network is empty.

## Beacon 2: two independent scripts

Create `producer.json`:

```json
{"name":"producer","runtime":"oci","entry":["/bin/sh","/work/producer.sh"],"files":[{"path":"producer.sh","text":"printf 'hello voidnet\\n'\n"}],"permissions":["ipc"]}
```

Create `consumer.json`:

```json
{"name":"consumer","runtime":"oci","entry":["/bin/sh","/work/consumer.sh"],"files":[{"path":"consumer.sh","text":"while IFS= read -r line; do printf 'received: %s\\n' \"$line\"; done\n"}],"permissions":["ipc"]}
```

On the creator's node, in a POSIX shell, publish and hand the ids to the second participant via a trusted channel:

```sh
producer=$(void publish producer.json --tag genesis --id-only) || exit 1
consumer=$(void publish consumer.json --tag genesis --id-only) || exit 1
printf 'producer=%s\nconsumer=%s\n' "$producer" "$consumer"
```

On the second node, insert the received hexadecimal ids in place of the variable values, then run:

```sh
producer='ВСТАВЬТЕ_ID_PRODUCER'
consumer='ВСТАВЬТЕ_ID_CONSUMER'
void inspect "$producer" || exit 1
void inspect "$consumer" || exit 1
void pipe "$producer" "$consumer"
```

The client must obtain the missing events by id, show the authors and the code, request separate consent for both runs and the channel, create two separate sandboxes, and a bounded stdout → stdin channel. If the author is outside the circle, an additional confirmation is required; a locally blocked author is not run. The target output of the consumer is `received: hello voidnet`. Check both exit statuses. On user refusal, a preparation error, a break, or a limit, both instances are stopped; no ordinary host process is started. This is expected behavior for a future implementation, not a confirmed test.

## Beacon 3: request for a scarce tool

On the creator's node:

```sh
printf 'Нужен открытый инструмент локального поиска по тегам и авторам.\n' > request.txt
void request publish request.txt --tag genesis
```

The second user explicitly opens `void feed --raw --tag genesis` or trusts the author and uses the ordinary `void feed --tag genesis`. He must see the kind 3 event, if the corresponding event is available from a connected peer/relay. A reward and its terms are not implied by the protocol. Completeness of delivery and storage duration are not guaranteed.
