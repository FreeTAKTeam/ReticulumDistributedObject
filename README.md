# Reticulum Distributed Objects (RDO)

**Status: Draft 0.4.** Distributed meta-metamodel (M3) with optional selective replication over LXMF.

RDO defines a small distributed ontology over the Reticulum Network Stack. Its foundational classes are **Object**, **Class**, **Property** and **Relationship**. Every independently published instance of these classes has its own Reticulum Identity and SINGLE Destination, one canonical identifier (the Destination hash), and one owning twin.

- Properties and relationships are full, separately addressable RDO objects, never embedded authoritative fields or edges.
- A twin owns an object by holding that object's private key. No two objects share a key, so a lost or stolen key affects one object.
- A signed revision and the object's public key form a record that anyone can check against the RDO ID. Many records can travel over one Link, from the owner or a replica.
- A Relationship has explicit source, destination and semantic type, even when those endpoint objects belong to other twins. Each end may have a role, as in UML.
- Several Relationships may exist between the same two objects, each with its own identity, roles and owner.
- A node can ask which Relationships name an object. An owner can withdraw a statement, and can prove which twin made it.
- Several twins can independently describe the same external fact; truth and evidence assessment belong to an optional **epistemic layer**, not RDO.
- A foreign twin can reference, retain replicas and request operations but cannot commit changes to objects it does not own.
- RDO provides the M3 type/operation basis for M2 ontologies such as **RPP**, **DAF** and **R3AKT**.
- Bulk content transfer uses Reticulum Resources. RDO does not reinvent file transfer.

Read the [normative specification](SPECIFICATION.md) and the [Turtle M3 vocabulary](ontology/rdo-core.ttl).

The [reference implementation design](reference_Implementation.md) records the Rust application's UI style, REM-inspired peer selection and division of responsibilities.

The [Codex UI comparison prompt](prompts/ui-comparison-codex.md) defines an experiment in this repository comparing Rune, egui/eframe and the reused Dafrion Electron/React impact view.

[RPP](https://github.com/FreeTAKTeam/rpp-spec) is an M2 package/file ontology defined on top of RDO, with a Reticulum Resource-based binary transfer mechanism. RDO itself does not depend on RPP.

## Selective replication

The initial use case is one person accessing selected knowledge on Windows, Linux and Raspberry Pi OS computers on different networks. Each device has its own recipient identity and persistent local replica store. The user selects which records go to which peers; distribution need not include the whole graph.

The optional profile reuses LXMF direct delivery and propagation nodes for offline recipients. Messages carry complete revisions of selected records so that a recipient can read them after the authoring computer goes offline. Object, Property and Relationship records retain their separate RDO identities, owners and versions. A peer's LXMF inbox is a delivery address, not an object's canonical RDO ID.

Successful replication requires an application receipt after durable local acceptance. A propagation node holding a message is an earlier delivery milestone. Pending delivery and accepted local records survive application restarts. Replication preserves the existing single-owner write rule, including across devices belonging to the same user.

Core RDO and RPP remain usable without LXMF. The bootstrap ontology keeps the four classes of Draft 0.2 and adds two role terms. Read [RDO-0002](proposals/RDO-0002-one-identity-per-object.md) for the identity decision, [RDO-0003](proposals/RDO-0003-relationship-roles-and-lookup.md) for relationship roles, lookup, withdrawal and owner statements, [RDO-0004](proposals/RDO-0004-withdrawal-names-objects.md) for what a withdrawal names, and [RDO-0001](proposals/RDO-0001-selective-lxmf-replication.md) for the replication decision and the three-computer acceptance scenario.

Implementers can review the [v2 owner binding and qualification procedure](profiles/owner-v2.md) and [signed address, revision, record, batch and operation vectors](vectors/owner-v2.json), with separate [relationship vectors](vectors/relationships-v2.json). They replace the [v1 binding](profiles/owner-v1.md), which put many objects under one Twin Identity. Live hash-only discovery and owner operations between Python and Rust are an open acceptance gate. The optional replication wire identifier and encoding remain a separate specification item.

See [proposals/](proposals/) for the proposal process.
