# MVP roadmap

This is a plan, not a readiness report: there is no client, release, working reference relay, or verified runtime profile yet. The DoD includes documented contracts and real checks; claims of success are made only on the basis of their results.

## Sprint 1: keys, CLI, and SQLite

Go 1.22+, Ed25519, init, key protection, a self-contained binary for basic functions, SQLite/WAL and migrations, `up` and local IPC. DoD: generation, key ACL, IPC protection, second-`up` lock, DB save and recovery tests; builds without external libraries for the target OS are verified in clean environments. Platforms that fail verification are not declared supported.

## Sprint 2: network and PoW

WSS relay and direct peer by known address and pinned TLS; SOCKS5-only, pagination, subscriptions, reconnect, PoW, and strict parser. DoD: two independent nodes exchange events directly without a relay and through a relay; negative tests for TLS, DNS/proxy bypass, NAT unreachability, overflow, and rejections. Real positive and negative test vectors are published and verified by a second independent implementation. PoW measurements across devices are published as measurements, not guarantees. Ordinary Nostr compatibility is not claimed.

## Sprint 3: publish, lenses, and storage

User publishing of kind 0–4, inspect, fork with and without parent, id/author search, cache and pin, one-hop circle of trust, block and assertion revocation. DoD: with no direct contacts the client offers `--raw`, block has priority, parsing of incomplete and reordered history does not pass it off as complete; verified are local save, deadline, cancellation, late OK and delivery errors, the local feed/live transition, pagination, identical timestamps, eviction, pin, and a full disk. `dep` is out of the MVP.

## Sprint 4: execution and the three beacons

Linux-first rootless OCI, fail-closed, verified concrete permissions and `pipe`, cross-platform builds of the base client. Before declaring DoD: a signed image and an operator instruction are prepared; tested are protection of objects from links and races, network filtering and the absence of SOCKS5 bypass, binding of the immutable image, absence of host FS/environment/network by default, IPC, stdin/TTY, untrusted output, failures and recovery, consents, ACL, resource limits, and an unavailable runtime. From two independent nodes the three beacons are performed — signal, real exchange of two scripts in separate sandboxes, and user publication of a request; output and exit status are checked. Test results are published with environment and limits. `run` on Windows/macOS is not claimed without separate verification.

Before freeze, a draft change is recorded and consistently reflected in the spec, examples, and vectors; after freeze, an incompatible change requires a new profile and migration strategy. A release is not considered safe only because the documentation is written.
