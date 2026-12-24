# RDO-0002: One Reticulum Identity per object

Status: Accepted architectural decision\
Decision date: 2026-12-24\
Specification revision: 0.4-draft\
Wire binding: [Owner binding v2](../profiles/owner-v2.md), candidate

## Problem

RDO describes objects that can be anywhere and that stand on their own. Drafts 0.2 and 0.3 gave them separate addresses but not separate identities: many objects sat under one Twin Identity and were told apart by a token in the Destination name.

That has three effects that RDO does not want:

- One stolen key gives control over every object of a twin.
- Replacing that key changes the RDO ID of every object of the twin at once.
- Objects are independent in the model, but not in the cryptography.

## Decision

Every Object, Class, Property and Relationship instance has its own Reticulum Identity. The owning twin holds the private keys. The normative requirements are in [SPECIFICATION.md](../SPECIFICATION.md), Sections 5, 6 and 17.

The Destination name is fixed as `rdo.object`, as in Draft 0.1. A token is no longer needed, because the key already makes the address unique. A fixed name also makes sharing a key impossible: one Identity gives exactly one RDO ID.

A Link to one object gives access to operations on that object only. No Link, session or key speaks for all objects of a twin.

Moving many objects does not need a shared Link with special rights. A revision is signed by its object's key, and the RDO ID is a hash of the public key. A record that carries both can be checked by anyone, whoever sent it. The binding adds a batch read built on this.

## Alternatives considered

| Alternative | Why not |
| --- | --- |
| Keep one shared Twin Identity | Contradicts the decision. A loss or theft of one key affects everything the twin owns. |
| One Identity per object, and keep the token | It works, and the object benchmark ran that way. But the token adds nothing, costs 19 bytes in every announce, and would still let two objects share a key. |
| Derive object keys from one twin seed | Easier to back up, but one stolen seed exposes every object again. |
| One Link that accepts requests for any object of the twin | The Link proves only the key of the Destination it was opened to. It cannot act for objects with other keys. |

## Compatibility effects

This is a breaking change to a binding that was still a candidate. An object has a different RDO ID under v1 and v2, and there is no automatic mapping between them. Owner binding v1 stays in the repository, marked as replaced.

These stay the same: the revision encoding and its signature input, the request and result encoding, the `/rdo/1/op` path, statuses, replay rules, limits and the M3 vocabulary.

Every Property and Relationship that names a moved object has to be published again with the new RDO ID. Where the object and the Relationship have different owners, those owners have to exchange the new IDs first. Section 6.6 of the specification has the rules.

Known users of v1 are `rdo-core` and `rpp-core` in Fabric and the RPP specification, which pins v1 at a fixed commit. Each needs its own change.

## Security effects

- A compromised object key affects one object, provided keys are independent and not all exposed together.
- The owner now stores and backs up one key per object. That is 64 bytes each, or about 51 MB for 800,000 objects.
- An address no longer shows that two objects have the same owner. This is better for privacy. It also means that a receiver cannot verify which twin owns an object. This weighs most on Relationships. Under v1, a shared Identity showed that a Relationship and its source had the same owner. Under v2, a Relationship by the source's owner and one by a stranger look alike.
- A valid record is not proof that it is current. A sender can hold back newer revisions or whole records. A receiver that needs the current state reads the object on its own Link, and the owner answers STALE to a change based on an old version.
- A batch answer gives the same null for unknown, not held and not permitted, so it does not reveal which objects exist.

## Cost

One Reticulum Identity per object makes little difference to speed. In a loopback test on 22 December 2026 with stamps off, 1,000 objects with their own Identities were created, announced and delivered in 2.05 s, and in 1.96 s with one shared Identity. Those runs still carried the token. Batch reads have not been measured.

## Details left open

- Asking an object, or a replica node, which Relationships name it. Draft 0.3 had no such request either.
- A signed statement that an object, such as a Relationship, no longer holds.
- Verifiable evidence of the owning twin. A statement signed by both the object's key and the Twin Identity is the likely form.
- Succession from a lost or stolen key to a new RDO ID.
- Batch writes. Each change goes to the object's own Destination.
- The LXMF replication encoding, which should reuse the record.
