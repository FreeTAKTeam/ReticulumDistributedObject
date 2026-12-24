# Object-Identity owner binding v2

**Candidate for RDO Draft 0.4.** Every RDO object has its own Reticulum Identity. An application given one 16-byte object Destination can discover the object's public key, authenticate a request, and retain a verifiable revision for offline reading. It can also fetch many records at once and check each of them without trusting the sender. This profile specializes §§6 and 10 and replaces [v1](owner-v1.md), which placed many objects under one Twin Identity. The decision is recorded in [RDO-0002](../proposals/RDO-0002-one-identity-per-object.md).

## Derive and resolve a SINGLE Destination

The owner generates one Reticulum Identity for each object, from fresh randomness, and persists it before publication. The app name is `rdo` and the only aspect is `object`. There is no token. Given the object's 64-byte RNS public key (X25519 public key followed by Ed25519 verification key), compute these leftmost byte slices:

```text
identity_hash = SHA256(public_key)[0:16]
name_hash     = SHA256(UTF8("rdo.object"))[0:10] = 3ccd7ba64865b95d8109
destination   = SHA256(name_hash || identity_hash)[0:16]
announce_app_data = (empty)
```

The name is fixed, so one Identity yields exactly one RDO ID. Two objects cannot share an Identity under this profile.

Use the normal signed RNS announce or path response. In RNS the signature covers the concatenation of Destination, public key, name hash, 10-byte random/time field, optional flagged ratchet key, and the complete RNS app-data field on the wire, including any native stamp extension. Enforce the network's admission policy before accepting the binding. The owner publishes no application payload. A receiver that finds one MUST ignore it and MUST NOT treat it as a statement about the object. The object type, owning twin, inventory and current revision are private and absent here. Prefer a path response to a broadcast.

Starting with only the desired Destination, request its path. Validate the **full RNS announce** including Destination and signature. Compare the name hash with the value above, recompute the Destination from the public key, and compare it with the requested Destination. Establish the outbound SINGLE Link with that public Identity, app `rdo` and aspect `object`. A valid announce for another Destination or another name is insufficient. Cache only a verified (Destination, public key) pair. The pair never changes, so it need not expire. A path timeout is retryable.

## Keys

The owning twin holds the private Identity of each object it owns. Holding that key is what makes a twin the owner in this profile.

- Keys MUST be independent. One object's private key MUST NOT be derivable from another object's key or from a shared seed, because that would restore a single point of compromise.
- Keys SHOULD be encrypted at rest and MUST be part of the owner's backup. An object whose key is lost can still be read from replicas, but it cannot be changed or served at its Destination again.
- A replacement key is a new RDO ID. This profile defines no succession from an old ID to a new one.
- A twin identifies itself to others with its own Twin Identity, never with an object's key.

## Revision bytes

All structures below use one RFC 8949 §4.2.1 deterministic CBOR item. Use shortest definite lengths, unsigned integers up to 2^64−1, byte strings, UTF-8 text, arrays, uint-key maps in increasing order, and null only where specified. Reject duplicate keys, trailing bytes, tags, indefinite lengths and unsupported versions. Limit nesting to 12, whole revision to 48 KiB, whole request/result to 64 KiB, and reject lengths above remaining input before allocating. These limits apply at transport ingress too.

The revision encoding is the same as in v1. A revision is the array `[1, object, parent, type, body, signature]`. Object is the 16-byte canonical Destination. Parent is null for genesis or a 32-byte revision digest. Type is the UTF-8 vocabulary IRI. Body is a uint-keyed map defined by the type. For the bootstrap Object/Class an empty map suffices. For Property, keys 0, 1, 2 are source Destination, property type IRI and value; encode a reference as [0, destination] and a typed literal as [1, datatype IRI, lexical text]. For Relationship, keys 0, 1, 2 are source Destination, relationship type IRI and endpoint Destination. Neither body has other keys. The type field of a Property or Relationship MUST be the bootstrap IRI `rdo:Property` or `rdo:Relationship`, and the specialized type, such as `rpp:Contains`, goes in key 1. A node can then recognize, check and index every Relationship without knowing its ontology. Specialized Objects and Classes put their own type IRI in the type field. Fields describing another object carry references and confer no authority over it.

Sign `CBOR(["rdo.revision.v1", 1, object, parent, type, body])` with the Ed25519 private key of **that object's** Identity. The revision ID is SHA-256 of the entire encoded revision, including its 64-byte signature. Verify the object, its key, signature and structure before use. A successor must keep object and type and name the exact accepted predecessor. Retain old bytes. A second genesis, fork or missing predecessor cannot replace an accepted head. On first contact an authenticated owner READ may supply a current signed snapshot as a checkpoint. Record that provenance. A replica retains the verified binding, signed revision and validation time for disconnected reads. It cannot advance the authoritative head.

## Records

A record carries what a receiver needs to check one revision, whoever sent it:

| Structure | Ordered CBOR fields |
|---|---|
| Record | [1, public_key, revision] |

Public_key is the object's 64-byte RNS public key. Revision is the exact signed revision as a byte string. The record does not repeat the RDO ID, which is already in the revision.

To accept a record, a receiver:

1. derives the Destination from public_key and requires it to equal the revision's object field;
2. verifies the revision's signature with the Ed25519 half of public_key;
3. applies the structural checks above.

A valid record proves who wrote the revision. It does **not** prove that the revision is the newest, that the sender owns the object, or that the sender withheld nothing. A receiver that already holds a head for the object applies the successor rule. If the revision is neither that head nor its direct successor, the receiver keeps its head and may READ the object on its own Link. A record received on first contact may be kept as a replica, marked as not confirmed by the owner.

The LXMF replication binding (§16.6) should carry this same record.

## Relationships across twins

A Relationship is an object like any other, so its key, Destination, Link, operations and records are its own. Its source, its destination and the Relationship itself may belong to three different twins. This has the following effects:

- **Reading:** a node reads the Relationship at the Relationship's Destination, and each endpoint at the endpoint's Destination. None of the three owners has to be reachable for a record of the others to be checked.
- **Batches:** one batch may ask for all three. An owner that holds only the source answers null for the other two. A replica node that holds all three answers all three.
- **Changes:** PROPOSE goes to the Relationship's Destination. The caller's authority comes from the policy of the Relationship's owner. Owning an endpoint gives none.
- **Endpoints that change:** a successor may name another source or destination. That is how a Relationship follows an object that has received a new RDO ID (§6.6).
- **Missing endpoints:** a record is accepted whether or not the receiver holds, or can reach, the objects it names.

No request in this profile asks which Relationships name an object. A node can answer that only for the records it holds, under the rules for a local index (§9.5).

## Owner operations

On an established Link to the reconstructed object, identify the initiator with RNS Link identification. Use native Link request path `/rdo/1/op`. Request data and response data are CBOR **byte strings at the RNS API boundary** (pass the encoded bytes once). Service checks the authenticated initiator and actual Link destination. A claimed principal in input cannot authorize a request.

| Structure | Ordered CBOR fields |
|---|---|
| Request | [1, id, object, op, expected, args, expires] |
| Result | [1, id, status, version, value] |

A client creates a random 16-byte id per logical request. Object must equal the receiving Destination, so a Link gives access to operations on one object only. Expires is UTC Unix seconds, with `now < expires <= now + 300` at admission. Expected and version are 32-byte revision digests or null. Result value is null unless specified. Status assignments in order from 0 through 6 are APPLIED, REJECTED, PENDING, STALE, NOT_AUTHORIZED, NOT_FOUND and ERROR. For denial suppress the version and value. Drop undecodable/unidentified traffic. A well-formed unauthorized request gets NOT_AUTHORIZED before existence, version or data are disclosed.

| Op | Preconditions and result |
|---|---|
| 0 READ | Expected and args null. Check read policy. APPLIED returns current digest and exact signed revision bytes as a bstr. |
| 1 PROPOSE | Expected is the current digest. Args is the proposed replacement body map. Owner authorizes the caller and validates the body against the existing type. Only the owner may serialize, sign and commit the successor. APPLIED returns its digest and revision bytes. STALE returns the current digest to an authorized caller. |
| Other | Reject unassigned operations. M2 profiles may register their own Link request paths with typed operations and owner policy. |

Genesis is a local owner publication. Serialize compare-and-swap of the current head, the new immutable revision and the duplicate-request record in one durable transaction. Index requests by (authenticated Identity hash, object, id), store the exact request bytes and result through expiry. After authentication and current authorization, identical retries return the retained result. Different bytes with the same id are REJECTED before execution. Check expiry on retries and refuse new work if replay state cannot be retained. A pending decision may advance once under the same checks. After expiry or an unknown outcome, READ before issuing a fresh proposal. In a race on the same expected head, only one distinct proposal may commit. Offline replicas can queue an intent for later owner authorization.

## Batch reads

A batch read fetches the records of many objects over one Link. It is optional for a node to offer. Use native Link request path `/rdo/1/batch`, with the same byte-string boundary, limits and initiator identification as owner operations.

| Structure | Ordered CBOR fields |
|---|---|
| Batch request | [1, objects] |
| Batch result | [1, records] |

Objects is an array of 1 to 1,024 distinct 16-byte Destinations. Records is an array whose entry *n* answers entry *n* of the request. Each entry is one encoded Record as a byte string, or null.

- **Null** means that this node does not supply that record to this requester. It is the same answer for an unknown object, a record the node does not hold and a record the requester may not read. It says nothing about whether the object exists. The requester can look the object up by its own Destination.
- **A shorter array** means that the node stopped at the 64 KiB result limit. Entries past the end were not considered, and the requester asks for them again. A node MUST answer at least the first entry.
- The node checks read policy for each object separately. It drops undecodable or unidentified requests, and requests that repeat an object or exceed the count.
- The requester accepts each record only after the checks under [Records](#records), and requires its object to be the one requested at that position.
- A batch changes nothing at the node, so it carries no request id or expiry and needs no replay state.

An owner may answer batch requests on the Link of any object it serves. Answering for other objects tells the requester that one node holds them, so an owner that wants to hide this answers null. A node that only holds replicas cannot serve an Object Destination, because it lacks the key. It offers the same path on a SINGLE Destination with app `rdo` and aspect `records`, under its own node Identity. Applications learn that Destination from their own configuration. It is a delivery address, not an RDO ID, and not an owner directory.

PROPOSE is never batched. Each change goes to the object's own Destination.

## Not specified

Nothing in this profile lets a third party verify **which twin** owns an object, or that two objects have the same owner. A receiver can verify only that a revision was signed by the object's key. An application that names an owning twin beside a record is making its own unverified statement. A verifiable form would need a statement signed by both the object's key and the Twin Identity. It is left to a later proposal. For a Relationship this means that a receiver cannot tell from the record whether the owner of an endpoint made the statement or a stranger did.

This profile also has no request for the Relationships that name an object, and no signed way for an owner to state that a Relationship no longer holds. An owner that stops serving a Relationship does not withdraw the copies that others keep.

## Qualification

The [vectors](../vectors/owner-v2.json) use public synthetic keys, one Identity per object. Reconstruct every address and signed binding from the public inputs, including independent Property and Relationship addresses and three example M2 objects. JSON diagnostic values use decimal keys for uint-keyed maps and strings of the form `h'00ff'` for bytes. The other strings are text. `announce_packet_hex` contains a complete unstamped, unratcheted RNS packet, including header and Destination. The authenticated editor and reader are distinct from every object. Each operation case starts afresh with the named head and any indicated retained result. The `relationships` section has a Relationship whose source, destination and owner belong to three twins, a second one in the opposite direction, a Property of a Relationship, badly formed bodies, the expected local index before and after an endpoint changes, batches and operations. Check the semantic request, response and revision bytes as well as the rejection cases. The fixture labels do not enter the address. A consumer can use the following harness contract in either language:

1. Feed raw announce bytes and a separately supplied expected Destination to the native RNS validator. Reconstruct an outbound Destination with the recovered public Identity.
2. Start an owner with the supplied genesis head and policy. Process each case from its specified initial state. Check status, digest, signature and the number of committed revisions. Repeated or rejected requests must preserve the expected head.
3. Check every record case, then answer each batch request from the listed holdings and read policy. Compare the result bytes.
4. For **network qualification**, repeat over a clean two-process link in both Python-owner/Rust-client and Rust-owner/Python-client directions. Start each client with only the Destination and no cached path. Capture hash-only lookup, identified READ, authorized proposal, foreign denial, stale write, lost-response retry after restart and offline replica read after stopping the owner. Serve one batch from the owner and one from a replica node. Repeat with stamped path requests, announces and Link establishment against an enforcing peer using the RNS matrix in [Fabric #768](https://github.com/FreeTAKTeam/LXMF-rs/issues/768). Record software revisions and results. Packet and byte agreement alone covers only the offline portion of this gate.

### Offline Rust harness entry point

For each lookup vector, pass the decoded packet and the separately supplied 16-byte wanted address to the following check. `rns_core` is Fabric's `reticulum-rs-core` library. This is the offline part of the harness; the two-process test above also has to retrieve the signed bytes from a path response.

```rust
use rns_core::destination::{new_out, DestinationAnnounce};
use rns_core::packet::Packet;

fn matches_object(raw: &[u8], wanted: &[u8]) -> bool {
    let Ok(packet) = Packet::from_bytes(raw) else { return false };
    let Ok(info) = DestinationAnnounce::validate(&packet) else { return false };
    let recovered = new_out(info.destination.desc.identity, "rdo", "object");
    recovered.desc.name.as_name_hash_slice() == info.destination.desc.name.as_name_hash_slice()
        && recovered.desc.address_hash.as_slice() == wanted
        && packet.destination.as_slice() == wanted
}
```

[RDO #1](https://github.com/FreeTAKTeam/ReticulumDistributedObject/issues/1) owns this gate. RPP pins v1 at a fixed commit and needs its own change to move to this binding.
