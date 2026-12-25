# VoidNet

VoidNet is an open decentralized P2P protocol and a local CLI client `void` for publishing, discovering, and connecting code, data, and services. Clients exchange events directly and through independent relays; neither the creator nor any single operator controls the whole network. Data is separated from interfaces and local filters, and development may be done by hand or with AI. The protocol has no built-in token, fees, or creator privileges.

**Status: MVP documentation draft, not an implementation.** There is no finished client, release, deployed reference relay, or verified image here. Commands are a target interface; examples are not test results. Full anonymity, delivery, eternal storage, and the safety of arbitrary code are not guaranteed.

## First run — after the MVP release

Base client: a single self-contained `void` file (`void.exe` on Windows), with no external dependencies for keys, network, relay, reading, publishing, inspect, and trust. **Safely running others' modules additionally requires a prepared container engine, a suitable Linux environment, and a verified image**; the absence of the required mechanisms results in an error rather than host execution. Details in the [sandbox](docs/04-sandbox-security.md).

1. Download the binary from a future verified release and check the published signatures and checksum. No release is published yet.
2. Run `void init`, add a verified address of a compatible relay or direct peer to the configuration, and start `void up`.
3. In another terminal run `void feed`. By default the “Circle of Trust” lens applies. Until you have directly trusted contacts, the client reports this and offers to explicitly open the raw feed via `void feed --raw`; own events are still included in the lens.

There are no real bootstrap addresses or download links yet. Network access without registration is not the same as anonymity. First-run speed depends on download, setup, and network; 60 seconds is not guaranteed.

## Documentation

1. [Vision and invariants](docs/01-vision-and-physics.md)
2. [Architecture](docs/02-architecture.md)
3. [Protocol draft](docs/03-protocol-spec.md)
4. [Sandbox](docs/04-sandbox-security.md)
5. [CLI](docs/05-cli-reference.md)
6. [The three beacons](docs/06-genesis-guide.md)
7. [Roadmap](docs/07-mvp-roadmap.md)

The wire rules from the specification take precedence over illustrative examples. License: [MIT](LICENSE).

## Donations and support

Support is voluntary and grants no privileges; fees of the chosen payment network are possible. There are no verified creator addresses yet, including for the Genesis profile and `void about`.

| Network | Creator address |
| --- | --- |
| USDT TRC20 | Not provided |
| USDT TON | Not provided |
| BTC | Not provided |

Do not send funds before publication and independent confirmation of the addresses. [FUNDING.yml](FUNDING.yml) is an informational file, not a payment integration.
