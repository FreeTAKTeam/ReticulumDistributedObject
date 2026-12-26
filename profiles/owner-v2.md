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

The revision encoding is the same as in v1. A revision is the array `[1, object, parent, type, body, signature]`. Object is the 16-byte canonical Destination. Parent is null for genesis or a 32-byte revision digest. Type is the UTF-8 vocabulary IRI. Body is a uint-keyed map defined by the type. In a [withdrawal](#withdrawal) it is an array or null instead. For the bootstrap Object/Class an empty map suffices. For Property, keys 0, 1, 2 are source Destination, property type IRI and value; encode a reference as [0, destination] and a typed literal as [1, datatype IRI, lexical text]. For Relationship, keys 0, 1, 2 are source Destination, relationship type IRI and endpoint Destination. Optional key 3 is the role of the source and optional key 4 the role of the endpoint. A role is a text string of 1 to 128 bytes in UTF-8, and SHOULD be in Unicode Normalization Form C. Leave the key out when there is no role: null and empty text are invalid. Compare roles byte for byte. Neither body has other keys. The type field of a Property or Relationship MUST be the bootstrap IRI `rdo:Property` or `rdo:Relationship`, and the specialized type, such as `rpp:Contains`, goes in key 1. A node can then recognize, check and index every Relationship without knowing its ontology. Specialized Objects and Classes put their own type IRI in the type field. Fields describing another object carry references and confer no authority over it.

Sign `CBOR(["rdo.revision.v1", 1, object, parent, type, body])` with the Ed25519 private key of **that object's** Identity. The revision ID is SHA-256 of the entire encoded revision, including its 64-byte signature. Verify the object, its key, signature and structure before use. A successor must keep object and type and name the exact accepted predecessor. Retain old bytes. A second genesis, fork or missing predecessor cannot replace an accepted head. On first contact an authenticated owner READ may supply a current signed snapshot as a checkpoint. Record that provenance. A replica retains the verified binding, signed revision and validation time for disconnected reads. It cannot advance the authoritative head.

## Records

A record carries what a receiver needs to check one revision, whoever sent it:

| Structure | Ordered CBOR fields |
|---|---|
| Record | [1, public_key, revision] or [1, public_key, revision, owner_statement] |

Public_key is the object's 64-byte RNS public key. Revision is the exact signed revision as a byte string. The record does not repeat the RDO ID, which is already in the revision. Owner_statement is an encoded [owner statement](#owner-statements) as a byte string. A holder adds it only when it has one and the requester may learn the owner.

To accept a record, a receiver:

1. derives the Destination from public_key and requires it to equal the revision's object field;
2. verifies the revision's signature with the Ed25519 half of public_key;
3. applies the structural checks above;
4. if there is an owner statement, verifies it for the same object and public key, and rejects the whole record if that fails.

A valid record proves who wrote the revision. It does **not** prove that the revision is the newest, that the sender owns the object, or that the sender withheld nothing. A receiver that already holds a head for the object applies the successor rule. If the revision is neither that head nor its direct successor, the receiver keeps its head and may READ the object on its own Link. A withdrawal is the exception, described below. A record received on first contact may be kept as a replica, marked as not confirmed by the owner.

The LXMF replication binding (§16.6) should carry this same record.

## Withdrawal

A withdrawal is a revision whose body is not a map. It is signed like any other revision. Parent is required, so a genesis revision cannot be a withdrawal. Type is the type of the object, and it decides the body:

| Type | Body of the withdrawal |
|---|---|
| `rdo:Relationship`, `rdo:Property` | An array of the 16-byte Destinations that the object has named, at least one, each once, in increasing order compared as bytes |
| Any other type | Null |

An object names a Destination when it is the source or the endpoint of a Relationship, the source of a Property, or the value of a Property that is a reference. The array MUST contain every Destination that the parent names. It SHOULD also contain every one that only earlier revisions named, because an old copy of such a revision may still be in circulation. An owner may leave an earlier one out when readers of the withdrawal must not learn of it, or when the array would not fit the 48 KiB limit.

A receiver rejects any other combination of type and body, an empty array, an entry of another length, and entries that repeat or are out of order. Null for a Relationship or Property is therefore invalid.

No revision may name a withdrawal as its parent. The owner commits none, and a receiver rejects one. A receiver accepts a valid withdrawal whatever revision it holds, also when it holds none, lacks the revisions in between, or holds one that names a Destination missing from the array. From then on it ignores every other revision of that object.

The array tells a node which objects the withdrawal is about. It is not a statement about them. A node that holds an earlier revision removes the index entries of that revision, and it makes no entries from the array. Batch reads, READ and offers carry a withdrawal like any other head. A lookup does not return it.

## Owner statements

| Structure | Ordered CBOR fields |
|---|---|
| Owner statement | [1, object, twin_public_key, issued, object_signature, twin_signature] |

Twin_public_key is the 64-byte RNS public key of the Twin Identity, and issued is UTC Unix seconds. Both signatures are Ed25519 over `CBOR(["rdo.owner-statement.v1", 1, object, twin_public_key, issued])`, the first with the key of the object's Identity and the second with the Twin Identity.

To accept a statement, a receiver needs the object's public key. It derives the Destination from that key and requires it to equal object, then verifies both signatures. The twin is identified by its public key. A name for it comes from the application.

A statement holds for the object, not for one revision, so it is made once. An owner whose Twin Identity is replaced issues a new one. If a receiver holds valid statements that name different twins, the one with the later issued time counts, and with equal times the owner is unknown. A statement cannot be recalled from those who hold it.

Two objects have the same owner when valid statements for both name the same twin public key. If either statement is missing, the answer is unknown, not no.

## Relationships across twins

A Relationship is an object like any other, so its key, Destination, Link, operations and records are its own. Its source, its destination and the Relationship itself may belong to three different twins. This has the following effects:

- **Reading:** a node reads the Relationship at the Relationship's Destination, and each endpoint at the endpoint's Destination. None of the three owners has to be reachable for a record of the others to be checked.
- **Batches:** one batch may ask for all three. An owner that holds only the source answers null for the other two. A replica node that holds all three answers all three.
- **Changes:** PROPOSE goes to the Relationship's Destination. The caller's authority comes from the policy of the Relationship's owner. Owning an endpoint gives none.
- **Endpoints that change:** a successor may name another source or destination. That is how a Relationship follows an object that has received a new RDO ID (§6.6).
- **Missing endpoints:** a record is accepted whether or not the receiver holds, or can reach, the objects it names.
- **Same endpoints:** several Relationships may have the same source, destination, type and roles. They are different objects, and each keeps its own history.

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
| 2 WITHDRAW | Expected is the current digest. Args is null. Owner authorizes the caller separately from PROPOSE, then takes the body of the withdrawal from the revisions it has retained, signs it and commits it. The caller has no say in the body. APPLIED returns its digest and revision bytes. STALE as for PROPOSE. |
| Other | Reject unassigned operations. M2 profiles may register their own Link request paths with typed operations and owner policy. |

Genesis is a local owner publication. Serialize compare-and-swap of the current head, the new immutable revision and the duplicate-request record in one durable transaction. Index requests by (authenticated Identity hash, object, id), store the exact request bytes and result through expiry. After authentication and current authorization, identical retries return the retained result. Different bytes with the same id are REJECTED before execution. Check expiry on retries and refuse new work if replay state cannot be retained. A pending decision may advance once under the same checks. After a withdrawal, READ returns the withdrawal, identical retries return the retained result, and any new PROPOSE or WITHDRAW that names it as expected is REJECTED. After expiry or an unknown outcome, READ before issuing a fresh proposal. In a race on the same expected head, only one distinct proposal may commit. Offline replicas can queue an intent for later owner authorization.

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

PROPOSE and WITHDRAW are never batched. Each change goes to the object's own Destination.

## Lookup

A lookup returns the records that refer to one object. It is optional for a node to offer. Use native Link request path `/rdo/1/references`, on the same Links and with the same byte-string boundary, limits and initiator identification as batch reads.

| Structure | Ordered CBOR fields |
|---|---|
| Lookup request | [1, object, ends, type, role, after] |
| Lookup result | [1, records, next] |

Object is the 16-byte Destination that the wanted records name. Ends is the sum of one or more of these values:

| Value | A record matches when object is |
|---|---|
| 1 | the source of a Relationship |
| 2 | the destination of a Relationship |
| 4 | the source of a Property |
| 8 | the value of a Property |

Type is null or the relationship or property type IRI in body key 1. Role is null or the role that **the requested object** has at the matching end: body key 3 at a source, key 4 at a destination. With a role, only Relationships match. A record matches when one and the same end satisfies ends and role, and the type fits. After is null on the first request.

- The node considers the accepted head of each record it holds, checks read policy for each one, and leaves out what the requester may not read. It does not say that it left something out.
- Records is an array of encoded Records as byte strings, in increasing order of their own RDO ID compared as bytes. Each appears once, also when it names the object at both ends. With after set, only records with a greater RDO ID are returned.
- The node may stop at any point after the first match, and MUST stop at 1,024 records or the 64 KiB result limit. Next is the RDO ID of the last returned record if more matches remain that the requester may read. Otherwise next is null. The requester repeats the request with next as after.
- An empty array with a null next is the answer when the node has no match, does not know the object, or may not disclose any of it. The three look alike.
- Pages are not a snapshot. Records may change between requests.
- Drop undecodable or unidentified requests, and requests with ends 0 or above 15, an empty role or a role over 128 bytes.
- The requester accepts each record only after the checks under [Records](#records), and ignores one that does not match its request.

A lookup changes nothing at the node, so it carries no request id or expiry.

## Offers

An offer hands records to a node that may want to answer lookups with them. It is optional for a node to accept offers. Use native Link request path `/rdo/1/offer`, on the same Links and with the same byte-string boundary, limits and initiator identification as batch reads.

| Structure | Ordered CBOR fields |
|---|---|
| Offer request | [1, records] |
| Offer result | [1, answers] |

Records is an array of 1 to 1,024 encoded Records as byte strings. Answers is an array of the same length. Entry *n* is 0 if the node holds this revision or a later one of that object when it answers, and 1 if it does not keep the record. The node gives no reason for a 1.

- The node handles the records in order and verifies each one as under [Records](#records). It decides by its own policy whom it accepts offers from and how many it keeps. It SHOULD keep only records that name an object it serves, or that follow a record it already holds.
- A withdrawal whose array contains an object that the node serves names that object. The node SHOULD keep it even when it holds no earlier revision, because an old copy may arrive later and would otherwise bring the Relationship or Property back. It counts towards the node's limits like any other record. Every other revision of the same object counts as an earlier one.
- The sender need not own the records, because each one can be checked on its own.
- By offering its own record, an owner allows the node to return it, with any owner statement in it, to requesters that may read the object it names. An owner that does not want that does not offer the record. A sender that is not the owner offers only what its sharing policy allows.
- An answer of 0 is not agreement with the record, and it is not a replication receipt (§16.4).
- Repeating an offer is harmless, so it needs no request id or expiry. After a lost answer the sender offers again.
- An offer never creates or changes an object that the node owns. A record of an object whose key the node itself holds gets answer 1 unless the node already has that revision.

An owner offers a Relationship or Property on the Link of each object it names, after publication and after each committed change or withdrawal. For a withdrawal these are the objects in its array. A node that cannot be reached is offered the current head later. If the answer is then 1, the node may lack a revision in between, so the owner MAY offer the retained revisions again in order. A withdrawal never needs this.

## Not specified

This profile does not define succession from a lost key to a new RDO ID, a way to recall an owner statement, or multiplicity, navigability and aggregation for the ends of a Relationship. A lookup covers one object at one node. Following Relationships over several objects or nodes is left to the application.

## Qualification

The [vectors](../vectors/owner-v2.json) use public synthetic keys, one Identity per object. Reconstruct every address and signed binding from the public inputs, including independent Property and Relationship addresses and three example M2 objects. JSON diagnostic values use decimal keys for uint-keyed maps and strings of the form `h'00ff'` for bytes. The other strings are text. `announce_packet_hex` contains a complete unstamped, unratcheted RNS packet, including header and Destination. The authenticated editor and reader are distinct from every object. Each operation case starts afresh with the named head and any indicated retained result. The `relationships` section has a Relationship whose source, destination and owner belong to three twins, a second one in the opposite direction, a Property of a Relationship, badly formed bodies, the expected local index before and after an endpoint changes, batches and operations. The [relationship vectors](../vectors/relationships-v2.json) use the same key rule. They cover roles, several Relationships between the same two objects, withdrawal, owner statements, lookup and offers. Among them is a node that receives a withdrawal first and old copies afterwards. Check the semantic request, response and revision bytes as well as the rejection cases. The fixture labels do not enter the address. A consumer can use the following harness contract in either language:

1. Feed raw announce bytes and a separately supplied expected Destination to the native RNS validator. Reconstruct an outbound Destination with the recovered public Identity.
2. Start an owner with the supplied genesis head and policy. Process each case from its specified initial state. Check status, digest, signature and the number of committed revisions. Repeated or rejected requests must preserve the expected head.
3. Check every record case, then answer each batch request from the listed holdings and read policy. Compare the result bytes.
4. For **network qualification**, repeat over a clean two-process link in both Python-owner/Rust-client and Rust-owner/Python-client directions. Start each client with only the Destination and no cached path. Capture hash-only lookup, identified READ, authorized proposal, foreign denial, stale write, lost-response retry after restart and offline replica read after stopping the owner. Serve one batch from the owner and one from a replica node. Offer a Relationship to the nodes that serve both of its ends, find it with a lookup that starts from one end's address only, withdraw it, and check that both nodes stop returning it. Publish and withdraw a second Relationship while one of the two nodes is down, offer that node only the withdrawal and then an old copy, and check that it does not return the Relationship. Repeat with stamped path requests, announces and Link establishment against an enforcing peer using the RNS matrix in [Fabric #768](https://github.com/FreeTAKTeam/LXMF-rs/issues/768). Record software revisions and results. Packet and byte agreement alone covers only the offline portion of this gate.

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
