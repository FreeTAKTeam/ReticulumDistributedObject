# RDO-0003: Relationship roles, lookup, withdrawal and owner statements

Status: Accepted architectural decision, encoding for review\
Decision date: 2026-12-24\
Specification revision: 0.4-draft\
Wire binding: [Owner binding v2](../profiles/owner-v2.md), candidate

## Problem

Relationships are separate objects with their own owners. That leaves four questions that Draft 0.4 did not answer after [RDO-0002](RDO-0002-one-identity-per-object.md):

- **As what?** A Relationship names two objects and a type, but not what each object is in it. When several Relationships join the same two objects, the type alone may not tell them apart.
- **Which ones?** An object does not know what points at it, so nobody can go from an object to its Relationships.
- **Still?** An owner can change a Relationship but cannot state that it no longer holds.
- **Says who?** With one Identity per object, a Relationship written by the source's owner looks the same as one written by a stranger.

## Decision

1. Each end of a Relationship may have a **role**, as an association end has a name in UML.
2. **Several Relationships** may join the same two objects, with the same or different types and roles, and with different owners. Only the RDO ID tells them apart. Nothing merges them.
3. A **lookup** asks a node which records name an object. An **offer** tells a node about such a record. The natural node for both is the one that serves the object, because its address is the RDO ID that the asker already has.
4. A **withdrawal** is a signed final revision without a body. [RDO-0004](RDO-0004-withdrawal-names-objects.md) changes this for Relationships and Properties.
5. An **owner statement**, signed by the object's key and the Twin Identity, shows which twin owns an object.

The normative text is in [SPECIFICATION.md](../SPECIFICATION.md), Sections 5.1, 9.3, 9.5 and 10.6.

## Choices made in the encoding

| Choice | Reason |
| --- | --- |
| Roles are optional | UML allows an association end without a name. Relationships without roles keep the same bytes. |
| The role is stored in each Relationship, and the relationship type may define which roles are valid | A node can show and filter roles without fetching the ontology. RDO core does not judge meaning. |
| A role is a short text, not an IRI | A role has meaning only together with the type, which already is an IRI. |
| The lookup role is the role of the requested object | It answers "where is X the manager?". The role at the other end is in the returned record. |
| The lookup covers Properties too | They point at objects in the same way, and the attributes of a Relationship are Properties that name it. |
| A lookup returns signed records, not a list of IDs | The asker can check them without contacting each owner. |
| A withdrawal works for every object, not only Relationships | One rule is simpler, and Section 16.3 already asks for an explicit deletion record. |
| A withdrawal is accepted even with revisions missing in between | Nothing can follow it, so an offline node cannot be misled by the gap. |
| WITHDRAW is a new operation, not a form of PROPOSE | An owner can allow a caller to edit without allowing it to withdraw. |
| The owner statement is an optional part of the record | It travels with every read path and can be left out where ownership is private. |

## Alternatives considered

| Alternative | Why not |
| --- | --- |
| Put the list of Relationships in the object | It makes every Relationship a change to an object that its author may not own. Section 9.5 forbids it. |
| A shared index for the whole network | It would be a public object inventory and a central dependency. |
| Search by broadcast | Every node would work on every question, and the result would still not be complete. |
| Prove ownership by using the Twin Identity for the object | It contradicts RDO-0002. |
| Define roles only in the ontology | Two Relationships with the same type could then not differ in roles, and a node without the ontology could not show them. |

UML also defines multiplicity, navigability and aggregation for association ends. They are left out. They are rules about a type and belong in an M2 ontology.

## Compatibility effects

All bytes in [owner-v2.json](../vectors/owner-v2.json) stay the same. An implementation of owner binding v2 without this proposal rejects a Relationship with roles, a withdrawal and a record with an owner statement, and it answers REJECTED to WITHDRAW. The binding is still a candidate and no released code implements it, so the version numbers stay the same.

The vocabulary gains `rdo:sourceRole` and `rdo:destinationRole`. The RPP ontology needs no change.

## Security effects

- **Disclosure:** offering a record lets the receiving node show it to those who may read the object it names. Owners that want to keep a Relationship private do not offer it.
- **Hidden records:** a lookup does not say that it left something out for lack of permission.
- **Unwanted records:** anyone may offer a record that names an object. The receiving node decides whose offers it takes and how many it stores. Keeping one is not agreement.
- **Ownership is linkable:** owner statements let their holders link the objects of one twin. They are optional and cannot be recalled.
- **A stolen object key** can also withdraw that object, and this cannot be undone. The damage is limited to that object.
- **A stolen Twin Identity key** does not give control over objects. It can sign statements only for objects whose keys the thief also has.

## Cost

In the vectors, a Relationship with two roles is a record of 290 bytes, and 514 bytes with an owner statement. A withdrawal revision is 177 bytes, or 211 bytes since [RDO-0004](RDO-0004-withdrawal-names-objects.md). A 64 KiB answer therefore holds about 220 such records, or about 125 with statements. Lookup time and network cost have not been measured.

## Details left open

- Following Relationships over several objects or nodes in one request.
- Telling interested nodes about new Relationships without a lookup.
- How an M2 ontology writes down the roles and other end rules of a relationship type.
