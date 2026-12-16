%%%
title = "Root Zone Priming with DELEGPARAM"
abbrev = "DELEGPARAM Priming"
docName = "draft-arends-delegparam-priming-00"
category = "std"

ipr = "trust200902"
area = "Operations and Management"
workgroup = "Deleg"
keyword = ["Internet-Draft"]

[seriesInfo]
name = "Internet-Draft"
value = "draft-arends-delegparam-priming-00"
stream = "IETF"
status = "standard"

[pi]
toc = "yes"

[[author]]
initials = "R."
surname = "Arends"
fullname = "Roy Arends"
organization = "ICANN"

[author.address]
email = "roy.arends@icann.org"

[author.address.postal]
country = "Guernsey"

[[author]]
initials = "D."
surname = "Wessels"
fullname = "Duane Wessels"
organization = "Verisign"

[[author]]
initials = "D."
surname = "Blacka"
fullname = "David Blacka"
organization = "Verisign"
%%%

.# Abstract

A recursive resolver uses locally configured hints to obtain current information about the authoritative servers for the root zone. This document specifies how a resolver can use DELEGPARAM records as hints and prime its cache by querying for the DELEGPARAM RRset at the root zone apex. The resolver can authenticate the root server addresses and associated parameters as a single RRset using DNSSEC.

{mainmatter}

# Introduction

The priming procedure in [@!RFC9609] makes use of NS and address records. The root zone contains an NS RRset at its apex. A resolver that knows the address of one reachable root server can ask that server for the current NS RRset for the root. The response normally also contains address records for the root server names.

DELEG Aware Resolvers have the ability to use additional parameters to contact nameservers. These additional parameters are emitted using a DELEG RRset. A DELEG
RRset resides on the parent side of a zone cut. There is no parent
zone in which to publish a DELEG RRset for the root, and a DELEG
RRset cannot occur at the apex of the zone it delegates.

[@!I-D.ietf-deleg] also defines the DELEGPARAM record. It has the
same format as a DELEG record and does not create a delegation.
The root zone can therefore publish a DELEGPARAM RRset at its apex
to be used for priming.

This document defines a use of DELEGPARAM in which the resolver
already knows the owner name of the RRset it needs. No DELEG record
refers the resolver to that name. The resolver asks for the RRset
directly, validates it, and uses it to construct its list of servers
for the root zone.

An important benefit of DELEGPARAM priming is that root server IP addresses can be validated with DNSSEC.
In fact, all data provided in a DELEGPARAM RRset can be validated.
This includes possible future use of encrypted trasnport signaling for root name servers.
With NS priming, however, root server IP addresses in the priming response cannot be validated
because those addresses are considered non-authoritative in the current root server naming scheme.

This procedure supplements [@!RFC9609]. It does not change the
processing of referrals, the contents required of the apex NS RRset,
or the operation of resolvers that use NS priming exclusively.

# Terminology

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY",
and "OPTIONAL" in this document are to be interpreted as described in
BCP 14 [@!RFC2119] [@!RFC8174] when, and only when, they appear in all
capitals, as shown here.

SLIST is the list of candidate servers used by the resolver algorithm
in [@!RFC1034]. This document refers to the SLIST for the root zone
as the root server list.

DELEGPARAM hints are a locally configured set of DELEGPARAM records
with owner name "." and class IN. The term "priming RRset" refers to
the IN DELEGPARAM RRset obtained from the root zone at that name.

# Publication in the Root Zone

To support this procedure, the root zone publishes and
signs the DELEGPARAM priming RRset. The RRset MUST contain server addresses
that can be used without first resolving a domain name. The root zone
DELEGPARAM RRset SHOULD publish all server IPv4 and IPv6 addresses intended for general use
by iterative resolvers.

Each record intended for priming MUST contain server-ipv4,
server-ipv6, or both, as specified in [@!I-D.ietf-deleg]. Addresses
SHOULD be grouped in one record only when all other parameters in
that record apply to every address in the group.

For example, the following fragment describes two fictitious
dual-stack root servers. The addresses are reserved for documentation.

~~~
. 86400 IN DELEGPARAM ( server-ipv4=192.0.2.1
                        server-ipv6=2001:db8:1::1 )
. 86400 IN DELEGPARAM ( server-ipv4=192.0.2.2
                        server-ipv6=2001:db8:2::1 )
~~~

A specification defining additional parameters for an encrypted
transport can use this mechanism to make those parameters available
at priming time. Such a specification needs to define how the
resolver authenticates the server and how the parameters apply to
the addresses in the record. This document defines no transport
parameters.

# Resolver Operation

## Initial Configuration

A resolver implementing this procedure MUST have DELEGPARAM hints
and a trust anchor for the root zone. These are separate configuration
items. The hints tell the resolver where to send a priming query. The trust
anchor enables the resolver to authenticate the response.

The hints SHOULD include addresses for multiple independently operated
root servers and SHOULD cover both address families. They MAY include
transport parameters usable for the first query. At installation time
the hints can be a copy of the published priming RRset.

The resolver MUST keep the hints separate from cached DNS data.
In particular, it MUST NOT answer a client's DELEGPARAM query from
the hints. A TTL in a hints file does not determine the lifetime of
the local configuration.

## Selecting Candidate Servers {#selection}

The following rules apply both to the hints and to the priming RRset.

1. Process each record independently using the syntax, key support,
   mandatory key, and record validity rules of [@!I-D.ietf-deleg].
   Ignore any record that fails those checks.
2. Ignore records containing server-name or include-delegparam.
   The resolver MUST NOT initiate subsidiary name resolution to
   obtain addresses for this procedure.
3. For each supported address family, add the addresses from the
   corresponding server information key to the candidate list,
   retaining the applicable parameters from that record. Omit
   candidates that cannot be used under local transport policy.

In ordinary DELEG processing, the check for references at or below
the delegated name uses the original DELEG owner name, including
when processing an included DELEGPARAM record. This specification requires no
originating DELEG record. The restriction in step 2 ensures that
priming has no dependency on the very service being initialized.
It does not change the checks applied when processing a referral.

## Sending the Query

When the resolver needs a root server list and lacks usable cached
data, it constructs an initial list from the hints as described in
[@!selection]. It SHOULD select at random among equally suitable
candidates to distribute the initial queries.

The resolver sends a standard DNS query [@!RFC1035] with QNAME ".",
QCLASS IN, QTYPE DELEGPARAM, and RD clear. It MUST include an EDNS
OPT record [@!RFC6891] with the DO bit set [@!RFC4035]. It need
not signal support for any delegation type ([@?I-D.ietf-dnsop-delext] Section 5.1) to obtain this answer.

The resolver MAY use an encrypted transport specified in the hints
if it can securely establish that transport without first performing DNS
additional
resolution. A transport authentication requirement imposed by local
policy applies to this exchange as well as to subsequent queries.

On receiving a truncated UDP response, the resolver MUST retry over
TCP [@!RFC7766] or another permitted transport capable of delivering
the complete response. It MUST NOT construct a list from a partial
RRset.

## Authenticating the Answer

The resolver MUST check that the response matches the outstanding
query. A successful priming response is an authoritative response
with RCODE NOERROR containing the requested RRset at "." in the
Answer section.

The resolver MUST validate the priming RRset using the root trust
anchor in accordance with [@!RFC4035]. If it needs
the root DNSKEY RRset to do so, it can query a server from the
initial list for ". IN DNSKEY" with DO set. Implementations MUST
allow this DNSKEY query to proceed while priming is pending.
Otherwise the two operations could wait indefinitely for each other.

Only an RRset with validation status Secure is eligible for use by
this procedure. The resolver constructs a new list from that RRset
as described in [@!selection]. Priming succeeds when this list
contains at least one usable candidate.

The resolver caches the validated RRset and replaces the provisional
list with the new list. An address absent from the new list MUST NOT
be retained solely because it appeared in the hints. The resolver
MUST NOT synthesize NS, A, or AAAA RRsets from the priming RRset.

## Refresh

The resolver MUST respect the cache lifetime of the validated RRset,
including the limits imposed by its RRSIGs in [@!RFC4035]. It MAY
refresh the RRset before expiry using a server from the current list.
Resolvers that prefetch SHOULD vary the refresh time to avoid
synchronized queries.

A failed refresh does not invalidate an unexpired, validated RRset.
Once that RRset expires, the resolver MUST cease using it as current
authenticated data. It can repeat the procedure using the configured
hints. If all servers in the current list become unreachable, the
resolver MAY return to the hints before expiry to obtain a fresh
RRset.

## Failure and Coexistence with NS Priming

A timeout, a server error, or a response that fails validation does
not establish that the root zone lacks a DELEGPARAM RRset. The
resolver SHOULD try another candidate. It MUST bound retries, share
outstanding priming work among concurrent queries, and apply backoff
after repeated failures.

A validated denial of existence for DELEGPARAM at "." establishes
that the root zone does not currently publish the RRset. The resolver
SHOULD respect the negative cache lifetime before trying again.

A resolver configured to permit NS priming MAY use [@!RFC9609] after
authenticated denial, exhaustion of candidates, or receipt of a
validated RRset with no usable records. This is a separate priming
operation. The resolver MUST NOT treat the resulting addresses as
authenticated by DELEGPARAM.

A resolver configured to require authenticated DELEGPARAM priming
MUST NOT fall back to NS priming. If it has no usable authenticated
list, it MUST fail resolution that depends on that list. Queries
answerable from other valid cache entries are unaffected.

# Deployment Considerations

Root servers require no special priming response logic. They serve
the apex DELEGPARAM RRset as ordinary authoritative data. A resolver
can implement this procedure independently of its support for DELEG
in referrals.

During deployment, publishers SHOULD check that the signed response
fits within the UDP payload sizes commonly advertised by resolvers.
Repeated parameters and multiple signatures during a key rollover
can materially increase the response size. Publishers SHOULD test
the complete response over both UDP and TCP before changing the
RRset.

When changing addresses, operators SHOULD introduce new addresses
before retiring old ones. An overlap of one RRset TTL allows existing
caches to refresh but does not update installed hints. Operators
should also account for the distribution cycle of resolver software
and hints files.

Resolvers serving a local copy of the root zone as described in
[@!RFC8806] do not need this procedure to locate that copy.

# Security Considerations

An attacker who modifies the hints can direct the initial query to
a server of the attacker's choosing. With an independently maintained
root trust anchor, the attacker cannot thereby cause the resolver
to accept forged priming data. The attacker can still prevent
priming, observe queries, or replay previously signed data while
its signatures remain valid. Hints and trust anchors SHOULD be
distributed over authenticated channels. Trust anchor maintenance,
including automated updates under [@!RFC5011], is a separate
operation.

An attacker can suppress DELEGPARAM responses to induce fallback
where local policy permits it. Operators who wish to permit fallback
only during initial deployment can restrict it to authenticated
denial of existence. This policy trades availability during a
network failure for resistance to downgrade.

Parameters learned in the response cannot protect the query that
obtained them. A resolver requiring encryption from the first packet
needs sufficient authenticated local configuration to establish
that connection. DNSSEC validation alone provides no confidentiality.

# IANA Considerations

This document requests no action from IANA.

{backmatter}
