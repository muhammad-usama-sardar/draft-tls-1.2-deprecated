---
title: "TLS 1.2 is Deprecated"
abbrev: "TLS 1.2 Deprecated"
category: info

docname: draft-usama-tls-1-2-deprecated-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "Security"
workgroup: "Transport Layer Security"
venue:
  group: "Transport Layer Security"
  type: "Working Group"
  mail: "tls@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/tls/"
  github: "muhammad-usama-sardar/draft-tls-1.2-deprecated"
  latest: "https://muhammad-usama-sardar.github.io/draft-tls-1.2-deprecated/draft-usama-tls-1-2-deprecated.html"

author:
 -
    fullname: "Muhammad Usama Sardar"
    organization: Technical University of Dresden
    abbrev: TU Dresden
    city: Dresden
    country: Germany
    email: "muhammad_usama.sardar@tu-dresden.de"

normative:
  RFC5246:
  RFC9851:

informative:
  NSA:
    author:
      org: NSA
    title: Immediate Actions to Push Toward Post-Quantum
    target: https://media.defense.gov/2026/Dec/01/2004039413/-1/-1/0/CSA_Immediate_Actions_Push_Toward_PQC.PDF
    date: December 2026
  I-D.intra-handshake-fail:

...

--- abstract

Following up on the decision not to add post-quantum support for TLS 1.2 (RFC9851) and based on the recent cryptanalytic advancements, the use of TLS 1.2 is deprecated.


--- middle

# Introduction {#intro}

While {{RFC9851}} specifies that post-quantum (PQ) for TLS 1.2 {{RFC5246}} will not be supported by the TLS WG, it allows for urgent security fixes.
Based on the recent cryptanalytic advancements and advisories such as {{NSA}}, this memo deprecates TLS 1.2.
That is, TLS 1.2 MUST NOT be used for new applications and the TLS WG will no longer be responsible for urgent security fixes for TLS 1.2.

TLS 1.3 has received significantly more formal analysis than TLS 1.2, and new applications requiring TLS MUST use TLS 1.3 with PQ instead of TLS 1.2.
Based on our formal analysis, we are not aware of any siginificant security concerns with TLS 1.3, except if remote attestation is prematurely embedded in it {{I-D.intra-handshake-fail}}.

# Security Considerations {#security}

The whole document is about security.


# IANA Considerations {#iana}

This document has no IANA actions.


--- back

# Acknowledgments
{:numbered="false"}

The author is funded by German Research Foundation ("Deutsche Forschungsgemeinschaft.")

We would like to thank Erik Nygren and John Preuß Mattsson.
