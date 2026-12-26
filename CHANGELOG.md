# Changelog

## 0.4 - Draft

- Accepted [RDO-0002](proposals/RDO-0002-one-identity-per-object.md): every RDO object has its own Reticulum Identity. No two objects share a key, and no key speaks for all objects of a twin.
- Replaced the shared-Twin-Identity address binding with the fixed name `rdo.object` under each object's own Identity. Removed the token and the announce application payload.
- Defined self-verifying records and optional batch reads, so that records of many objects can travel over one Link while changes still go to each object's own Destination.
- Added key handling rules, and stated what remains undefined: key succession, and verifiable evidence of which twin owns an object.
- Stated how Relationships behave when source, destination and owner belong to different twins: who may change them, how a local index of references is kept, and what happens to references when an RDO ID changes. The offline vectors cover it.
- Fixed the type field of Property and Relationship revisions to the bootstrap IRI. The specialized type goes in the body, as the vectors already did.
- Accepted [RDO-0003](proposals/RDO-0003-relationship-roles-and-lookup.md) for Relationships:
  - an optional role on each end, as in UML;
  - any number of Relationships between the same two objects, each with its own RDO ID and owner;
  - a lookup for the records that name an object, and offers that tell a node about them;
  - withdrawal, a signed final revision for any object (see RDO-0004 below for its body);
  - owner statements, signed by the object's key and the Twin Identity.
- Published [relationship vectors](vectors/relationships-v2.json).
- Added [RDO-0004](proposals/RDO-0004-withdrawal-names-objects.md): the withdrawal of a Relationship or Property names the objects that it named before. A node that missed both the publication and the withdrawal can then keep the withdrawal, and an old copy no longer brings the Relationship back. This changes the bytes of these withdrawals. The earlier form, with null in place of the body, is now invalid for them.
- Asked forwarding nodes to search for unknown paths, which hash-only lookup needs.
- Published [owner binding v2](profiles/owner-v2.md) and its [offline vectors](vectors/owner-v2.json). Owner binding v1 is kept for reference and marked as replaced.

Draft 0.4 is **not compatible** with the Draft 0.2 and 0.3 binding. The same object has a different RDO ID under each. The request and result encodings and the `/rdo/1/op` path are unchanged. The revision encoding is unchanged except for two optional role keys and the body of a withdrawal, which is an array or null. The M3 vocabulary keeps its four classes and gains two role terms.

## Owner binding v1 — design candidate

- Specified signed token recovery, owner operations, replay handling and immutable revision succession for the core binding. Published [offline vectors](vectors/owner-v1.json) and the [Python/Rust network acceptance procedure](profiles/owner-v1.md).

## 0.3 - Draft - 2026-11-10

- Accepted [RDO-0001](proposals/RDO-0001-selective-lxmf-replication.md): selective replication for one user's computers on different networks.
- Added per-peer record selections and persistent local copies that remain readable while the authoring twin is offline.
- Selected existing LXMF direct/propagated delivery and propagation nodes as the initial application's carrier; added no new propagation protocol.
- Kept device LXMF delivery addresses separate from canonical RDO Object Destinations and preserved each record's identity, ownership and version.
- Required complete selected record revisions, per-recipient delivery state, safe retries and application receipts after durable acceptance.
- Distinguished local queues, propagation custody, recipient delivery and local replica acceptance; retained incomplete-delivery reporting and explicit attachment availability.
- Preserved single-owner authoritative writes, first-class Property/Relationship records, the Draft 0.2 address binding and LXMF-independent core RDO/RPP.
- Corrected stale operative Draft 0.1 references and the obsolete per-object private-Identity migration wording.

The M3 vocabulary is unchanged. Exact replication encoding, discriminator, authentication binding, version succession and interoperability vectors remain pending; `rdo.replication.v1` is only an illustrative identifier.

## 0.2 - Draft

- Recast RDO as a distributed M3 over Reticulum; added ontology/rdo-core.ttl.
- Defined rdo:Object, rdo:Class, rdo:Property and rdo:Relationship, with the latter three inheriting Object.
- Made each Property and Relationship instance a separate owned/addressable object instead of an embedded field or edge.
- Distinguished one owning Twin Identity from multiple Reticulum Object Destinations.
- Introduced a shared-Identity Destination naming profile with signed aspect-token recovery; Python/Rust interoperability testing is still required.
- Kept one Destination hash as the sole canonical RDO ID and retained single-owner mutation.
- Separated structural correctness from epistemic truth assessment.
- Reclassified RPP as an optional M2 ontology atop RDO; bulk bytes remain on RNS Resources.
- Preserved nonowner request routing, duplicate handling, stale-version protection and offline behavior.

Draft 0.2 changes the proposed Reticulum binding; it does not claim compatibility with the untagged Draft 0.1 profile.

## 0.1 - Draft

Initial published draft. Later refined single-owner rules, Reticulum destination-hash identity, remote requests and disconnected behavior. The original draft used a distinct Reticulum Identity per object and fixed destination name rdo.object.
