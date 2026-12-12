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
  rfc9846: DOI.10.17487/RFC9846
  RFC5246:
  RFC9851:
  RFC9852:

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

Following up on the decision (RFC9851 and RFC9852) not to add post-quantum support for TLS 1.2 and based on the recent cryptanalytic advancements, the use of TLS 1.2 is deprecated.


--- middle

# Introduction {#intro}

While {{RFC9851}} and {{RFC9852}} specify that Post-Quantum Cryptography (PQC) for TLS 1.2 {{RFC5246}} will not be supported by the TLS WG, it allows for urgent security fixes.
Based on the recent cryptanalytic advancements and advisories such as {{NSA}}, this memo deprecates TLS 1.2.
That is:

- new applications MUST NOT negotiate TLS 1.2 and
- the TLS WG will no longer be responsible for urgent security fixes for TLS 1.2.

TLS 1.3 {{rfc9846}} has received significantly more formal analysis than TLS 1.2, and new applications requiring TLS MUST use TLS 1.3 with PQC instead of TLS 1.2.
Based on our formal analysis and literature review, we are not aware of any significant security concerns with TLS 1.3 with PQC, except if remote attestation is prematurely embedded in it {{I-D.intra-handshake-fail}}.

# Comparison with RFC9851 and RFC9852
{{RFC9851}} and {{RFC9852}} allow for urgent security fixes and some exceptions (cf. Section 4 of {{RFC9851}}). This document allows no further changes in TLS 1.2 {{RFC5246}} without any exception.

# Security Considerations {#security}

The whole document is about security.


# IANA Considerations {#iana}

This document has no IANA actions.


--- back

# Acknowledgments
{:numbered="false"}

The author is funded by German Research Foundation ("Deutsche Forschungsgemeinschaft.")

We would like to thank Erik Nygren and John Preuß Mattsson.
