# RDO-0004: A withdrawal names the objects it concerns

Status: Proposed. It is accepted when this text is merged.\
Date: 2026-12-26\
Specification revision: 0.4-draft\
Wire binding: [Owner binding v2](../profiles/owner-v2.md), candidate

## Problem

[RDO-0003](RDO-0003-relationship-roles-and-lookup.md) made a withdrawal a revision without a body, so it named no object. A node keeps an offered record when the record names an object that the node serves, or when it follows a record that the node holds. The following case failed:

1. Twin C publishes a Relationship from X to Y and later withdraws it. The node that serves X is away the whole time.
2. The node returns and is offered the withdrawal. It never held the Relationship, and the withdrawal does not mention X, so the node does not keep it.
3. Somebody else offers an old copy of the Relationship. The copy is valid and names X, so the node keeps it and returns it in lookups.

The Relationship is back, although its owner withdrew it. The gap was found while implementing Draft 0.4.

## Decision

The body of the withdrawal of a Relationship or Property is an array of the objects that it has named. The withdrawal of any other object keeps null. The normative text is in [SPECIFICATION.md](../SPECIFICATION.md), Sections 9.5 and 10.6, and in the profile under Withdrawal and Offers.

| Question | Choice | Reason |
| --- | --- | --- |
| Which objects, when the ends changed? | Those of the last revision always. Those of earlier revisions too, unless the owner has a reason to leave one out. | An old copy may be of any revision. If a Relationship moved from Y to Z and the withdrawal named only Z, the same gap would stay open at the node that serves Y. |
| A Property | Its source, and its value if that is a reference | These are the objects under which a lookup finds it. |
| An object that names none | Null, as before | Nobody finds it through another object, so a node holds it only because it asked for that RDO ID. The node then knows that the withdrawal matters. |
| Array or map? | Array | A normal body is always a map. A reader that does not know this form rejects it and cannot take it for a normal revision. |
| Roles and type of the Relationship | Left out | A node needs neither to decide whether the withdrawal concerns it. |
| The array lacks an object that a held revision names | The withdrawal still counts | The signature makes it final. Refusing it would keep a withdrawn Relationship alive. |

## Alternatives considered

| Alternative | Why not |
| --- | --- |
| Offer the last revision again, together with the withdrawal | It needs no new format, and it works for an owner that has kept its history. A node that relays the withdrawal may no longer have the old revision, while old copies can come from anyone. It also sends out the content that was withdrawn. |
| Keep every withdrawal, also one that cannot be placed | Anyone can create any number of valid withdrawals of objects that nobody has heard of. The node could not tell which ones to drop. |
| Name only the two last ends | See the first row above. |
| Name hashes of the objects | The nodes that receive a withdrawal are the ones that serve those objects, and earlier revisions show the same RDO IDs. |

## Compatibility effects

- A withdrawal of a Relationship or Property in the RDO-0003 form is invalid. The owner of such an object signs the withdrawal again, in the new form and with the same parent. No released version of LXMF-rs can create the old form. Its main branch can, since 25 December 2026.
- An implementation of RDO-0003 rejects the new form as malformed. It then keeps showing the Relationship, so all nodes of a network need to change together.
- The withdrawal of other objects, all other revisions, and all requests and results keep their format. All bytes in [owner-v2.json](../vectors/owner-v2.json) stay the same. In [relationships-v2.json](../vectors/relationships-v2.json) only the withdrawal and the cases that carry it change.
- The binding is still a candidate, so the version numbers stay the same, as they did for RDO-0003.

## Security effects

- **Storage:** a stranger can create withdrawals that name an object, as they already can with Relationships. The same limits and the same choice of accepted senders apply. A withdrawal that names no served object is still not kept.
- **Disclosure:** a withdrawal shows the RDO IDs of all listed objects to everyone who may read it. For the last two ends this is what the Relationship showed. An earlier end may be new to a reader. The owner can leave it out, and the gap then stays open for the node that serves it.
- **Lost by the node:** a node that drops a withdrawal, for example to free space, can take an old copy again.

## Cost

A withdrawal grows by about 17 bytes for each object. With two ends the revision has 211 bytes instead of 177.

## Details left open

A node that missed both the publication and a **change** of a Relationship can still take an old copy, if the change moved the Relationship away from the object that it serves. The profile already lets the owner offer the retained revisions again in order when the node answers 1. This proposal does not change that.
