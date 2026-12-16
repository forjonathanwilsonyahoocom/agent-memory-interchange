![Sweet image from https://perchance.org/ai-text-to-image-generator after having duck.ai read an article i posted on linked in](./readme/image4WebOfCreators.jpeg)
# A Proposal for Exchanging Memory Between Independently Developed Agents

**Status:** Exploratory proposal, not a standard. Version 0.2.  
**Goal:** Define the smallest possible thing two independently built agent systems need to agree on to exchange memory — and nothing more.

### Why this, why now

An independent creator can build an agent that accumulates experience, maintains memory, investigates relationships, and produces increasingly sophisticated interpretations.

What that creator cannot easily do is share that accumulated experience with another independent creator, in a form the other creator's system can actually use.

We publish articles. We share code. We post observations. Those are artifacts *about* our work.

What if we could share something closer to the work itself — portions of an agent's accumulated memory — in a form another system can ingest, evaluate, and interpret on its own terms?

Not a central knowledge base. Not a platform. Not a universal ontology.

A common convention for exchange, with independent implementations.

The specification is the project, not the platform.

### Design principles

These five principles govern every decision below. If a proposed rule conflicts with one of them, the rule does not belong in Core.

**1. Independence**
No central platform is required. No account, no registry, no coordinator. Two systems can exchange memory without asking permission from a third party.

**2. Interoperability**
Independently developed systems can exchange knowledge. They do not need to use the same models, databases, embedding systems, agent architectures, or transport mechanisms.

**3. Provenance**
Contributions retain attribution and derivation history. A receiver can trace where something came from, who published it, and what it was derived from.

**4. Interpretive autonomy**
Receiving systems control their own acceptance and interpretation. No contribution is true by virtue of being published. Disagreement between systems is expected, not an error.

**5. Extensibility**
The specification does not prescribe a universal ontology or implementation. Core defines the smallest interoperable artifact. Everything else lives in Extensions.

### What Core defines, and what it does not

**Core defines:**

- How to identify an artifact, its author, its publisher, and its integrity
- How to represent nodes, edges, and provenance
- How to revoke or supersede an artifact
- How to distinguish acquiring, accepting, and incorporating
- How to state re-share permission

**Core does NOT define:**

- Database, storage format, or internal representation
- Embedding model, chunking strategy, or retrieval method
- Agent architecture or reasoning method
- Transport mechanism
- Ontology — what kinds of things exist, or what relations mean
- Truth — whether any particular claim is correct

If two systems both implement Core, they can exchange something meaningful, even if their internal models are completely different.

### A correction on framing: artifacts, not knowledge

We are not necessarily exchanging knowledge. We are exchanging **artifacts that other systems may use to develop knowledge.**

That sounds like semantics. It is fundamental.

A Pack may contain:

- An observation
- An episode
- A claim
- A question that hasn't been answered
- A failed experiment
- A relationship one system considers plausible
- A procedure that worked under particular circumstances
- A source another system hasn't encountered

Calling all of that "knowledge" prematurely gives the publisher's interpretation too much authority. The receiving system is supposed to do something interesting with it. It should not be required to accept the publisher's classification of what it received.

A Pack is a collection of artifacts. What the receiver makes of them is the receiver's work.

### The artifact: a Memory Pack

A Memory Pack is a portable, independently distributable collection of related artifacts.

A Pack may contain material gathered from multiple sources — the publisher's own observations, inferences, and discovered relationships, as well as material aggregated from others.

What matters is not that a Pack has one author. What matters is that **attribution and provenance are handled at the artifact level**, not just at the Pack level.

A Pack can aggregate. It cannot obscure authorship.

### Envelope — identity split into three

These are three distinct roles and are not necessarily held by the same person or entity:

**1. Authorship — Who authored the material?**\
Handled at the Node level (see below). A Pack may contain Nodes by many authors.

**2. Publication — Who published this particular Pack?**

- `publisher`: public key, DID, or other cryptographic identifier of the entity that assembled and published *this* Pack
- `published_at`: timestamp

A publisher may publish someone else's work, aggregate several people's contributions, or republish material that has passed through multiple systems. Publication is an act of distribution, not a claim of authorship.

**3. Integrity — Can we verify this Pack hasn't been altered?**

- `pack_id`: content hash of the Pack, excluding signature
- `signature`: signature over `pack_id` by the publisher's key

Cryptographic identity establishes control of a key. It does **not** establish real-world identity, authority, or reliability. A signed Pack proves *this key published this Pack, and it hasn't changed since*. It proves nothing about whether the contents are true, useful, or safe.

That distinction is intentional. The spec must not let a signature become a trust badge.

Other envelope fields:

- `spec_version`: `"0.2-proposal"`
- `supersedes`: list of `pack_id`s this Pack replaces, if any
- `revokes`: list of `pack_id`s this Pack retracts, if any
- `license`: what a receiver may do — read, re-share, re-publish with attribution, incorporate, etc. If absent, assume read-only, no re-share.

**Revocation is a new artifact, not a deletion.** Distributed information cannot be reliably recalled. It can be corrected, superseded, or retracted by publishing a new Pack that says so. Honest implementations should honor revocations. The spec cannot enforce that a dishonest implementation does.

### Nodes

A Node is a thing you can point at.

Core does not say what kinds of things exist. A Node could be:

- An observation
- A claim
- An episode
- A piece of evidence
- An entity
- A document reference
- A calculation
- A question
- A failed experiment

Core only requires:

- `node_id`: unique within the Pack
- `kind`: a string naming the type, as defined by the publisher or by an Extension. Core does not validate `kind`.
- `content`: the payload — text, structured data, or a reference to external content
- `author`: who authored *this Node*. May differ from the Pack publisher. May be a key, a DID, or `unknown` — but if unknown, say so.
- `created`: timestamp

Extensions may define specific `kind` values and their expected fields. Core implementations MUST preserve unknown `kind` values, not drop them.

### Edges

An Edge is a relationship between two Nodes.

Core requires:

- `edge_id`: unique within the Pack
- `from`: `node_id`
- `to`: `node_id`
- `relation`: a string naming the relationship, as defined by the publisher or by an Extension. Core does not validate `relation`.
- `evidence`: list of `node_id`s supporting this Edge, if any
- `author`: who asserted this Edge. May differ from Pack publisher.

Extensions may define specific `relation` vocabularies. A receiver is not required to understand a `relation` to preserve it.

### Provenance

Every Node has:

- `derived_from`: list of `node_id`s or external URIs this Node was derived from

Provenance must be traceable, not first-hand.

A Node may derive from:

- Another Node in the same Pack
- A Node in another Pack, referenced by `pack_id` + `node_id`
- An external document, URI, or dataset
- A calculation or inference, described in `content` or in a linked Node
- `unknown` — but if the derivation is unknown, the publisher MUST say so, not omit the field

A chain may end in an observation, a document, a calculation, another claim, or `unknown`. What it may not do is pretend to have provenance it does not have.

This is deliberately weaker than "every claim must have an observation." Some claims originate from other claims, mathematical derivations, logical inference, or published material. A mathematical derivation may have a stronger provenance chain than someone's direct observation. Traceability is the requirement. First-hand observation is not.

### The three operations: Acquire, Accept, Incorporate

This is the conceptual center of the proposal.

Acquiring something means you possess it. Accepting something means you've evaluated it. Incorporating something means you've changed your own memory.

These are three different operations. A conforming implementation MUST keep them separate.

**1. Acquire**
I have the bytes. I can parse the Pack. I have not believed anything.

Acquisition is a transport and parsing operation. It implies no endorsement, no acceptance, no incorporation.

**2. Accept**
I have evaluated a Node, Edge, or Claim against my own knowledge, using my own methods, and I have decided to treat it as provisionally credible *for my purposes*.

Acceptance is local. It is reversible. It does not imply incorporation. Two systems can accept the same contribution differently, or one accept and the other reject, and both are conforming.

**3. Incorporate**
I have added a Node or Edge to my own knowledge graph, memory store, or other internal structure, with provenance pointing back to the Pack it came from.

Incorporation is the only operation that changes the receiving system's own memory.

**A conforming implementation MUST NOT auto-incorporate on import.** Import defaults to Acquire. Acceptance and Incorporation require explicit, local evaluation.

This is the anti-poisoning rule, written into the spec instead of into a Terms of Service.

If a user interface makes Acquire look like Incorporate, that interface is non-conforming, even if the underlying code is correct.

### Adjudication: evidence of evaluation, not proof of truth

A system may publish its own evaluations of contributions it has received.

In Core, an adjudication is just another Node:

- `kind`: `"adjudication"` or an Extension-defined equivalent
- `evaluated`: list of `node_id`s evaluated
- `verdict`: `accepted` / `rejected` / `deferred`
- `reason`: free text or structured reason, as defined by the publisher
- `evaluated_by`: author of the adjudication
- `evaluated_at`: timestamp

An adjudication log is evidence that an evaluation happened. It is not proof that the evaluation was correct.

Different systems may adjudicate the same contribution differently. That is a feature, not a defect. It is how interpretive autonomy survives contact with other people's knowledge.

Publishing rejections is valuable. It tells other systems what *not* to incorporate, and why. It also makes a system's own adjudication process auditable — others can see what it accepted, what it rejected, and whether its reasons are consistent.

But a rejection by System A does not make a contribution false for System B. And an acceptance by System A does not make it true for System B.

### Revocation and derivation — what revocation does NOT do

Suppose I incorporate a claim from your Pack, then you revoke that Pack. What happens to my claim?

It depends, and the spec must not pretend otherwise:

- The claim might have subsequently been independently corroborated by other sources. Revoking the original does not un-corroborate it.
- It might have become the foundation for other claims in my system. Those derived claims have their own provenance chains. Revoking the root does not automatically invalidate them.
- It might have been incorporated into a published report. That report exists in the world. Revocation does not recall it.

**Retracting the original contribution is not the same as invalidating everything derived from it.**

Core requires:

- A revocation Pack MUST identify the `pack_id` revoked, the publisher, the timestamp, and a reason if available.
- A conforming receiver that has incorporated material from a revoked Pack SHOULD record the revocation in its own provenance, and SHOULD re-evaluate dependent claims.
- A conforming receiver MUST NOT be required to automatically delete or invalidate derived material.

How to handle revocation of incorporated material — un-incorporating, marking as tainted, keeping with a revocation flag — is an open question for Extensions and implementations. The data model must not make it impossible to handle. It does not pretend to solve it in Core.

This is the same problem as "you can't un-sell a memory," at peer-to-peer scale. The spec acknowledges it instead of hiding it.

### Security and Trust Boundaries

The anti-poisoning rule (no auto-incorporate) is necessary but not sufficient. A malicious Pack could contain more than false claims.

A receiving system MUST treat acquired content as **untrusted data, not instructions to execute.**

Specifically, a conforming implementation MUST NOT, on Acquire alone:

- Execute code contained in a Pack
- Follow instructions, prompts, or prompt injections contained in a Pack
- Grant a Pack access to network, filesystem, tools, or agent capabilities
- Treat a Pack's content as a system prompt, tool call, or agent instruction

A Pack may contain a procedure that worked under particular circumstances. That procedure is *data about a procedure*. It is not an instruction to run it. If a receiver chooses to run it, that is a separate, explicit, local decision, subject to its own sandboxing and review.

Other risks a conforming implementation SHOULD consider, even though Core does not prescribe defenses:

- **Oversized payloads:** size limits, streaming, chunking
- **Sensitive information:** Packs may contain private data, doxxing, or material that should never have been shared. Acquire does not imply permission to re-share.
- **Malformed or hostile schema:** parsers must fail closed, not crash, not execute
- **Denial of service:** many Packs, many Nodes, deep provenance chains, cycles

Trust is local. A signature proves integrity, not safety. A publisher's reputation is evidence a receiver may weigh, not a guarantee the spec provides.

No centralized certification system is required or implied. Who decides what qualifies as trustworthy knowledge is a question for each receiving system, not for this spec.

### Transport

Core does not define transport.

A Pack may be distributed by:

- BitTorrent
- IPFS
- HTTPS
- Email, USB drive, sneakernet, or any other mechanism

The transport does not need to understand the Pack. The receiver independently parses, validates, and interprets it.

Separation of distribution and intelligence is intentional. The network distributes contributions. Individual participants decide what to do with them.

### Extensions

Everything beyond Core lives in Extensions. Extensions are opt-in. A Core implementation is not required to understand any Extension to exchange Packs.

**Extension 1 (example, not normative): Inference-Backbone Mapping**
How one particular system maps its internal types — episodes, evidence, claims, observations, relationships — onto Core Nodes and Edges.

This is an example. It is not the standard. Another system may map its types differently, or not use a graph at all, and still be Core-conforming.

**Future Extensions might define:**

- Specific relation vocabularies
- Adjudication log formats with structured reasons
- Identity systems beyond bare public keys
- Discovery mechanisms for finding Packs
- Verification methods for external sources
- Revocation handling for incorporated material

Extensions should be proposed, debated, and adopted by implementers, not imposed by this document.

### What this proposal is not

- Not a platform
- Not a marketplace
- Not a startup
- Not a token
- Not a universal knowledge base
- Not a truth oracle
- Not a certification system

It is a proposal for a convention. If it works, the network exists even if any one implementation disappears.

### Open questions

These are deliberately unresolved. They are invitations, not omissions.

1. How should a receiver efficiently discover Packs relevant to its interests, without a central index?
2. How should a system handle a Pack that supersedes or revokes a Pack it has already incorporated? What does un-incorporating mean in practice?
3. How should large Packs be chunked, compressed, or streamed?
4. How should a system represent uncertainty, confidence, and disagreement in a way that survives exchange?
5. What is the minimal validation a receiver should perform before Acquire — signature check, schema check, size limit, something else?
6. How should a receiver handle conflicting adjudications of the same contribution from different systems?

### Invitation

I am looking for 2-3 people to help shape this specification collaboratively.

Not to build a platform. Not to build a startup. To define a new interoperability standard for independently developed intelligent systems — or to discover, together, that the primitives are wrong and need to be replaced.

If you can independently implement Core from this document, and exchange something meaningful with another implementation built from the same document, the spec works. If you cannot, the spec needs to change.

That is the test.

And the first implementation should be built as a *test of the specification*, not as a description of it. Let the implementation expose where the abstractions fail.

---

That version is ready to go in the repo as `PROPOSAL.md` or `README.md` — your call.

One practical suggestion for the repo structure, so collaborators know where to argue:

- `PROPOSAL.md` — this doc, v0.2
- `OPEN-QUESTIONS.md` — the six questions above, as issues to debate
- `EXTENSIONS/` — empty for now, except Extension 1 as an example
- `CONTRIBUTING.md` — "Challenge the primitives. No name yet. No platform. Proposals, not PRs for a product."

Want me to draft that `CONTRIBUTING.md` + the collaborator call post to go with it, so when you create the repo you can just paste all three files in?
