# Vision and invariants

VoidNet aims to eliminate a single "God button": the protocol's author joins as an ordinary user and has no power to delete others' events or control the whole network. The protocol appoints no global moderator; individual operators may refuse storage and connection. The absence of a single center does not guarantee availability, and key-based pseudonymity does not guarantee anonymity.

## Six laws

1. **No single center.** Nodes communicate directly and through independent WSS relays; SOCKS5 is available as a local setting. The MVP direct path requires a pre-shared reachable address, with no promise of bypassing NAT or network blocks.
2. **Data separate from interfaces.** Verified events may be displayed by different clients and lenses. The open raw feed is chosen explicitly; by default the local circle-of-trust lens applies. Data availability depends on the nodes storing it.
3. **No global names.** An author is identified by pubkey; an event is identified by the SHA-256 id of the signed content. Profile names and address books are local conveniences, not proof of identity.
4. **Computational cost of publication.** The author performs PoW before signing. This raises the cost of mass publishing but does not eliminate spam. The ~0.5–1 s target from the concept needs measurement across devices and is not a guarantee.
5. **Local Web of Trust.** By default, your own events, the events of directly trusted contacts, and the authors those contacts trust per available signed assertions are visible. Local blocking takes priority. There is no global ban and no automatic grant of execution rights; details in the [specification](03-protocol-spec.md#local-trust-policy).
6. **Entropy.** Unrequested unpinned events may be evicted from the limited cache. Pin protects only the local copy under normal cleanup; archival nodes choose their own policy. Eternal storage is not promised.

## Provenance and time

A fork may explicitly point to a parent id via the `parent` tag; publishing a copy without a reference is also allowed. The reference is the author's assertion, not automatic proof of provenance; applicable licenses remain in force. `created_at` is signed by the author but set by their clock: it is not proof of real time or mathematical priority. The hash and signature fix the content and key authorship, but not the human identity, code safety, or legality of use.
