---
v: 3
docname:  draft-ietf-lamps-attestation-freshness-latest
cat: std
ipr: trust200902
consensus: 'true'
submissiontype: IETF
lang: en
pi:
  rfcedstyle: yes
  toc: yes
  tocindent: yes
  sortrefs: yes
  symrefs: yes
  strict: yes
  comments: yes
  inline: yes
  text-list-symbols: -o*+
  docmapping: yes
title: Requesting a Freshness Nonce for Attestations in Certificate Signing Requests
abbrev: Freshness for Attestations in CSRs
area: sec
wg: LAMPS Working Group
keyword:
- Remote Attestation
- Certificate Signing Request
- Certificate Management Protocol (CMP)
- Enrollment over Secure Transport (EST)
- Certificate Management over CMS (CMC)
date: 2026
venue:
  group: "Limited Additional Mechanisms for PKIX and SMIME (LAMPS)"
  type: "Working Group"
  mail: "spasm@ietf.org"
  arch: "https://mailarchive.ietf.org/arch/browse/spasm/"
  github: "lamps-wg/lamps-attestation-freshness"
stand_alone: yes
author:
 -    ins: H. Tschofenig
      name: Hannes Tschofenig
      org: Siemens
      abbrev: Siemens
      street: Werner-von-Siemens-Strasse 1
      code: '80333'
      city: Munich
      country: Germany
      email: hannes.tschofenig@gmx.net
 -    ins: H. Brockhaus
      name: Hendrik Brockhaus
      org: Siemens
      abbrev: Siemens
      street: Werner-von-Siemens-Strasse 1
      code: '80333'
      city: Munich
      country: Germany
      email: hendrik.brockhaus@siemens.com
      uri: https://www.siemens.com
 -    ins: J. Mandel
      name: Joe Mandel
      org: AKAYLA, Inc.
      abbrev: AKAYLA
      email: joe@akayla.com
 -    ins: S. Turner
      name: Sean Turner
      org: sn3rd
      email: sean@sn3rd.com

normative:
  RFC2119:
  RFC8174:
  RFC8126:
  RFC9111:
  I-D.ietf-lamps-csr-attestation:
  RFC9810:
  RFC7030:
  RFC7252:
  RFC9148:
  RFC9175:
  RFC8615:
  RFC8610:
  RFC9741:
  RFC8259:
  RFC4648:
  RFC6838:
  RFC8949:
  RFC9334:
  RFC9482:
  RFC9811:
  RFC10002:
  X.680:
    target: https://www.itu.int/rec/T-REC.X.680
    title: >
      Information Technology - Abstract Syntax Notation One (ASN.1):
      Specification of basic notation
    author:
      org: ITU-T
    date: '2021-02'
    seriesinfo:
      ITU-T Recommendation X.680
  X.690:
    target: https://www.itu.int/rec/T-REC.X.690
    title: >
      Information Technology - ASN.1 encoding rules:
      Specification of Basic Encoding Rules (BER),
      Canonical Encoding Rules (CER)
      and Distinguished Encoding Rules (DER)
    author:
      org: ITU-T
    date: '2021-02'
    seriesinfo:
      ITU-T Recommendation X.690
informative:
  I-D.ietf-rats-reference-interaction-models:
  RFC2986:
  RFC4211:
  RFC6265:
  RFC8295:
  RFC9483:
  RFC9684:
  RFC9783:
  RFC9711:
  RFC9999:

--- abstract

Attestation statements included in a Certificate Signing Request (CSR) may convey Evidence or Attestation Results. During certificate enrollment, a Certification Authority or Registration Authority (CA/RA), acting as a Relying Party, may need to determine whether the conveyed attestation statements satisfy its freshness requirements.

One mechanism for establishing freshness is the use of nonces. Depending on the attestation model and the underlying attestation technology, a nonce provided by the CA/RA can be used to establish the freshness of Evidence or Attestation Results.

This document specifies how an end entity requests such a nonce from a CA/RA using certificate lifecycle management protocols. It defines nonce request and response message formats and their protocol bindings for the Certificate Management Protocol (CMP), Enrollment over Secure Transport (EST), and Certificate Management over CMS (CMC), including optional attestation-type-specific information.

--- middle

# Introduction {#Introduction}

{{I-D.ietf-lamps-csr-attestation}} specifies how attestation statements can be conveyed in a Certificate Signing Request (CSR) using Public-Key Cryptography Standards (PKCS) #10 {{RFC2986}} or the Certificate Request Message Format (CRMF) {{RFC4211}}. These statements can contain Evidence, Endorsements, or Attestation Results, as described in the Remote ATtestation procedureS (RATS) Architecture {{RFC9334}} and in {{I-D.ietf-lamps-csr-attestation}}.

During certificate enrollment, a Certification Authority or Registration Authority (CA/RA) acts as a Relying Party that uses attestation statements to support its certificate issuance decision. When Evidence is conveyed in a CSR, it is appraised by a Verifier, which may be co-located with the CA/RA. When an Attestation Result is conveyed, the CA/RA evaluates that result according to its appraisal policy. In either case, the CA/RA may require the attestation statements to satisfy freshness requirements applicable to the current certificate enrollment transaction.

{{Section 10 of RFC9334}} describes several mechanisms for establishing the freshness of Evidence and Attestation Results, including timestamps, nonces, and epoch identifiers. A nonce-based mechanism allows an appraising entity to associate the production of Evidence or an Attestation Result with a particular challenge. However, establishing the freshness of Evidence or an Attestation Result does not necessarily establish the recency of each individual Claim contained in it.

{{Section 5 of RFC9334}} describes two attestation models: the Background-Check Model and the Passport Model. In the Background-Check Model, Evidence is conveyed to the CA/RA and appraised by a Verifier. A nonce provided by the CA/RA can be used by the Attester when producing Evidence. In the Passport Model, the CA/RA receives an Attestation Result produced by a Verifier. Freshness of this result can be established using different mechanisms, including timestamps or nonces. When a nonce provided by the CA/RA is used, the applicable attestation technology needs to support a verifiable binding between that nonce and the Attestation Result.

This document specifies how an end entity can request a nonce from a CA/RA using certificate lifecycle management protocols, namely Certificate Management Protocol (CMP) {{RFC9810}}, Enrollment over Secure Transport (EST) {{RFC7030}}, and Certificate Management over Cryptographic Message Syntax (CMS), also known as CMC {{RFC10002}}. The nonce request and response messages can be used to obtain a nonce for the production of Evidence or Attestation Results, depending on the applicable attestation model and technology.

The specification defines the transport of the nonce and optional attestation-type-specific information. It does not define how nonces are incorporated into Evidence or Attestation Results, how the corresponding freshness checks are performed, or how the underlying attestation protocols operate.

The following topics are also outside the scope of this document and are either covered by other specifications or left to implementations and deployments:

- Whether a CSR requires one or more nonces.
- How the end entity conveys a received nonce to an Attester or Verifier.
- Whether the CA/RA generates a nonce locally or obtains it from a Verifier.
- How the CA/RA communicates with the Verifier in the Background-Check Model and how the end entity communicates with the Attester and Verifier in the Passport Model.
- The definition of other freshness mechanisms, such as timestamp-based or epoch-based freshness.

# Terminology and Requirements Language

The key words "MUST", "MUST NOT", "REQUIRED", "SHALL", "SHALL NOT",
"SHOULD", "SHOULD NOT", "RECOMMENDED", "NOT RECOMMENDED", "MAY", and
"OPTIONAL" in this document are to be interpreted as described in
BCP 14 {{RFC2119}} {{RFC8174}} when, and only when, they appear in all
capitals, as shown here.

This document uses RATS and Public Key Infrastructure using X.509 (PKIX)
terminology as described in
{{Section 3 of I-D.ietf-lamps-csr-attestation}}. It also uses terminology from
the applicable certificate lifecycle management protocols: CMP {{RFC9810}}, EST {{RFC7030}}, and CMC {{RFC10002}}.

The term "attestation statement" is used as in {{I-D.ietf-lamps-csr-attestation}}
and refers to the content conveyed in an `AttestationStatement` structure. In this
document, the relevant attestation statements are those that convey Evidence or
Attestation Results, since freshness requirements apply to them. The terms
"Evidence" and "Attestation Result" are used when the distinction matters.
`AttestationStatement` and `AttestationBundle` denote the corresponding ASN.1 types.

# Architecture and Message Formats {#Architecture}

According to {{I-D.ietf-lamps-csr-attestation}}, a CSR can contain an `AttestationBundle` consisting of multiple `AttestationStatement` structures and multiple certificates for validating those attestation statements. An attestation statement can contain Evidence or an Attestation Result that may require a freshness proof. This document describes how an end entity can use CMP {{RFC9810}}, EST {{RFC7030}}, and CMC {{RFC10002}} to request a freshness nonce from the CA/RA for attestation statements to be included in a CSR.

The end entity sends a nonce request message with the following fields:

- `len`: In this OPTIONAL field, the end entity can specify the desired length of
  the requested nonce in bytes as a value between 8 and 64.
- `reqTypeInfo`: This OPTIONAL structure groups the type-specific information
  for the nonce request. It contains:
  - `type`: This field specifies the type of the `reqInfo` structure.
  - `reqInfo`: This OPTIONAL field contains the type-specific content that the
    CA/RA requires to generate `respInfo`.

The CA/RA can return the requested nonce in a nonce response message together
with information specific to the generation of the attestation statement.

The nonce response message has the following fields:

- `nonce`: This field MUST contain the nonce if the CA/RA is able and willing to
  provide it. If a specific length was requested, the CA/RA SHOULD provide a
  nonce of that size. If the CA/RA does not need a proof of freshness, the nonce MUST be zero-length.
- `expiry`: In this OPTIONAL field, the CA/RA can indicate in seconds, as a
  non-negative integer value, how long it expects the nonce to remain acceptable;
  the end entity therefore needs to convey the CSR containing the attestation
  statements promptly. The field is only a hint to the end entity about how long the CA/RA
  (Relying Party and possibly the Verifier) anticipates storing state. If this field is absent, no indication about the
  expected lifetime of the nonce is provided. An end entity MAY send attestation
  statements containing this nonce even after the indicated period has elapsed. It
  is then up to the CA/RA to decide whether to accept the attestation statements.
- `respTypeInfo`: This OPTIONAL structure groups the type-specific information
  for the nonce response. It contains:
  - `type`: This field specifies the type of the `respInfo` structure. The type
    in the nonce response message is defined by the type in the nonce request
    message.
  - `respInfo`: This OPTIONAL field contains the type-specific content requested
    by the end entity for generating the attestation statements.

This document does not further specify the content of the `reqInfo` and `respInfo`
structures; those structures must be defined elsewhere. Each definition must
assign an object identifier (OID) and specify the exact content of the corresponding
field. The definition of the `reqInfo` structure must also specify the type of the expected
`respInfo` structure. The message structure and the `reqInfo` or `respInfo` structures
can use different encodings. For example, an Abstract Syntax Notation One (ASN.1)
{{X.680}} message can contain `reqInfo` or `respInfo` encoded as JavaScript Object
Notation (JSON) {{RFC8259}}, if necessary. The `reqInfo` structure may be used to
provide the required information to the CA/RA to route the nonce request
to the appropriate Verifier when multiple Verifiers are supported. The `respInfo`
structure may be used to convey Generic Information Elements
({{Section 6 of I-D.ietf-rats-reference-interaction-models}}) such as Attesting
Environment IDs and Claim Selection. {{appx-tpm-pcr-example}} provides an
informative example using a Trusted Platform Module (TPM) Platform Configuration
Register (PCR) selection.

The generic message flow in the Background-Check Model between the end entity and the CA/RA is shown in {{fig-msgFlow}}.

~~~~ aasvg
end entity                    CA/RA
device with Attester       Relying Party                 Verifier
    |                           |                            |
    |  certificate lifecycle    |                            |
    |    management protocol    |                            |
    |<------------------------->|                            |
    |  request nonce            |                            |
    |-------------------------->|                            |
    |                           |  request nonce (optional)  |
    |                           |--------------------------->|
    |                           |  nonce (optional)          |
    |                           |<---------------------------|
    |  nonce                    |                            |
    |<--------------------------|                            |
    |  CSR with Evidence        |                            |
    |-------------------------->|                            |
    |                           |  Evidence                  |
    |                           |--------------------------->|
    |                           |  Attestation Results       |
    |                           |<---------------------------|
    |  certificate              |                            |
    |<--------------------------|                            |
    |                           |                            |
~~~~
{: #fig-msgFlow title="Message Flow in Background-Check Model"}

The nonce request and response messages MUST be transferred within the same
Public Key Infrastructure (PKI) management operation context as the certification
request and response messages. This context is provided by the certificate lifecycle
management protocol being used and allows the CA/RA to unambiguously associate the
provided nonce with the attestation statements in the CSR.
This association is required because the CA/RA treats the attestation statements carried
in the CSR as opaque and therefore cannot rely on inspecting them to determine
which previously issued nonce applies to that CSR.

The nonce request and nonce response messages allow the end entity to request
only one nonce and one `respInfo` structure from the CA/RA. If the end entity
wants to include multiple attestation statements in a CSR, it can use the
composite device model described in {{Section 3.3 of RFC9334}} together with
a Conceptual Messages Wrapper (CMW) {{RFC9999}} structure, as described in
{{Section 4.3 of I-D.ietf-lamps-csr-attestation}}. The lead Attester
should then pass the nonce, or a value derived from it if the selected
attestation statement type defines a deterministic nonce transformation
(see {{operations}}), to the sub-Attesters. {{fig-lead-Attester}} shows an
example of how a nonce can be distributed among several Attesters in an end
entity. If multiple `respInfo` structures are required, the `reqInfo` and `respInfo`
structures can also use a CMW.

~~~~ aasvg
                      .---------.
                      |  CA/RA  |
                      '---------'
                         |   ^
                    nonce|   |CSR
                         |   |
                         |   |
                         |   |
.------------------------v---|------------------------------------.
|            .-----------------------------.                      |
|            |certificate management client|                      |
|            '-----------------------------'                      |
|                        |   ^                                    |
|                        |   |                                    |
| .----------------------|---|-------.                            |
| | .-------------.      |   | Evidence-collection CMW            |
| | | target A    |     n|   | 1: CMW(Evidence(Attester A)        |
| | | environment |     o|   | 2:     Evidence(Attester B)        |
| | '-------------'     n|   | 3:     Evidence(Attester C))       |
| |       |             c|   |       |                            |
| |       |collect      e|   |       |  nonce      .------------. |
| |       |Claims        |   |       |------------>| Attester B | |
| |       |              v   |       |<------------|            | |
| |       |          .-------------. |  Evidence B '------------' |
| |       |          | attesting   | |                            |
| |       '--------->| environment | |  nonce      .------------. |
| |                  '-------------' |------------>| Attester C | |
| |        Attester A                |<------------|            | |
| '-----------Lead Attester----------'  Evidence C '------------' |
|                                                                 |
'------------------------------end entity-------------------------'
~~~~
{: #fig-lead-Attester title="Composite Device in the Background-Check Model"}

The interaction between the end entity and the CA/RA in the Background-Check Model is illustrated in {{fig-msg}}.

~~~~ aasvg
end entity                                      CA/RA
==========                                  =============

                 ------ nonce request ----->

                                           Verify request
                                           Generate or obtain nonce*
                                           Create response

                 <---- nonce response ------
                       (nonce, expiry)

Generate key pair
Generate Evidence*
Generate certification
  request message

                 -- certification request -->
                +Evidence including nonce

                                           Verify request
                                           Verify Evidence*
                                           Check freshness/replay*
                                           Issue certificate
                                           Create response

                <-- certification response --

Handle response
Store certificate

*: These steps can require interactions with the Attester (on the
   end entity side) and with the Verifier (on the CA/RA side).
~~~~
{: #fig-msg title="Exchange with Nonce and Evidence in the Background-Check Model"}

The following sections define the generic data structures for nonce request and
nonce response message content. CMP and CMC use ASN.1, while EST uses JSON and
Concise Binary Object Representation (CBOR) {{RFC8949}}, both defined using the
Concise Data Definition Language (CDDL) {{RFC8610}}.

## ASN.1 Representation {#ASN.1}

This section defines nonce request and nonce response message content as ASN.1 types for use in
CMP, see {{CMP}}, and CMC, see {{CMC}}. Nonce values conveyed as ASN.1 OCTET STRING values
in CMP and CMC are between 8 and 64 bytes in length. A zero-length OCTET STRING indicates
that the CA/RA does not require proof of freshness for the upcoming certification request.

~~~~
ATTESTATION-NONCE-REQUEST ::= TYPE-IDENTIFIER

AttestationNonceRequestSet ATTESTATION-NONCE-REQUEST ::= {
    ... -- None defined in this document --
}

ATTESTATION-NONCE-RESPONSE ::= TYPE-IDENTIFIER

AttestationNonceResponseSet ATTESTATION-NONCE-RESPONSE ::= {
    ... -- None defined in this document --
}

NonceRequestTypeInfo ::= SEQUENCE {
    type         ATTESTATION-NONCE-REQUEST.&id(
                     {AttestationNonceRequestSet}),
    -- identifies the nonce-request syntax for the selected
    --   attestation statement type
    reqInfo      ATTESTATION-NONCE-REQUEST.&Type(
                     {AttestationNonceRequestSet}{@type}) OPTIONAL
    -- contains type-specific nonce-request information
}

NonceResponseTypeInfo ::= SEQUENCE {
    type         ATTESTATION-NONCE-RESPONSE.&id(
                     {AttestationNonceResponseSet}),
    -- identifies the nonce-response syntax for the selected
    --   attestation statement type
    respInfo     ATTESTATION-NONCE-RESPONSE.&Type(
                     {AttestationNonceResponseSet}{@type}) OPTIONAL
    -- contains type-specific nonce-response information
}

NonceRequest ::= SEQUENCE {
    len          INTEGER (8..64) OPTIONAL,
    -- indicates the desired length of the requested nonce
    reqTypeInfo  NonceRequestTypeInfo OPTIONAL
}

NonceResponse ::= SEQUENCE {
    nonce        OCTET STRING (SIZE(0 | 8..64)),
    -- contains the nonce, preferably of length len
    -- a zero-length OCTET STRING indicates that no proof of
    --   freshness is required
    expiry       INTEGER (0..MAX) OPTIONAL,
    -- hint indicating how long in seconds the nonce issuer
    --   expects the nonce to remain acceptable
    respTypeInfo NonceResponseTypeInfo OPTIONAL
}
~~~~

## CDDL Representation {#CDDL}

This section provides a CDDL {{RFC8610}} definition for the JSON and CBOR nonce
request and nonce response message content. The nonce-request rule applies to
both JSON and CBOR. The nonce-response-json and nonce-response-cbor rules define
the encoding-specific representation of the nonce value. For JSON, the
base64url-nonce rule uses the `.b64u` control operator defined in {{RFC9741}} to
express that the text string is the unpadded base64url encoding of a nonce value
between 8 and 64 bytes in length, see also {{EST-https}}.

~~~~ cddl
nonce-request = {
  ? "len": nonce-length,
  ? "reqTypeInfo": nonce-request-type-info
}

nonce-request-type-info = {
  "type": dotted-decimal-oid,
  ? "reqInfo": any
}

nonce-response-json = {
    "nonce": json-nonce,
  ? "expiry": uint,
  ? "respTypeInfo": nonce-response-type-info-json
}

nonce-response-type-info-json = {
  "type": dotted-decimal-oid,
  ? "respInfo": any
}

nonce-response-cbor = {
    "nonce": cbor-nonce,
  ? "expiry": uint,
  ? "respTypeInfo": nonce-response-type-info-cbor
}

nonce-response-type-info-cbor = {
  "type": dotted-decimal-oid,
  ? "respInfo": any
}

nonce-length = 8..64
cbor-nonce = h'' / bstr .size (8..64)
json-nonce = "" / base64url-nonce
base64url-nonce = tstr .b64u (bstr .size (8..64))
dotted-decimal-oid = tstr
~~~~


# Use with CMP {#CMP}

The nonce request and nonce response message content is conveyed as ASN.1 content,
see {{ASN.1}}, in a general message (`genm`) {{Section 5.3.19 of RFC9810}}
and general response (`genp`) {{Section 5.3.20 of RFC9810}}, respectively.

~~~~
GenMsg:    {id-it TBD1}, NonceRequest
GenRep:    {id-it TBD2}, NonceResponse

id-it-nonceRequest OBJECT IDENTIFIER ::= { id-it TBD1 }
NonceRequestValue ::= NonceRequest

id-it-nonceResponse OBJECT IDENTIFIER ::= { id-it TBD2 }
NonceResponseValue ::= NonceResponse
~~~~

When CMP is transferred over HTTP, the OPTIONAL `<operation>` path segment
defined in {{Section 3.4 of RFC9811}} MAY be used for the nonce request message.

| Operation | Path segment |
| --- | --- |
| Get Attestation Freshness Nonce over HTTP | `getnonce` |

When CMP is transferred over the Constrained Application Protocol (CoAP)
{{RFC7252}}, the OPTIONAL `<operation>` path segment
defined in {{Section 2.1 of RFC9482}} MAY be used for the nonce request message.

| Operation | Path segment |
| --- | --- |
| Get Attestation Freshness Nonce over CoAP | `nonce` |

To ensure that the nonce request and response messages are associated with the subsequent
request and response messages used to transmit the CSR, the transaction identifier specified in
{{Section 5.1.1 of RFC9810}} MUST be used.

The following example shows the relevant fields of a nonce request and nonce
response message exchange in which the end entity requests a nonce with a
length of 32 bytes:

~~~
PKIMessage.header
   transactionID = <T1>
   senderNonce   = <N1>
PKIMessage.body
   genm
      {id-it-nonceRequest, NonceRequest {len 32}}

PKIMessage.header
   transactionID = <T1>
   senderNonce   = <N2>
   recipNonce    = <N1>
PKIMessage.body
   genp
      {id-it-nonceResponse,
       NonceResponse {nonce <32 bytes>, expiry 600}}
~~~

The subsequent request message used to transmit the CSR, for example an
`ir`, `cr`, `kur`, or `p10cr` message, uses the same `transactionID` value
`<T1>`.

In the event of an error or if the CA/RA is unable or unwilling to
provide the requested nonce, CMP offers several ways to indicate this. Which
variant fits depends on the circumstances.

- Respond with an error message containing an appropriate `PKIFailureInfo` bit
  as defined in {{RFC9810}}, see also {{RFC9483}}.
- If HTTP or CoAP is used for transferring the general message, return a status code
  on transfer level as described in {{RFC9811}} or {{RFC9482}}.

# Use with EST {#EST}

The nonce request and nonce response message content is conveyed as JSON {{RFC8259}}
or CBOR {{RFC8949}} according to the CDDL definition, see {{CDDL}}, between the end
entity (EST client) and the CA/RA (EST server). An EST server that supports this
specification MUST provide an EST endpoint with
the path segment `getnonce` when EST is transferred over HTTPS and with the path
segment `nonce` when EST is transferred over secure CoAP.

| Operation | Path segment | Details |
| --- | --- | --- |
| Get Attestation Freshness Nonce over HTTP | `getnonce` | {{EST-https}} |
| Get Attestation Freshness Nonce over CoAP | `nonce` | {{EST-coaps}} |

Depending on whether additional parameters are to be transferred, the end entity
uses either the `GET` or `POST` method:

- The `GET` method MUST be used if no optional content is to be transferred.
- The `POST` method MUST be used if nonce request message content encoded in JSON
  or CBOR is to be transferred.

## EST over HTTPS {#EST-https}

If the nonce request and nonce response message content is transferred over HTTPS,
the specification in {{RFC7030}} applies.

The JSON nonce request object is formally described by the nonce-request CDDL
rule in {{CDDL}}. The JSON nonce response object is formally described by the
nonce-response-json CDDL rule in {{CDDL}}.

The JSON structure has the following members:

- The OPTIONAL "len" and "expiry" members, if present, MUST be unsigned
  integers.
- The "nonce" member MUST either contain a zero-length string or the nonce
  value between 8 and 64 bytes in length conveyed as a JSON string containing
  the unpadded base64url encoding, as specified in {{Section 5 of RFC4648}}.
  Such encodings are between 11 and 86 characters in length.
- The OPTIONAL "reqTypeInfo" member (in requests) and "respTypeInfo" member
  (in responses) are JSON objects that group the type-specific information.
  Each object contains:
  - A "type" member, which MUST be a text string containing the object
    identifier as a dotted-decimal OID.
  - An OPTIONAL "reqInfo" or "respInfo" member whose contents are defined
    by the OID in the corresponding "type" member.

If the nonce request message was successful, the EST server MUST respond with an HTTP 200
status code and the nonce response message content MUST be encoded as a JSON object.
The HTTP 200 status code MUST also be used if the nonce is a zero-length string.

The EST server MUST include a Cache-Control header field {{RFC9111}} with the
"no-store" directive in the nonce response to disable HTTP-level caching.

In the event of an error, the EST server MUST respond with an HTTP
status code 400 (Bad Request) and MUST omit the nonce response message content. If the
nonce request message has been made correctly, but the EST server is unable or
unwilling to provide the requested nonce, it MUST respond with an HTTP status code
503 (Service Unavailable).

The EST server MAY request HTTP-based client authentication as described in
{{Section 3.2.3 of RFC7030}}.

The following media types MUST be used as the Content-Type of the `POST` request
and the response.

| Message type (per operation) | Media type(s) | Reference |
| --- | --- | --- |
| NonceRequest | N/A (for GET) or<br/>application/est-attestation-freshness+json (for POST) | {{EST-https}} |
| NonceResponse | application/est-attestation-freshness+json | {{EST-https}} |

The following example shows a nonce request and nonce response message exchange without
transmitting optional parameters in the request. The end entity sends the following
request:

~~~
GET /.well-known/est/getnonce HTTP/1.1
Host: est.example.com
Accept: application/est-attestation-freshness+json
~~~

The EST server responds with:

~~~
HTTP/1.1 200 OK
Cache-Control: no-store
Content-Type: application/est-attestation-freshness+json

{
  "nonce": "MTIzNDU2Nzg5MDEyMzQ1Njc4OTAxMjM0NTY3ODkwMTI",
  "expiry": 600
}
~~~

The following example shows a nonce request and nonce response message exchange in
which the end entity uses the `POST` method to request a nonce with a length of
32 bytes. The end entity sends the following request:

~~~
POST /.well-known/est/getnonce HTTP/1.1
Host: est.example.com
Accept: application/est-attestation-freshness+json
Content-Type: application/est-attestation-freshness+json

{
  "len": 32
}
~~~

The EST server responds with:

~~~
HTTP/1.1 200 OK
Cache-Control: no-store
Content-Type: application/est-attestation-freshness+json

{
  "nonce": "MTIzNDU2Nzg5MDEyMzQ1Njc4OTAxMjM0NTY3ODkwMTI",
  "expiry": 600
}
~~~

To ensure that the nonce request and response messages are associated with the subsequent
request and response messages used to transmit the CSR, the EST server MUST use a
session-maintenance mechanism that binds the nonce request and response messages to the
subsequent request and response messages used to transmit the CSR. This can be achieved
by using the same Transport Layer Security (TLS) connection or by using an HTTP state
mechanism, such as cookies {{RFC6265}}, when EST is transferred over HTTPS. If the EST server cannot associate the CSR
with the prior nonce request and response messages, it MUST NOT treat the CSR as
associated with the previously provided nonce. In case an end entity wants to request
multiple certificates and therefore needs multiple nonces, the end entity MUST
request a new nonce only after the previous CSR has been processed. Concurrent,
interleaved transactions are not supported.

## EST over Secure CoAP {#EST-coaps}

If the nonce request and nonce response message content is transferred via
secure CoAP, the specification in {{RFC9148}} applies.

The CBOR nonce request object is formally described by the nonce-request CDDL
rule in {{CDDL}}. The CBOR nonce response object is formally described by the
nonce-response-cbor CDDL rule in {{CDDL}}.

The CBOR structure has the following members:

- All map keys are text strings.
- The "nonce" member MUST either contain a zero-length byte string or the nonce
  value between 8 and 64 bytes in length conveyed as a CBOR byte string.
- The OPTIONAL "reqTypeInfo" member (in requests) and "respTypeInfo" member
  (in responses) are CBOR maps that group the type-specific information.
  Each map contains:
  - A "type" member, which is a text string containing the object identifier
    in dotted-decimal notation.
  - An OPTIONAL "reqInfo" or "respInfo" member containing type-specific CBOR
    values. Their CBOR encoding is defined by the OID in the corresponding
    "type" member.

If the nonce request message was successful, the EST server MUST respond to a GET
request with a code 2.05 (Content) and to a POST request with a code 2.04
(Changed), and the nonce response message content MUST be encoded as a CBOR map.
The code 2.05 (Content) or 2.04 (Changed) MUST also be used if the nonce is a
zero-length byte string.

The EST server MUST include a Max-Age Option with the value 0 in the nonce
response to disable CoAP-level caching.

In the event of an error, the EST server MUST respond with a code
4.00 (Bad Request) and MUST omit the nonce response message content. If the
nonce request message has been made correctly, but the EST server is unable or
unwilling to provide the requested nonce, it MUST respond with a code 5.03
(Service Unavailable).

The following media type MUST be used for nonce request and nonce response message
content. The corresponding CoAP Content-Format value is used in the CoAP
Content-Format and Accept options as specified in {{RFC9148}}.

| Message type (per operation) | Media type | Reference |
| --- | --- | --- |
| NonceRequest<br/>NonceResponse | application/est-attestation-freshness+cbor | {{EST-coaps}} |

To ensure that the nonce request and response messages are associated with the subsequent
request and response messages used to transmit the CSR, the EST server MUST use a
session-maintenance mechanism that binds the nonce request and response messages to the
subsequent request and response messages used to transmit the CSR. CoAP does not define
HTTP cookies. This association can be achieved by using the same secure CoAP security
association, such as the same Datagram Transport Layer Security (DTLS) connection, or by using an integrity-protected CoAP
mechanism that carries server-generated opaque state, such as the Echo option defined in
{{RFC9175}}. If the EST server cannot associate the CSR with the prior
nonce request and response messages, it MUST NOT treat the CSR as associated with the
previously provided nonce. In case an end entity wants to request
multiple certificates and therefore needs multiple nonces, the end entity MUST
request a new nonce only after the previous CSR has been processed. Concurrent,
interleaved transactions are not supported.


# Use with CMC {#CMC}

The nonce request and nonce response message content is conveyed as ASN.1,
see {{ASN.1}}, in CMC controls, see {{Section 6 of RFC10002}}. The nonce request
control is carried in a Full PKI Request, see {{Section 3.2 of RFC10002}}, and the
nonce response control is carried in a Full PKI Response, see
{{Section 4.2 of RFC10002}}. The received nonce can be
used for a CSR to be transferred in a Full PKI Request. A Simple PKI Request
cannot be used because it cannot carry the required transaction identifier.

As specified in {{RFC10002}}, the Full PKI Request and the Full PKI Response are
encapsulated in SignedData or AuthenticatedData with the encapsulated content
types `id-cct-PKIData` and `id-cct-PKIResponse`, respectively.

~~~~
cmc-nonceReq CMC-CONTROL ::=
    { NonceRequest IDENTIFIED BY id-cmc-nonceReq }
id-cmc-nonceReq OBJECT IDENTIFIER ::= { id-cmc TBD4 }

cmc-nonceResp CMC-CONTROL ::=
    { NonceResponse IDENTIFIED BY id-cmc-nonceResp }
id-cmc-nonceResp OBJECT IDENTIFIER ::= { id-cmc TBD5 }
~~~~

The following example shows the nonce request and nonce response message content
using SignedData:

~~~
ContentInfo.contentType = id-signedData
ContentInfo.content
   SignedData.encapContentInfo
      eContentType = id-cct-PKIData
      eContent
         controlSequence
            {101, id-cmc-transactionId, 10132985123483401}
            {102, id-cmc-senderNonce, 10001}
            {103, id-cmc-nonceReq, <NonceRequest>}

ContentInfo.contentType = id-signedData
ContentInfo.content
   SignedData.encapContentInfo
      eContentType = id-cct-PKIResponse
      eContent
         controlSequence
            {101, id-cmc-transactionId, 10132985123483401}
            {102, id-cmc-senderNonce, 10005}
            {103, id-cmc-recipientNonce, 10001}
            {104, id-cmc-nonceResp, <NonceResponse>}
~~~

To ensure that the nonce request and response messages are associated with the subsequent
request and response messages used to transmit the CSR, the transaction identifier specified in
{{Section 6.6 of RFC10002}} MUST be used. The same transaction identifier
MUST be used for the nonce request and response messages and for the subsequent request and
response messages used to transmit the CSR. The senderNonce and recipientNonce controls
specified in {{Section 6.6 of RFC10002}} can be used to pair each CMC
request with its corresponding response, but they do not replace the transaction identifier
used to associate the nonce exchange with the subsequent CSR exchange.

In the event of an error, or if the CMC server is unable or unwilling to provide
the requested nonce, the CMC server MAY return status information about the
request using either an Extended CMC Status Info Control or a CMC Status Info
Control, as defined in
{{Section 6.1 of RFC10002}}.

# IANA Considerations {#iana}

## CMP

### Well-Known URI Path Segment

IANA is requested to add the following entries to the "CMP Well-Known URI Path
Segments" registry {{RFC9811}}:

| Path Segment | Description | Reference |
| --- | --- | --- |
| `getnonce` | Get Attestation Freshness Nonce over HTTP | This-RFC |
| `nonce` | Get Attestation Freshness Nonce over CoAP | This-RFC |

### Information Type

IANA is requested to register the following object identifiers in the
"SMI Security for PKIX CMP Information Types" registry
(1.3.6.1.5.5.7.4):

| Decimal | Description | Reference |
| --- | --- | --- |
| TBD1 | id-it-nonceRequest | This-RFC |
| TBD2 | id-it-nonceResponse | This-RFC |

## EST

### Well-Known URI Path Segment

IANA is requested to create a new registry group entitled "Enrollment over Secure
Transport (EST)" (at <https://www.iana.org/assignments/est>) with a new "EST
Well-Known URI Path Segments" registry for path segments below the
`/.well-known/est` URI {{RFC8615}}. The registry contains three columns: Path
Segment, Description, and Reference. New items can be added using the
Specification Required {{RFC8126}} process.

The initial entries of this registry contain the path segments defined by {{RFC7030}},
{{RFC9148}}, and {{RFC8295}} and two additional path segments defined by this document:

| Path Segment | Description | Reference |
| --- | --- | --- |
| `cacerts` | Distribution of CA Certificates over HTTP  | {{RFC7030}} |
| `simpleenroll` | Enrollment of Clients over HTTP | {{RFC7030}} |
| `simplereenroll` | Re-enrollment of Clients over HTTP | {{RFC7030}} |
| `fullcmc` | Full CMC over HTTP | {{RFC7030}} |
| `serverkeygen` | Server-Side Key Generation over HTTP | {{RFC7030}} {{RFC8295}} |
| `serverkeygen/return` | Server-Side Key Generation Receipts & Errors over HTTP | {{RFC8295}} |
| `csrattrs` | CSR Attributes over HTTP | {{RFC7030}} |
| `pal` | Package Availability List over HTTP | {{RFC8295}} |
| `eecerts` | Distribution of End-Entity Certificates over HTTP | {{RFC8295}} |
| `crls` | Distribution of CRLs over HTTP | {{RFC8295}} |
| `symmetrickeys` | Distribution of Symmetric Keys over HTTP | {{RFC8295}} |
| `symmetrickeys/return` | Return of Symmetric Keys Receipts & Errors over HTTP | {{RFC8295}} |
| `firmware` | Distribution of Firmware over HTTP | {{RFC8295}} |
| `firmware/return` | Return of Firmware Receipts  & Errors over HTTP | {{RFC8295}} |
| `tamp` | Distribution of TAMP Messages over HTTP | {{RFC8295}} |
| `tamp/return` | Return of TAMP Receipts & Errors over HTTP | {{RFC8295}} |
| `crts` | Distribution of CA Certificates over CoAP  | {{RFC9148}} |
| `sen` | Enrollment of Clients over CoAP | {{RFC9148}} |
| `sren` | Re-enrollment of Clients over CoAP | {{RFC9148}} |
| `skg` | Server-Side Key Generation (PKCS #7) over CoAP | {{RFC9148}} |
| `skc` | Server-Side Key Generation (application/pkix-cert) over CoAP | {{RFC9148}} |
| `att` | CSR Attributes over CoAP | {{RFC9148}} |
| `getnonce` | Get Attestation Freshness Nonce over HTTP | This-RFC |
| `nonce` | Get Attestation Freshness Nonce over CoAP | This-RFC |

### JSON Media Type

IANA is requested to register the following media type in the "Media Types"
registry {{RFC6838}}:

Type name:
: application

Subtype name:
: est-attestation-freshness+json

Required parameters:
: N/A

Optional parameters:
: N/A

Encoding considerations:
: binary

Security considerations:
: See {{sec-cons}} of this RFC.

Interoperability considerations:
: The same media type is used for EST attestation freshness nonce requests and
  nonce responses. The protocol context determines whether the JSON payload is a
  request or response.

Published specification:
: This RFC.

Applications that use this media type:
: EST implementations using attestation freshness nonces over HTTPS.

Fragment identifier considerations:
: The syntax and semantics of fragment identifiers are as specified for
  "application/json". At publication of this specification, no fragment
  identification syntax is defined for "application/json".

Additional information:
: Deprecated alias names for this type: N/A
: Magic number(s): N/A
: File extension(s): N/A
: Macintosh file type code(s): N/A

Person & email address to contact for further information:
: IETF LAMPS Working Group (spasm@ietf.org)

Intended usage:
: COMMON

Restrictions on usage:
: N/A

Author:
: IETF LAMPS Working Group

Change controller:
: IETF

### CBOR Media Type

IANA is requested to register the following media type in the "Media Types"
registry {{RFC6838}}:

Type name:
: application

Subtype name:
: est-attestation-freshness+cbor

Required parameters:
: N/A

Optional parameters:
: N/A

Encoding considerations:
: binary

Security considerations:
: See {{sec-cons}} of this RFC.

Interoperability considerations:
: The same media type is used for EST attestation freshness nonce requests and
  nonce responses. The protocol context determines whether the CBOR payload is a
  request or response.

Published specification:
: This RFC.

Applications that use this media type:
: EST implementations using attestation freshness nonces over CoAP.

Fragment identifier considerations:
: The syntax and semantics of fragment identifiers are as specified for
  "application/cbor". At publication of this specification, no fragment
  identification syntax is defined for "application/cbor".

Additional information:
: Deprecated alias names for this type: N/A
: Magic number(s): N/A
: File extension(s): N/A
: Macintosh file type code(s): N/A

Person & email address to contact for further information:
: IETF LAMPS Working Group (spasm@ietf.org)

Intended usage:
: COMMON

Restrictions on usage:
: N/A

Author:
: IETF LAMPS Working Group

Change controller:
: IETF

### CoAP Content-Format

IANA is requested to register the following Content-Format in the "CoAP
Content-Formats" registry within the "Constrained RESTful Environments (CoRE)
Parameters" registry group {{RFC7252}}. This registration uses the IETF Review or IESG Approval range
defined for that registry.

| Content Type | Content Coding | ID | Reference |
| --- | --- | --- | --- |
| application/est-attestation-freshness+cbor | - | TBD3 | This-RFC |


## CMC

### Control

IANA is requested to register the following object identifiers in the
"SMI Security for PKIX CMC Controls" registry (1.3.6.1.5.5.7.7):

| Decimal | Description | Reference |
| --- | --- | --- |
| TBD4 | `id-cmc-nonceReq` | This-RFC |
| TBD5 | `id-cmc-nonceResp` | This-RFC |

## ASN.1 Module

IANA is requested to register the following ASN.1 {{X.680}} module OID in the
"SMI Security for PKIX Module Identifier" registry (1.3.6.1.5.5.7.0). This
OID is defined in {{asn1}}.

| Decimal | Description | References |
| --- | --- | --- |
| TBDMOD | `id-mod-att-fresh-req` | This-RFC |

# Operational Considerations {#operations}

When the CA/RA is requested to provide a nonce to an end entity, it
can generate the nonce locally or obtain it through an interaction
with the Verifier. According to the RATS Architecture {{RFC9334}},
the Verifier is responsible for validating Evidence about an Attester
and generating Attestation Results for use by a Relying Party.

A non-empty nonce MUST contain a random byte sequence with at least 64
bits of entropy. The CA/RA MUST ensure that a nonce it generates is
unique and MUST NOT reuse it. If the CA/RA obtains a nonce from the
Verifier, it MUST ensure that the Verifier uses the same policy for
uniqueness and non-reuse properties.

The length of the nonce depends on the attestation technology in
use, as specific nonce lengths may be required by the end entity. This
specification assumes that the CA/RA possesses knowledge, either
out-of-band or through the len field in the nonce request message,
regarding the required nonce length for the attestation technology.
Nonces of incorrect length may cause the attestation procedure to fail.

For instance, the Platform Security Architecture (PSA) attestation token {{RFC9783}}
supports nonce lengths of 32, 48, and 64 bytes. Other attestation
technologies employ nonces of similar lengths.

The end entity MUST use the received nonce if the attestation technology
supports its length. If the selected attestation
statement type defines a deterministic nonce transformation for use by a
specific Attester or sub-Attester, the end entity MUST apply only that
transformation and only for the purpose defined by that specification.

If type-specific response information is returned with the
nonce, the end entity MUST process that information according to the
selected type when invoking the attestation technology. Such information
MAY include parameters or metadata needed to apply, identify, or validate
a deterministic nonce transformation defined by the attestation statement
type.

This specification does not address the semantics of the application programming
interface (API) used to interact with the Attester or the Verifier, or the underlying
software/hardware architecture. This API returns Evidence from the Attester or an
Attestation Result from the Verifier in a format specific to the attestation
technology used and identified by the `AttestationStatement` type. The returned Evidence or Attestation Result is encapsulated
in the `AttestationStatement` within the `AttestationBundle` carried in the CSR, as
defined in {{I-D.ietf-lamps-csr-attestation}}. The software generating the CSR
treats the attestation statement payload as an opaque blob and does not
interpret its format. The nonce is included in the
attestation statement, either implicitly or explicitly, and MUST NOT be conveyed in CSR
structures outside of the attestation statement payload.

The freshness established by a nonce applies to the attestation statement
to which the nonce is bound, according to the applicable attestation
technology. This specification does not assign independent freshness semantics
to the individual Claims contained in attestation statements. Whether
a Claim represents current state, historical state, configuration state, or
measurement results is determined by the attestation technology, the
applicable appraisal policy, and the processing rules of the Verifier or
Relying Party.

Using nonces causes the CA/RA to create state for outstanding
freshness challenges. This state increases the attack surface for denial-of-service
attacks, for example by causing the CA/RA to allocate memory for many
nonce requests that never result in corresponding attestation statements. The CA/RA SHOULD
reduce this exposure by limiting nonce lifetimes, bounding the number of
outstanding nonces, applying rate limits, associating nonce state with an
authenticated or otherwise constrained requester where possible, and promptly
discarding expired state. The use of a stateless cookie mechanism to reduce this
state-management burden is also possible but not further detailed in this
specification.

# Security Considerations {#sec-cons}

This specification details the process of obtaining a nonce via CMP, EST,
and CMC. Therefore, the security considerations of these protocols apply. Regarding
the use of attestation statements in a CSR, the security considerations
outlined in {{I-D.ietf-lamps-csr-attestation}} are pertinent to this
specification.

The security properties of remote attestation do not generally depend on
the confidentiality of the nonce. However, optional
type-specific request or response information conveyed
together with the nonce can reveal privacy-sensitive or
deployment-sensitive information, such as platform topology, certificate
identifiers, or measurement selections.

The RATS Architecture {{RFC9334}} extensively discusses nonce-based freshness. Specific attestation
technology specifications such as {{RFC9711}} and {{RFC9783}} offer
guidance on replay protection using nonces. This document defers specific
recommendations to those specifications.

If an attestation technology or composite device profile transforms a
received nonce before embedding it in attestation statements, that transformation MUST
be deterministic and MUST preserve at least the minimum entropy required
by the attestation technology. The defining specification MUST ensure
that the Verifier has enough information to reconstruct or validate the
transformed value.
Specifications defining such transformations SHOULD use well-analyzed
cryptographic mechanisms for nonce expansion or size adjustment to ensure
that the resulting entropy and security properties remain acceptable.

If type-specific information is used, the
corresponding specification MUST define the syntax and semantics of that
information, including any confidentiality requirements. Implementations
SHOULD minimize the amount of such information returned by the CA/RA. When
confidentiality is required by deployment policy or by the attestation
technology specification, implementations MUST protect this information
using the message or transport security mechanisms of the enrollment
protocol.

--- back

# Example: TPM 2.0 PCR Selection for `reqInfo` and `respInfo` {#appx-tpm-pcr-example}

This appendix provides an informative example showing how `reqInfo` and
`respInfo` can be used with a TPM 2.0-based attestation procedure such as the
challenge-response exchange described in {{Section 2.1.1.3.2 of RFC9684}}.

In this example, the end entity wants to obtain a nonce for use with a TPM 2.0
attestation statement. The end entity first requests a nonce from the
CA/RA. The `reqInfo` field can carry optional information
from the Attester side that helps the Verifier prepare the TPM 2.0 challenge,
such as which Attestation Key certificates are available.

The resulting `NonceResponse` corresponds to the TPM 2.0 challenge parameters
from {{RFC9684}}, with one exception: the `nonce-value` from the RFC 9684
challenge is conveyed in this document's top-level `nonce` field rather than
inside `respInfo`. The remaining challenge parameters, such as the selected PCR
bank, PCR indices, and the selected Attestation Key certificate, are conveyed
in `respInfo`.

The exact syntax of `reqInfo` and `respInfo` is defined by the specification
of the OID in the respective `type` field. The JSON-like notation below
shows examples only and is used to explain the role of these fields:

~~~
NonceRequest = {
  "len": 32,
  "reqTypeInfo": {
    "type": "1.2.3.4.5",
    "reqInfo": {
      "certificate-name": ["aik-1", "aik-2"],
      "supported-hash-algo": ["TPM_ALG_SHA256"]
    }
  }
}

NonceResponse = {
  "nonce": "MTIzNDU2Nzg5MDEyMzQ1Njc4OTAxMjM0NTY3ODkwMTI",
  "expiry": 600,
  "respTypeInfo": {
    "type": "1.2.3.4.6",
    "respInfo": {
      "tpm20-pcr-selection": [
        {
          "tpm20-hash-algo": "TPM_ALG_SHA256",
          "pcr-index": [0, 1, 2, 3]
        }
      ],
      "certificate-name": "aik-1"
    }
  }
}
~~~

In this example:

- `reqInfo.certificate-name` lets the Attester indicate more than one available
  Attestation Key certificate when multiple TPM attestation keys are present.
- `respInfo.tpm20-pcr-selection` identifies the PCR bank and PCR indices that
  the Attester is expected to include in the TPM quote or equivalent Evidence.
- `respInfo.certificate-name` identifies which Attestation Key certificate the
  Attester is to use when generating the fresh Evidence associated with the
  returned nonce.

This example is intended only to explain the purpose of `reqInfo` and
`respInfo`. It does not define a new `reqInfo` or `respInfo` type, a new OID,
or a TPM attestation profile. The TPM quote itself, its signature, and any optional
unsigned PCR values are conveyed later as Evidence and are not part of
`respInfo`.

# ASN.1 Module {#asn1}

The following module adheres to ASN.1 specifications {{X.680}} and
{{X.690}}.

~~~ asn1
<CODE BEGINS>

Att-Fresh-Req
    { iso(1) identified-organization(3) dod(6) internet(1)
      security(5) mechanisms(5) pkix(7) id-mod(0)
      id-mod-att-fresh-req(TBDMOD) }

DEFINITIONS IMPLICIT TAGS ::=
BEGIN

EXPORTS ALL;

IMPORTS

id-it
    FROM PKIXCMP-2023
        { iso(1) identified-organization(3) dod(6) internet(1)
          security(5) mechanisms(5) pkix(7) id-mod(0)
          id-mod-cmp2023-02(116) }

id-cmc, CMC-CONTROL
    FROM EnrollmentMessageSyntax-2025
        { iso(1) identified-organization(3) dod(6) internet(1)
          security(5) mechanisms(5) pkix(7) id-mod(0)
          id-mod-enrollMsgSyntax-2025(124) }

;

-- NonceRequest and NonceResponse types

ATTESTATION-NONCE-REQUEST ::= TYPE-IDENTIFIER

AttestationNonceRequestSet ATTESTATION-NONCE-REQUEST ::= {
    ... -- None defined in this document --
}

ATTESTATION-NONCE-RESPONSE ::= TYPE-IDENTIFIER

AttestationNonceResponseSet ATTESTATION-NONCE-RESPONSE ::= {
    ... -- None defined in this document --
}

NonceRequestTypeInfo ::= SEQUENCE {
    type         ATTESTATION-NONCE-REQUEST.&id(
                     {AttestationNonceRequestSet}),
    -- identifies the nonce-request syntax for the selected
    --   attestation statement type
    reqInfo      ATTESTATION-NONCE-REQUEST.&Type(
                     {AttestationNonceRequestSet}{@type}) OPTIONAL
    -- contains type-specific nonce-request information
}

NonceResponseTypeInfo ::= SEQUENCE {
    type         ATTESTATION-NONCE-RESPONSE.&id(
                     {AttestationNonceResponseSet}),
    -- identifies the nonce-response syntax for the selected
    --   attestation statement type
    respInfo     ATTESTATION-NONCE-RESPONSE.&Type(
                     {AttestationNonceResponseSet}{@type}) OPTIONAL
    -- contains type-specific nonce-response information
}

NonceRequest ::= SEQUENCE {
    len          INTEGER (8..64) OPTIONAL,
    -- indicates the desired length of the requested nonce
    reqTypeInfo  NonceRequestTypeInfo OPTIONAL
}

NonceResponse ::= SEQUENCE {
    nonce        OCTET STRING (SIZE(0 | 8..64)),
    -- contains the nonce, preferably of length len
    -- a zero-length OCTET STRING indicates that no proof of
    --   freshness is required
    expiry       INTEGER (0..MAX) OPTIONAL,
    -- hint indicating how long in seconds the nonce issuer
    --   expects the nonce to remain acceptable
    respTypeInfo NonceResponseTypeInfo OPTIONAL
}

id-it-nonceRequest OBJECT IDENTIFIER ::= { id-it TBD1 }
NonceRequestValue ::= NonceRequest

id-it-nonceResponse OBJECT IDENTIFIER ::= { id-it TBD2 }
NonceResponseValue ::= NonceResponse

cmc-nonceReq CMC-CONTROL ::=
    { NonceRequest IDENTIFIED BY id-cmc-nonceReq }
id-cmc-nonceReq OBJECT IDENTIFIER ::= { id-cmc TBD4 }

cmc-nonceResp CMC-CONTROL ::=
    { NonceResponse IDENTIFIED BY id-cmc-nonceResp }
id-cmc-nonceResp OBJECT IDENTIFIER ::= { id-cmc TBD5 }

END

<CODE ENDS>
~~~

# Acknowledgments
{:numbered="false"}

We would like to thank Russ Housley, Thomas Fossati, Watson Ladd, Ionut Mihalcea,
Carl Wallace, and Michael StJohns for their review comments.
