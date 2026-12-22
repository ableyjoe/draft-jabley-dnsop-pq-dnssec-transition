---
title: "A Transition Plan for Post-Quantum DNSSEC"
abbrev: "PQ DNSSEC Transition Plan"
category: info

docname: draft-jabley-dnsop-pq-dnssec-transition-latest
submissiontype: IETF
number:
date:
consensus: true
v: 3
area: "Operations and Management"
workgroup: "Domain Name System Operations"
keyword:
 - dnssec
 - post-quantum
 - transition
venue:
  group: "Domain Name System Operations"
  type: "Working Group"
  mail: "dnsop@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/dnsop/"
  github: "draft-jabley/draft-jabley-dnsop-pq-dnssec-transition"
  latest: "https://draft-jabley.github.io/draft-jabley-dnsop-pq-dnssec-transition/draft-jabley-dnsop-pq-dnssec-transition.html"

author:
 -
    fullname: Joe Abley
    organization: Cloudflare
    email: jabley@cloudflare.com

normative:
  DNSKEY-IANA:
    title: DNS Security Algorithm Numbers
    author:
      org: IANA
    target: https://www.iana.org/assignments/dns-sec-alg-numbers

informative:
  SAC137:
    title: "Preparing DNSSEC for Post-Quantum Cryptography"
    author:
      org: ICANN Security and Stability Advisory Committee
    date: 2026-12-11
    refcontent: SSAC Report SAC137
    target: https://itp.cdn.icann.org/en/files/publications/sac-137-11-12-2026-en.pdf
  DNSOPS-THREAD:
    title: "Question about DNSSEC Algorithm Support in Domain Registries, Registrars"
    author:
      fullname: Joe Abley
    date: 2026-10-19
    refcontent: message to the dns-operations mailing list
    target: https://lists.dns-oarc.net/pipermail/dns-operations/2026-October/023189.html
  INFER:
    title: "Infer, Don't Negotiate: Unilateral ML-Based Cipher Selection for DNSSEC"
    author:
      - fullname: Stefan Schmid
      - fullname: Haya Schulmann
      - fullname: Juan Vanerio
      - fullname: Michael Waidner
    date: 2026-11
    seriesinfo:
      DOI: 10.1145/3847290.3859949
    refcontent: ACM Workshop on Hot Topics in Networks (HotNets '26)
  UNBOUND-CONF:
    title: "unbound.conf(5)"
    author:
      org: NLnet Labs
    target: https://unbound.docs.nlnetlabs.nl/en/latest/manpages/unbound.conf.html
  I-D.jabley-dnsop-selective-rrsig:
    title: "Selective Inclusion of DNSSEC Signatures in Authoritative Responses"
    author:
      fullname: Joe Abley
      organization: Cloudflare
    date: 2026
    seriesinfo:
      Internet-Draft: draft-jabley-dnsop-selective-rrsig-01
    refcontent: Work in Progress
  I-D.jabley-dnsop-local-signing-algorithm-policy:
    title: "Supporting Post-Quantum Algorithms in DNSSEC with Local Resolver Policy"
    author:
      fullname: Joe Abley
      organization: Cloudflare
    date: 2026
    seriesinfo:
      Internet-Draft: draft-jabley-dnsop-local-signing-algorithm-policy-02
    refcontent: Work in Progress

--- abstract

The cryptographic algorithms in common use with DNSSEC are expected to
be vulnerable to a cryptographically relevant quantum computer.
Post-quantum signature algorithms have been assigned codepoints for
use with DNSSEC, but they have much larger keys or signatures, are not
widely supported by validators, and cannot simply replace the
algorithms in use today without leaving most validators unable to
authenticate anything.

This document describes a pragmatic, incremental plan for moving
DNSSEC to post-quantum algorithms using mechanisms that exist or are
being proposed separately: acceptance of new algorithms by registries,
dual signing with selective inclusion of signatures in responses, an
opt-in validation policy for resolvers that want post-quantum
protection, and the eventual retirement of traditional algorithms. The
first three are workstreams that can proceed in parallel.

This document is open about what each part does and does not protect
against. The plan does not choose a post-quantum algorithm.

--- middle

# Introduction {#intro}

The DNS Security Extensions (DNSSEC) are described in {{!RFC9364}}.
The signature algorithms in common use with DNSSEC, RSA/SHA-256
{{?RFC5702}} and ECDSA {{?RFC6605}} among them, rely
on the hardness of integer factorisation or of the elliptic curve
discrete logarithm problem. A cryptographically relevant quantum
computer would be able to recover private keys from the corresponding
public keys, which are published in the DNS, and so to forge
signatures that any validator would accept.

Signatures do not suffer from the "harvest now, decrypt later" problem
that motivates urgency for key exchange: a signature forged in future
does not compromise data validated today. The urgency for DNSSEC comes
instead from the time it takes to change a system with as many
independent participants as the DNS. Previous algorithm transitions in
DNSSEC have taken many years. A transition that is to be complete
before a cryptographically relevant quantum computer exists needs to
start well before anyone can say when that will be. {{SAC137}} reaches
the same conclusion, and observes that the time available may not be
set by progress in quantum computing alone.

Post-quantum signature algorithms have begun to be specified for
DNSSEC. Examples include ML-DSA-44, algorithm 18
{{?I-D.westerbaan-dnssec-mldsa}}, and MTL-ML-DSA-44, algorithm 19
{{?I-D.kaizer-dnsop-ml-dsa-mtl-dnssec}}. Such algorithms differ from
the traditional algorithms they are intended to replace in two ways
that shape any transition:

* Their keys or signatures, or both, are large. An ML-DSA-44 public
  key is 1312 octets and a signature is 2420 octets
  ({{Sections 3 and 4 of I-D.westerbaan-dnssec-mldsa}}), compared with
  96 octets for each in ECDSA P-384 with SHA-384 ({{RFC6605}}).

* Few validators support them. A validator that supports none of the
  algorithms in a zone's DS RRSet treats the zone as unsigned
  ({{Section 5.2 of !RFC4035}}, {{Section 5.2 of !RFC6840}}). A zone
  that replaced its traditional algorithm with a post-quantum algorithm
  today would lose DNSSEC protection for nearly every validator.

The obvious consequence is that zones will need to be signed with both
a traditional and a post-quantum algorithm for an extended period. The
less obvious consequence is that dual signing, by itself, provides no
protection against a quantum-capable attacker: validators accept any
valid path to a trust anchor ({{Section 5.11 of RFC6840}}), and an
attacker able to forge traditional signatures can remove the
post-quantum ones.

This document describes a plan that accepts those constraints. It
assembles mechanisms that are specified, or proposed, in other
documents into three parallel workstreams, each of which can be started
without waiting for the others or for every participant in the DNS to
act, and each of which leaves existing validators working as they do
today. A final step, the retirement of traditional algorithms, depends
on their results. For each part of the plan it describes what is
required and what is, and is not, provided.

## Scope {#scope}

This document is about the deployment of post-quantum algorithms in
DNSSEC. It is not about the choice of algorithm. Where the text needs
an example it uses algorithm 18 (ML-DSA-44) or algorithm 19
(MTL-ML-DSA-44); nothing in the plan depends on which post-quantum
algorithm, or algorithms, are eventually used, and more than one might
be. Whether a second post-quantum algorithm with a different
mathematical basis is needed as a fallback is
also a question for other work. The plan can accommodate algorithms that need their own protocol
mechanisms, such as the deduplication of signed ladders described in
{{Section 5.4 of I-D.kaizer-dnsop-ml-dsa-mtl-dnssec}}; those
mechanisms are a matter for the documents that specify the algorithms.

This document specifies no protocol changes and makes no requirements
of its own. Where requirements exist, they are in the documents cited.


# Conventions and Definitions

This document uses DNS terminology defined in {{!RFC9499}}.

Post-quantum algorithm:
: A DNSSEC algorithm that is intended to be secure against an attacker
  with a cryptographically relevant quantum computer, as well as one
  with only classical computers. This is the "post-quantum asymmetric
  cryptographic algorithm" of {{Section 2 of ?RFC9794}}.

Traditional algorithm:
: A DNSSEC algorithm whose security depends on integer factorisation,
  finite field or elliptic curve discrete logarithms, or related
  problems, such as RSA, ECDSA and EdDSA. This is the "traditional
  asymmetric cryptographic algorithm" of {{Section 2 of RFC9794}}.

{{RFC9794}} notes other terms in use for the same distinction:
"quantum-resistant" or "quantum-safe" for post-quantum algorithms,
and "classical" or "conventional" for traditional ones. This document
uses only "post-quantum" and "traditional".

Stream transport:
: DNS over TCP {{?RFC7766}}, DNS over TLS {{?RFC7858}}, DNS over HTTPS
  {{?RFC8484}} or DNS over QUIC {{?RFC9250}}: at the time of writing,
  every standardised transport for DNS messages other than UDP.

Post-quantum chain of trust:
: For a given name, a chain of trust from a trust anchor to the zone
  containing that name in which the trust anchor and every DS RRSet
  include a post-quantum algorithm, and every zone in the chain is
  signed with that algorithm.


# Goals and Constraints {#goals}

The plan in {{workstreams}} is designed around the following goals.

No new signalling:
: The plan consists of actions taken separately by operators of
  recursive resolvers, operators of authoritative servers, and
  registry operators. No part of it depends on any new signalling between
  them, in the DNS protocol or elsewhere, so no party has to wait for
  another to deploy a new mechanism before acting. This distinguishes
  the plan from approaches, for example to reducing the number of
  signatures in responses, that depend on validators signalling the
  algorithms they support {{?RFC6975}}.

No flag day:
: Each workstream can be undertaken by the participants it concerns
  (registries, zone operators, authoritative server operators,
  resolver operators and implementers) independently, and at their own
  pace.

No collateral damage:
: Validators that do not support post-quantum algorithms, or that do
  not choose to rely on them, continue to validate every zone exactly
  as they do today, with the same results. No zone becomes bogus or
  insecure for such a validator as a side effect of the plan, until
  the final step.

Protection for those who want it:
: A resolver operator that wants protection against a quantum-capable
  attacker, and is prepared to accept its costs, can obtain it for
  names with a post-quantum chain of trust, without waiting for
  anybody else.

Bounded response sizes:
: Post-quantum signatures are not sent over UDP to resolvers that
  cannot use them and cannot receive large responses.

Stream transports first:
: Complete DNSSEC responses are always available over stream
  transports, and resolvers that want post-quantum protection use
  them. UDP is treated as best-effort support for older resolvers,
  not as the path on which the transition depends ({{transport}}).

Algorithm neutrality:
: No part of the plan depends on a particular post-quantum algorithm
  ({{scope}}).


# Workstreams of the Transition {#workstreams}

The plan has three workstreams, which can proceed in parallel, and a
final step. Each workstream is named for the participants who
principally have to act in it:

Registry workstream:
: Registries and registrars accept DS records for new algorithms.

Authoritative workstream:
: Operators of zones and of authoritative servers sign with both kinds
  of algorithm, and choose which signatures to send.

Resolver workstream:
: Operators of validating resolvers choose to require post-quantum
  signatures.

None is a prerequisite for starting another:

* Registries and registrars can accept DS records for new algorithms
  ({{registries}}) before any zone is signed with them.

* Any zone can be signed with a post-quantum algorithm, and any
  authoritative server can be made ready to omit signatures, at any
  time and in any order ({{dualsign}}). This includes the root zone
  and its servers. A zone's parent has to accept a post-quantum DS
  record before that record can be published, but not before the zone
  is signed. The root zone has no parent, and does not depend on the
  registry workstream at all.

* Validators can apply the policy in {{validators}} before any
  post-quantum signatures are published. The policy has no effect on a
  zone until the zone's DS RRSet or trust anchor includes a
  post-quantum algorithm, and takes effect for that zone when it does.

What does depend on all of them is the result. A name is protected
only when the DS records in its chain of trust have been accepted and
published, the zones in that chain have been signed, and the validator
concerned applies the policy. Working on all three at once is the
quickest way to reach that point. Only the final step, the retirement
of traditional algorithms ({{retirement}}), depends on the workstreams
being substantially complete.

Whichever comes first, a post-quantum algorithm needs a codepoint in
{{DNSKEY-IANA}}, and implementations in signing software and in at
least some validators. That work is outside this plan.

## Registry Workstream: Accepting New Algorithms {#registries}

Action:
: Registries and registrars accept DS records for post-quantum
  algorithms through the Extensible Provisioning Protocol (EPP)
  {{?RFC5910}}, following
  {{?I-D.jabley-regext-allowable-dnssec-parameters}}.

A child zone cannot signal a post-quantum algorithm to validators
until its parent publishes a DS record for it. Many registries and
registrars restrict the algorithms they accept, and those restrictions
are inconsistent and often unpublished {{DNSOPS-THREAD}}. A DNS operator that signs
zones under many top-level domains cannot plan a transition without
knowing that its DS records will be accepted.
{{I-D.jabley-regext-allowable-dnssec-parameters}} recommends that a
registry accept any algorithm in {{DNSKEY-IANA}} that it can store and
publish without implementing anything new. A DS record for a new
algorithm that uses an existing digest type, such as SHA-256, is such
a value, so no registry software needs to understand the post-quantum
algorithm itself. {{SAC137}} (Recommendation 1) recommends that ICANN
work with generic top-level domain registries and registrars to the
same end.

Automated DS maintenance using CDS and CDNSKEY {{?RFC7344}} is
subject to acceptance checks in {{?RFC10026}} that a newly assigned
algorithm does not meet on its own. A DS RRSet that adds a
post-quantum algorithm alongside a traditional one passes them; one
containing only post-quantum algorithms, as in {{retirement}}, does not
until the algorithm's status in {{DNSKEY-IANA}} changes. Those checks
need not be applied to DS data provisioned manually, for example
through the EPP DS data interface, as described in {{Section 5.5.2
of I-D.jabley-regext-allowable-dnssec-parameters}}.

What it provides:
: The ability for any zone to complete the other parts of the plan, without
  negotiating with each registry separately.

What it does not provide:
: Any protection, by itself.

## Authoritative Workstream: Dual Signing with Selective Inclusion {#dualsign}

Action:
: Zone operators add a post-quantum algorithm to their zones alongside
  the traditional algorithm, and publish DS records for both. Operators
  of authoritative servers omit post-quantum signatures from UDP
  responses to resolvers that cannot receive them, following
  {{I-D.jabley-dnsop-selective-rrsig}}.

Adding an algorithm to a zone is an algorithm rollover that stops
before the old algorithm is removed. The procedure and timing
considerations in {{Section 4.1.4 of ?RFC6781}} apply: signatures
with the new algorithm are published first, then the DNSKEY, then the
DS. The zone remains signed with every algorithm in its DNSKEY RRSet,
as {{Section 5.11 of RFC6840}} requires.

A dual-signed zone produces responses that are larger than today's by
roughly the size of one post-quantum signature per RRSet, and by
several such signatures for negative responses. Most validators cannot
use those signatures, and many resolvers, and the networks they sit
behind, do not reliably receive large responses over UDP
{{?RFC9715}}. {{I-D.jabley-dnsop-selective-rrsig}} allows an
authoritative server to omit signatures from UDP responses, provided
that each RRSet keeps a signature from an algorithm that every
conforming validator implements and that appears in the zone's DS
RRSet. During dual signing that means the post-quantum signatures can be
omitted and the traditional ones cannot. Responses sent over a stream
transport always carry every signature.

The parent zones matter as much as the children. A DS RRSet is signed
by the parent, so a child's post-quantum DS record is only as
trustworthy as the parent's signature over it ({{order}}). Top-level
domain registries and the root zone operators need to dual-sign their
own zones for any child zone to have a post-quantum chain of trust.

What it provides:
: Operational experience with post-quantum keys and signatures in
  signers, authoritative servers, zone distribution and provisioning
  systems; the post-quantum half of the post-quantum chain of trust
  that {{validators}} depends on; and a population of signed data on which
  validator implementations can be tested.

What it does not provide:
: Any protection against a quantum-capable attacker. Every validator
  still accepts the traditional signatures
  ({{Section 5.11 of RFC6840}}), and an attacker able to forge them
  can remove the post-quantum signatures, as an authoritative server
  following {{I-D.jabley-dnsop-selective-rrsig}} might do anyway.

## Resolver Workstream: Opting In to Post-Quantum Protection {#validators}

Action:
: Resolver operators who want protection against a quantum-capable
  attacker enable a local validation policy that requires a
  post-quantum signature for zones whose DS RRSet, or trust anchor,
  includes a post-quantum algorithm that the validator supports,
  following {{I-D.jabley-dnsop-local-signing-algorithm-policy}}.
  Such resolvers query authoritative servers for those zones over a
  stream transport, encrypted where available {{?RFC9539}}.

The policy departs from the guidance in {{Sections 5.4 and 5.11 of
RFC6840}} that a validator accept any single valid path. That is the
point of it. Keying the policy on the authenticated DS RRSet, rather
than on the signatures present in a response, means that the absence
of a post-quantum signature is detected rather than silently accepted.

The policy is described as local policy, not specified as a change to
the validation rules in {{RFC6840}}, although {{SAC137}} (Action 2)
asks the IETF for such a specification. It is too early to know which
post-quantum algorithms will succeed, or whether zones at the end of
the transition will be signed with one algorithm or with several; a
zone signed with two post-quantum algorithms is exposed to the same
downgrade between them if one is broken. The policy is an interim
measure, to provide operational experience on which a general approach
to algorithm downgrade can later be based. During the transition,
exposure to downgrade is one more consequence of continuing to rely on
traditional algorithms, which the plan as a whole is intended to end.

A resolver applying the policy needs every post-quantum signature,
and will not get them in UDP responses from servers that omit them
under {{dualsign}}. It obtains them over a stream transport, either by
default for zones whose DS RRSet includes a post-quantum algorithm, or
by retrying a query on receiving the Extended DNS Error defined in
{{I-D.jabley-dnsop-selective-rrsig}}. This shifts some load away from UDP
at the authoritative servers for dual-signed zones, in proportion to
the number of resolvers that opt in.

A resolver that applies the policy and returns SERVFAIL because of
it can say so using the Extended DNS Error {{?RFC8914}} defined in
{{I-D.jabley-dnsop-local-signing-algorithm-policy}}, so that a failure
caused by the policy can be distinguished from one that would have
occurred anyway.

What it provides:
: Protection against forged traditional signatures, for clients of
  resolvers that apply the policy, for names that have a post-quantum
  chain of trust.

What it does not provide:
: Protection for names without a post-quantum chain of trust. If any
  zone in the chain, from the trust anchor down, is signed only with
  traditional algorithms, an attacker able to forge its signatures can
  forge a DS RRSet for the zone below that omits the post-quantum
  algorithm, and the policy never applies. While the root zone and a
  top-level domain are signed only with traditional algorithms, this
  workstream protects nothing beneath them, however carefully the zones
  below are signed. Nor does it protect clients of resolvers that do
  not apply the policy.

## Final Step: Retirement of Traditional Algorithms {#retirement}

Action:
: Zone operators remove traditional algorithms from their DS RRSets and
  then from their zones, completing the algorithm rollover begun in
  {{dualsign}}.

Once a zone's DS RRSet contains only post-quantum algorithms, every
validator that supports one of them gets post-quantum protection for
the zone, whether or not it applies the policy in {{validators}}, and the
downgrade described in {{dualsign}} is no longer possible. Responses
become smaller than in the dual-signed period, though larger than
today's, and many will not fit in UDP; resolvers that cannot use a
stream transport for them will not get them ({{transport}}).

The cost is borne by validators that do not support any of the
remaining algorithms, which will treat the zone as unsigned
({{Section 5.2 of RFC4035}}). This step is therefore appropriate for
a zone only when that cost is acceptable to its operator, which in
practice means when support for the post-quantum algorithm among
validators is comparable to support for the traditional algorithm it
replaces. Such support is slow to arrive: in 2026, 85% of validating
resolvers measured in {{INFER}} supported Ed25519, standardised for
DNSSEC in 2017 {{?RFC8080}}, and 22% supported Ed448.

Some preconditions are not under the zone operator's control:

* For DS automation to continue to work, the post-quantum algorithm's
  "Use for DNSSEC Validation" value in {{DNSKEY-IANA}} needs to reach
  the level that {{Section 4.2.1 of RFC10026}} looks for ({{registries}}).

* For {{I-D.jabley-dnsop-selective-rrsig}} to remain useful, for
  example to omit traditional signatures during the rollover, the
  post-quantum algorithm's "Implement for DNSSEC Validation" value
  needs to reach the highest level, so that every conforming validator
  implements it.

Either change requires Standards Action ({{Section 2.2 of !RFC9904}}).

What it provides:
: Protection against a quantum-capable attacker for every validator
  that supports the remaining algorithm, for names with a post-quantum
  chain of trust.

What it does not provide:
: Any validation at all for validators that do not support the
  remaining algorithm.


# Order of Deployment in the Namespace {#order}

Deployment experience, and the workstreams that provide it, can start
anywhere in the namespace. Protection cannot. A validator's
post-quantum protection for a name depends on every zone between its
trust anchor and that name, and so it arrives from the top down.

For the root zone, the trust anchors published by IANA
{{?RFC9718}} would need to include a post-quantum key, and validators
would need to be configured with it, for example using automated
trust anchor updates {{?RFC5011}}. The procedures for doing so, and
the timing of any change to the root zone's algorithms, are outside
the scope of this document: they belong to IANA as operator of the
root zone's key-signing key, with the consultation that has preceded
previous changes to that key. Until that happens, a validator applying
the policy in {{validators}} can obtain protection only below a trust
anchor configured locally for some other zone, which is rarely
practical.

The participants whose actions unlock protection for the most names
are therefore the root zone operators and the operators of top-level
domains, and the most useful early deployments of {{dualsign}} are in
those zones. The registry workstream matters to them too: a top-level domain registry
that cannot publish a DS record for a post-quantum algorithm in its
own zone cannot pass protection on to its children, and one that
cannot accept such records from its registrars has nothing to pass on.

This ordering does not mean that zones lower in the tree have to
wait. Zone operators that start {{dualsign}} early accumulate
experience, find implementation problems while they are cheap to fix,
and will already have post-quantum DS records in place when their
parents are ready.


# Operational Considerations

## Response Sizes and Transport {#transport}

This plan treats stream transports as the path on which DNSSEC with
post-quantum algorithms depends, and UDP as best-effort support for
resolvers that have not moved to them. Dual-signed responses often
exceed what can be carried reliably over UDP, and responses from zones
signed only with post-quantum algorithms often will too. Resolvers that
want post-quantum protection use stream transports anyway
({{validators}}), and encrypted transport between resolvers and
authoritative servers {{RFC9539}} adds confidentiality on the same
path.
Omitting signatures from UDP responses ({{dualsign}}) is a concession to
resolvers that still depend on UDP during the transition, not a
reason to keep depending on it.

Dual signing increases the size of zones in memory, of zone
transfers, and of responses. {{I-D.jabley-dnsop-selective-rrsig}}
limits the effect on UDP responses to resolvers that cannot receive
them, but cannot reduce the size of the DNSKEY RRSet, which includes
the post-quantum public keys and is always signed as a whole.

Resolvers that opt in to {{validators}} send more queries over stream
transports. Operators of authoritative servers for dual-signed zones
should expect traffic over stream transports to grow as such
resolvers become more common, and to provision for it.

## Multi-Signer and Outsourced Signing

Where a zone is served by more than one provider, each signing
independently {{?RFC8901}}, every provider needs to support the
post-quantum algorithm before it can be added to the zone. Where
signing is outsourced, the zone operator may not be able to choose
when its zone is dual-signed as in {{dualsign}}.

## Validator Configuration Options

Some validators offer an option to require that every RRSet be
signed with every algorithm in a zone's DS RRSet, such as the
"harden-algo-downgrade" option of Unbound {{UNBOUND-CONF}}, which is
off by default. That option is not
the policy described in {{validators}}: it applies to every algorithm,
not only to post-quantum ones, and it treats responses from which
signatures were omitted under {{I-D.jabley-dnsop-selective-rrsig}} as
bogus. {{Section 4.1 of I-D.jabley-dnsop-selective-rrsig}} describes
how implementations offering such an option can avoid that.

## Measurement

Decisions about when a zone can move to {{retirement}}, and about when an
algorithm's status in {{DNSKEY-IANA}} should change, depend on
knowing how many validators support the algorithm. The Extended DNS
Errors defined in {{I-D.jabley-dnsop-selective-rrsig}} and
{{I-D.jabley-dnsop-local-signing-algorithm-policy}}, and the rate at
which resolvers retry queries over stream transports, give operators
of authoritative servers and resolvers some indication of the
progress of {{validators}}. They only show resolvers that have already
opted in, however, and say little about the validators that
{{retirement}} would leave without validation. Deciding when to move to
{{retirement}} needs measurement of the whole population of validators,
for example with test zones signed only with the post-quantum
algorithm, as in {{INFER}}, and of the ability of the DNS to carry
large responses. Such measurement is outside the scope of this document.


# Security Considerations

The protection that each part of the plan provides is described in
{{workstreams}}.
In summary:

* The registry and authoritative workstreams provide no protection by
  themselves against a quantum-capable attacker. Their value is in
  making the resolver workstream effective and the final step possible.

* The resolver workstream protects only clients of validators that apply the policy
  in {{I-D.jabley-dnsop-local-signing-algorithm-policy}}, and only for
  names with a post-quantum chain of trust. While the zones above a
  name, including the root zone, are signed only with traditional
  algorithms, it protects nothing below them.

* The final step removes the downgrade for every validator that supports the
  remaining algorithm, at the cost of leaving validators that do not
  support it without validation for the zone.

The policy in {{validators}} protects only because it is keyed on the
authenticated DS RRSet or trust anchor; a policy triggered by the
signatures present in a response can be defeated by removing them
({{validators}}).

Protection against downgrade is for validators that choose it, and
they obtain every signature over a stream transport. Validators that
rely on UDP, and that may receive responses from which post-quantum
signatures were omitted, accept traditional signatures in any case,
and lose nothing they would otherwise have had.

A validator applying the policy in {{validators}} is exposed to the costs
listed in {{Section 5.4 of RFC6840}}, including the possibility that
an attacker able to modify responses can insert invalid post-quantum
signatures and cause authentic data to be treated as bogus.

Traditional public keys are published in the DNS, so an attacker who
obtains a cryptographically relevant quantum computer does not need to
have collected anything in advance. From that moment, such an attacker
could recover the private keys of any zone that still has a traditional
algorithm in its DS RRSet, and forge data in that zone and below it,
as seen by any validator that does not apply the policy in {{validators}}.
Only removing the traditional algorithm from the DS RRSet ({{retirement}}),
or the policy in {{validators}} for the validators that apply it, closes
that exposure. The value of this plan is limited by how much of it is
in place when such a computer exists.


# IANA Considerations

This document has no IANA actions.


--- back

# Summary of the Plan {#summary}

| Workstream | Action | Who acts | Protection |
|:------|:-------|:---------|:-----------|
| Registry | Accept DS records for new algorithms in EPP | Registries, registrars | None |
| Authoritative | Dual sign; omit PQ signatures over UDP where needed | Zone and server operators | None |
| Resolver | Require PQ signatures where the DS RRSet signals them; use stream transports | Resolver operators | Opted-in resolvers, names with a PQ chain of trust |
| Final step | Remove traditional algorithms from the DS RRSet | Zone operators | All validators that support the PQ algorithm; others lose validation |
{: title="Summary of the workstreams and final step"}


# Relationship to Other Work {#related}

{{?I-D.ietf-dnsop-multi-alg-rules}} relaxes the requirement that a
zone be signed with every algorithm in its DS RRSet, in some
circumstances. This plan does not depend on it: zones in {{dualsign}}
are fully signed with every algorithm, and only the composition of
UDP responses changes.


# Change History

This section is intended to be removed before publication.

## draft-jabley-dnsop-pq-dnssec-transition-01

Described the plan as three parallel workstreams, named for the
participants who principally have to act in them, and a final step,
instead of four numbered phases. Explained why none of the workstreams
is a prerequisite for starting another, and that protecting a
particular name depends on all of them. Acknowledged Bas Westerbaan,
who suggested the change.

Spelled RRSet consistently, named the models used in the note on the
use of AI tools, and added this change history.

Split the abstract into paragraphs. Updated the references to
companion drafts.


# Acknowledgments
{:numbered="false"}

Bas Westerbaan pointed out that the first three sets of work in this
plan can happen in parallel, and suggested calling them something
other than phases.

This document was prepared with the help of two AI tools. Claude Code
(Claude Opus 5.5, Anthropic) was used to explore ideas, to research prior work, to
check statements about other documents and IANA registries, and to
check the document for internal consistency. Lumo (Lumo Max 2.0, Proton) was
used for an independent review of the document before submission. The
text was written and edited by the author and by both tools, and it is
difficult to assess precisely how much each contributed. The author
reviewed the final text and is responsible for its content.
