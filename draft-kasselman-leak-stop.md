---
title: "LEAK STOP: Limiting Exposure of API Keys with a Secret-to-Token OAuth Profile"
abbrev: "LEAK STOP"
category: std

docname: draft-kasselman-leak-stop-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
keyword:
 - API key
 - OAuth
 - JWT bearer grant
 - key rotation
venue:
#  mail: leak@ietf.org
  github: "PieterKas/draft-kasselman-leak-stop"

author:
 -
    fullname: Pieter Kasselman
    organization: Defakto Security
    email: pieter@defakto.security

normative:
  RFC4648:
  RFC6749:
  RFC6750:
  RFC7518:
  RFC7519:
  RFC7521:
  RFC7523:
  RFC10070:
  RFC8414:
  RFC8693:
  RFC8707:
  RFC9728:

informative:
  RFC6755:
  RFC7009:
  RFC7662:
  RFC8705:
  RFC9068:
  RFC9449:
  RFC9700:
  CIMD: I-D.ietf-oauth-client-id-metadata-document
  ABCA: I-D.ietf-oauth-attestation-based-client-auth
  SPIFFE-OAUTH: I-D.ietf-oauth-spiffe-client-auth
  WAG: I-D.carleton-workload-authz-grant
  SPIFFE:
    title: "JWT-SVID"
    author:
      org: SPIFFE Project
    date: false
    target: https://github.com/spiffe/spiffe/blob/main/standards/JWT-SVID.md
  OIDC-CORE:
    title: "OpenID Connect Core 1.0 incorporating errata set 2"
    author:
      - name: N. Sakimura
      - name: J. Bradley
      - name: M. Jones
      - name: B. de Medeiros
      - name: C. Mortimore
    date: 2023-12-15
    target: https://openid.net/specs/openid-connect-core-1_0.html

...

--- abstract

API keys are long-lived shared secrets used as credentials to authenticate and authorize access to an API. They are prone to leaking, and a leaked API key must be rotated. Rotation is operationally complex and frequently causes outages. This document defines the Secret-to-Token OAuth Profile (STOP). STOP lets an application obtain a new credential by making a JWT bearer grant request (RFC 7523) to a Key and Access Token Service (KATS). The application treats the returned credential as opaque. The credential can be an API key or an OAuth access token, depending on a request parameter. Because the same protocol returns either, STOP provides a migration path from API keys to OAuth access tokens. STOP also decouples authentication from authorization. This provides a second migration path, from static symmetric keys to ephemeral asymmetric keys used for authentication, with a range of options in between.

--- middle

# Introduction

API keys are widely used to authenticate and authorize calls to HTTP APIs, inside enterprises and across the public Internet. OAuth 2.0 {{RFC6749}} is an authorization framework that does far more than API keys do. It supports user consent, delegation to third-party applications, scoped and time-limited access, and several ways to authenticate clients. However, in its simplest form, an application obtains an access token and presents it to an API, and that access token is functionally an API key. This document profiles only the subset of OAuth needed to issue and rotate credentials that the application treats as opaque, which can be either API keys or access tokens. It also provides an on-ramp to the broader OAuth and WIMSE family of standards for deployments that later want it.

## An API Key Is an Unstructured Access Token

In OAuth, a client obtains an access token from an authorization server and presents that token to a resource server. From the resource server's perspective, an access token is a credential that the client presents with each request. An API key is the same. The two differ in how they are issued and in what they convey. An access token is obtained through a defined protocol, typically has a limited lifetime, and can carry structured information about the party it was issued to and the access it grants. An API key is typically issued once through a provider-specific process (often manual), does not expire, and conveys no such information.

This document treats an API key as an access token that has no structure and, in most deployments, no defined lifetime. API keys can therefore be issued in the same way as access tokens, using the OAuth token endpoint, grant types, and client authentication methods that already exist.

## The Secret-to-Token OAuth Profile

STOP profiles the JWT bearer authorization grant {{RFC7523}} as the single way a client obtains the credential it presents to a resource server. The client sends a token request carrying a JWT assertion and states which type of credential it wants. The Key and Access Token Service (KATS) returns that credential. The client presents it to the resource server as it does today.

Two things can change independently over time without changing the protocol:

- **What the client presents to the KATS.** A secret key JWT (`client_secret_jwt`) keyed with the API key it already holds, a private key JWT (`private_key_jwt`), or a JWT-SVID or WAG issued by a workload identity platform, so that nothing has to be set up in advance.
- **What the client requests from the KATS.** A static API key, a fresh API key on every request (rotation), or a structured, short-lived access token.

## Goals

- Require limited change in client behaviour: call the KATS before presenting a credential.
- Allow each deployment to move along either dimension ({{dimensions}}) at its own pace.
- Reuse existing OAuth mechanisms: grants, client authentication, metadata and discovery.
- Allow the KATS to start as a small endpoint on the resource server's own origin.

## Non-Goals

- Defining new assertion types or client authentication methods. STOP profiles existing ones.
- Replacing OAuth for deployments that already use it.
- Requiring a separate, full-featured authorization server.
- Defining an API for listing, inspecting or revoking keys out of band.
  - Inspecting and revoking keys have OAuth equivalents in OAuth 2.0 Token Introspection {{RFC7662}} and OAuth 2.0 Token Revocation {{RFC7009}} and may be profiled for those purposes.
  - Listing keys or clients is a new addition and may require additional LEAK work.

# Conventions and Terminology

{::boilerplate bcp14-tagged}

This document uses the terms "access token", "authorization server", "client", "resource server" and "token endpoint" defined by OAuth 2.0 {{RFC6749}}, and "assertion" as defined in {{RFC7521}}. It also defines the following terms.

**API Key:** An opaque string that a client presents to a resource server on each request, typically in an HTTP header, to authenticate and authorize the request. An API key carries no structure the client is expected to interpret. In this specification it is issued and handled like an opaque OAuth access token. It differs only in its token type identifier and in how it is presented to the resource server ({{token-response}} and {{rs-metadata}}).

**Static API Key:** An API key that does not expire, or whose lifetime is long and not signalled to the client.

**Rotating API Key:** An API key issued with a stated lifetime, where each issuance returns a new value.

**Credential:** Whatever the client presents to the resource server: a static API key, a rotating API key, or an access token.

**Key and Access Token Service (KATS):** A credential issuance server that implements the issuance protocol defined in this document. A KATS can be co-located with the resource server, can serve a single resource server, and can initially issue only API keys. In OAuth terms, a KATS acts as an authorization server {{RFC6749}}. Authorization server metadata {{RFC8414}}, protected resource metadata {{RFC9728}}, and the assertion types and client authentication methods referenced in this document apply to it unchanged.

**Bootstrap Credential:** The credential a client uses to form the authorization grant in its first request to the KATS, for example an API key issued before the deployment adopted this profile or a WIMSE Workload Authorization Grant or SPIFFE JWT-SVID issued by a workload identity platform.

**Key Thumbprint:** The base64url encoding {{RFC4648}} of the SHA-256 hash of an API key's octets. It identifies an API key without revealing it.

# Problem Statement

API keys persist because they are simple to issue and simple to use. The same simplicity produces the problems below. These problems compound over time and as deployments scale.

## Sharing and Secrecy

An API key is a bearer secret shared between the client and the resource server. In practice it is also shared among people, pipelines, configuration files and environments. Every copy is a place it can leak from. Because the key travels on every request, it is also exposed to every intermediary and log on the request path.

## Rotation and Outages

Rotating an API key means issuing a new value, distributing it to every holder, and revoking the old one. There is no protocol for any of these steps. Each provider exposes its own management API or console, and each client needs its own integration. A holder that misses the update fails. As a result, rotation is deferred, and keys live for years.

## Attribution and Traceability

When many instances or parties hold the same key, the resource server cannot tell which of them made a request. Once a key is out, there is no reliable way to know who else holds it. Audit logs record the key, not the actor.

## Cost of Recovery

A leaked long-lived key must be revoked at once, which breaks every legitimate holder at the same time. Recovering means finding all of them and redistributing a new key by hand. The longer the key has lived, the more holders there are to find.

# Overview

The basic flow is the same, regardless of the bootstrap credential or the returned credential. The client sends he same request to the KATS. That request is a JWT bearer authorization grant request as defined in {{RFC7523}}, profiled by this document in {{protocol}}. The client then receives a credential and presents it to the resource server. The assertion the client sends, and the credential type it asks for are treated as parameters of the protocol that the deployment choose, based on its risk profile.

This section presents five example flows. The first is the simplest and shows how the client uses an existing API key to compute the authorization grant and requests a new API key. The last uses a credential issued by a workload identity platform, either a JWT-SVID {{SPIFFE}} or a Workload Authorization Grant {{WAG}}, to request an OAuth access token. The protocol and the message flow are the same in every example. Only the assertion used as the authorization grant and the type of credential returned differ.

## Flow 1: Obtaining a Static API Key with an Existing API Key

The client already holds an API key, K0. Instead of presenting K0 to the resource server, the client computes a secret key JWT (client_secret_jwt) keyed with K0 ({{grant-secret}}) and sends it to the KATS as the authorization grant. The KATS returns the API key that the client is to use. In this first step, the KATS can return K0 itself, in which case nothing changes for the resource server. The figure shows the case in which the KATS issues a new static key, K1. In either case, the client now obtains its key through a defined protocol, and the KATS can later change the credential it returns without any change to the client.

In step (B), the KATS makes the issued key available to the resource server. In step (C), the resource server confirms that it has registered the key. The KATS returns the key to the client only after it receives this confirmation, so the client never holds a key that the resource server cannot validate. The provisioning mechanism is an implementation choice, for example a shared key store or database, but it is required to protect the confidentiality and integrity of the key ({{provisioning}}). If the KATS returns K0, the resource server already holds the key, and steps (B) and (C) are omitted. Flows 2 and 3 repeat steps (B) and (C) for every new key. Flows 4 and 5 do not use them.

~~~
 Client                           KATS                 Resource Server
    |                               |                         |
    | (A) JWT Authorization Grant   |                         |
    |  (JWT keyed with K0,          |                         |
    |   aud=KATS)                   |                         |
    |  requested_token_type=api_key |                         |
    |------------------------------>|                         |
    |                               | validate HMAC           |
    |                               | using K0                |
    |                               | (B) provision K1 over   |
    |                               | a secure channel        |
    |                               |------------------------>|
    |                               | (C) ack: K1 registered  |
    |                               |<------------------------|
    | (D) Token Response            |                         |
    |  access_token=K1              |                         |
    |  issued_token_type=api_key    |                         |
    |<------------------------------|                         |
    | (E) API request with K1       |                         |
    |-------------------------------------------------------->|
    | (F) API response              |                         |
    |<--------------------------------------------------------|
    |                               |                         |
~~~
{: title="Obtaining a static API key with the RFC 7523 profile of Section 5, using a secret key JWT keyed with an API key (Section 6.1)"}

## Flow 2: Obtaining Rotating API Keys with an Existing API Key

This flow is the same as Flow 1, except that each response carries a new API key with a limited lifetime. For each request, the client computes the authorization grant with the API key it currently holds and receives the next key in the response. Keys therefore rotate continuously, without operator action and without service interruption. Each client instance can hold its own key, which limits the effect of a compromised key to that instance and makes requests attributable to it.

~~~
 Client                           KATS                 Resource Server
    |                               |                         |
    | (A) JWT Authorization Grant   |                         |
    |  (JWT keyed with K1,          |                         |
    |   aud=KATS)                   |                         |
    |  requested_token_type=api_key |                         |
    |------------------------------>|                         |
    |                               | (B) provision K2        |
    |                               |------------------------>|
    |                               | (C) ack: K2 registered  |
    |                               |<------------------------|
    | (D) access_token=K2           |                         |
    |     expires_in=3600           |                         |
    |<------------------------------|                         |
    | (E) API requests with K2      |                         |
    |-------------------------------------------------------->|
    |<--------------------------------------------------------|
    |                               |                         |
    | (F) JWT Authorization Grant   |                         |
    |  (JWT keyed with K2,          |                         |
    |   aud=KATS)                   |                         |
    |  requested_token_type=api_key |                         |
    |------------------------------>|                         |
    |                               | (G) provision K3        |
    |                               |------------------------>|
    |                               | (H) ack: K3 registered  |
    |                               |<------------------------|
    | (I) access_token=K3           |                         |
    |     expires_in=3600           |                         |
    |<------------------------------|                         |
    | (J) API requests with K3      |                         |
    |-------------------------------------------------------->|
    |<--------------------------------------------------------|
    |                               |                         |
~~~
{: title="Continuously rotating API keys with the RFC 7523 profile of Section 5, using a secret key JWT keyed with the current API key (Section 6.1). Lifetimes are examples."}

## Flow 3:  Obtaining Rotating API Keys with a Private Key JWT

In this flow, the client replaces the shared secret with an asymmetric key pair. The client signs the assertion with its private key and sets the iss and sub claims to its Client Identifier URL {{CIMD}}. The KATS retrieves the Client ID Metadata Document from that URL to obtain the client's public key. {{CIMD}} defines this retrieval for a client_id and uses the published key for client authentication. This profile applies the same retrieval to the issuer of an authorization grant ({{grant-private}}). The client and the KATS no longer share a secret. Trust in the client's public key instead depends on DNS and the Web PKI. The KATS issues a rotating API key, which the client presents to the resource server.

~~~
 Client                       KATS         Client Metadata      Resource
                                               (CIMD)            Server
    |                           |                 |                 |
    | (A) JWT Authorization     |                 |                 |
    |     Grant                 |                 |                 |
    |  (JWT signed with         |                 |                 |
    |   private key,            |                 |                 |
    |   iss=client_id URL,      |                 |                 |
    |   aud=KATS)               |                 |                 |
    |  requested_token_type=    |                 |                 |
    |    api_key                |                 |                 |
    |-------------------------->|                 |                 |
    |                           | (B) GET         |                 |
    |                           | client_id URL   |                 |
    |                           |---------------->|                 |
    |                           | (C) metadata    |                 |
    |                           | with jwks       |                 |
    |                           |<----------------|                 |
    |                           | verify JWT      |                 |
    |                           | (D) provision   |                 |
    |                           | K1 to RS        |                 |
    |                           |---------------------------------->|
    |                           | (E) ack: K1     |                 |
    |                           | registered      |                 |
    |                           |<----------------------------------|
    | (F) access_token=K1       |                 |                 |
    |     expires_in=3600       |                 |                 |
    |<--------------------------|                 |                 |
    | (G) API requests with K1  |                 |                 |
    |-------------------------------------------------------------->|
    |<--------------------------------------------------------------|
    |                           |                 |                 |
~~~
{: title="Obtaining a rotating API key with the RFC 7523 profile of Section 5, using a private key JWT and client metadata discovery (Section 6.2)"}

## Flow 4: Obtaining an Access Token

If the resource server accepts access tokens, the client requests an access token instead of an API key. The assertion can be any of those used in Flows 2 and 3. The client presents the access token in the Authorization header field {{RFC6750}}. The access token can carry information such as the audience, subject, and scope, which the resource server uses for authorization and audit.

Unlike Flows 1 to 3, the KATS does not provision anything to the resource server. The resource server accepts the access token because the KATS issued it. If the access token is a JWT {{RFC9068}}, the resource server validates it locally with the KATS's signing keys, which it obtains in the same way as from any OAuth authorization server. If the access token is opaque, the resource server validates it by token introspection {{RFC7662}}.

~~~
 Client                           KATS                 Resource Server
    |                               |                         |
    | (A) JWT Authorization Grant   |                         |
    |  (JWT keyed with K1, or       |                         |
    |   signed with private key,    |                         |
    |   aud=KATS)                   |                         |
    |  requested_token_type=        |                         |
    |    access_token               |                         |
    |  resource=https://api.example |                         |
    |------------------------------>|                         |
    | (B) access_token=eyJ... (JWT) |                         |
    |     token_type=Bearer         |                         |
    |     expires_in=300            |                         |
    |<------------------------------|                         |
    | (C) API request with          |                         |
    |     Bearer eyJ...             |                         |
    |-------------------------------------------------------->|
    |                               | (D) optional:           |
    |                               | introspect access       |
    |                               | token [RFC7662]         |
    |                               |<------------------------|
    |                               | (E) introspection       |
    |                               | response                |
    |                               |------------------------>|
    | (F) API response              |                         |
    |<--------------------------------------------------------|
    |                               |                         |
~~~
{: title="Obtaining an access token instead of an API key with the RFC 7523 profile of Section 5 (Sections 6.1 and 6.2). Steps (D) and (E), token introspection [RFC7662], are optional."}

## Flow 5: Workload Authorization Grant Flow

This flow uses a Workload Authorization Grant (WAG) {{WAG}}. A WAG is a JWT authorization grant {{RFC7523}} that names one workload and is signed by a Workload Identity Provider operated by the platform that hosts the workload. Here, the client is the workload. The client obtains a WAG whose audience is the KATS and sends it as the authorization grant. The KATS is configured in advance to trust the Workload Identity Provider and validates the WAG with that provider's signing keys.

The client holds no long-lived secret and is not registered with the KATS. No shared secret needs to be provisioned, rotated, or protected.

~~~
Workload         Client                     KATS              Resource
Platform                                                       Server
    |               |                         |                   |
    | (A) attest    |                         |                   |
    |<--------------|                         |                   |
    | (B) JWT-SVID  |                         |                   |
    | or WAG,       |                         |                   |
    | aud=KATS      |                         |                   |
    |-------------->|                         |                   |
    |               | (C) JWT Authorization   |                   |
    |               |     Grant               |                   |
    |               |  (JWT-SVID aud=KATS,    |                   |
    |               |   or WAG aud=KATS)      |                   |
    |               |  requested_token_type=  |                   |
    |               |    access_token         |                   |
    |               |------------------------>|                   |
    |               |                         | validate JWT      |
    |               |                         | with trust anchor |
    |               | (D) access_token=eyJ... |                   |
    |               |     expires_in=300      |                   |
    |               |<------------------------|                   |
    |               | (E) Authorization:      |                   |
    |               |     Bearer eyJ...       |                   |
    |               |-------------------------------------------->|
    |               |<--------------------------------------------|
    |               |                         |                   |
~~~
{: title="Obtaining an access token with the RFC 7523 profile of Section 5, using a JWT-SVID or WAG as the assertion (Section 6.3)"}

## Summary of the Flows

The table below compares Flows 1 to 5 in terms of the authorization grant, setup and returned credentials.

| Flow | Authorization grant | Set up in advance | Credential returned |
| --- | --- | --- | --- |
| 1 | Secret key JWT (existing API key) | API key | Static API key |
| 2 | Secret key JWT (current API key) | First API key only | Rotating API key |
| 3 | Private key JWT (CIMD) | Client metadata URL | Rotating API key |
| 4 | Secret key JWT or private key JWT | As above | Access token |
| 5 | WAG | Issuer Public Key | Access token |

# Protocol {#protocol}

A client obtains every credential with a single token request to the KATS token endpoint. That request uses the JWT bearer authorization grant {{RFC7523}} together with the `requested_token_type` parameter of OAuth 2.0 Token Exchange {{RFC8693}}. The rest of this section profiles that request and its response.

## Token Request {#token-request}

The client sends an HTTP POST to the KATS token endpoint using the `application/x-www-form-urlencoded` format, with these parameters:

- `grant_type`: REQUIRED. The value `urn:ietf:params:oauth:grant-type:jwt-bearer` {{RFC7523}}.
- `assertion`: REQUIRED. A JWT {{RFC7519}} used as the authorization grant, as profiled in {{grants}}.
- `requested_token_type`: REQUIRED. The type of credential requested, as defined in {{credential-types}}. This parameter is defined in {{Section 2.1 of RFC8693}}.
- `resource`: OPTIONAL. The resource server the credential is for {{RFC8707}}. A KATS serving more than one resource server SHOULD require it.
- `scope`: OPTIONAL. As defined in {{RFC6749}}.

The KATS MUST validate the assertion as described in {{RFC7523}} and {{grants}}. A client registration is not required: the assertion identifies the client.

~~~
POST /token HTTP/1.1
Host: api.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=urn%3Aietf%3Aparams%3Aoauth%3Agrant-type%3Ajwt-bearer
&assertion=eyJhbGciOiJIUzI1NiJ9...
&requested_token_type=
  urn%3Aietf%3Aparams%3Aoauth%3Atoken-type%3Aapi_key
~~~
{: #fig-token-request title="Token request for an API key (line breaks for display only)"}

## Credential Types {#credential-types}

This profile uses these token type identifiers:

| Identifier | Credential | Defined in |
| --- | --- | --- |
| `urn:ietf:params:oauth:token-type:api_key` | An API key, static or rotating | This document |
| `urn:ietf:params:oauth:token-type:access_token` | An OAuth access token | {{RFC8693}} |

Whether an API key is static or rotating is a matter of KATS policy, signalled by the presence of `expires_in` in the response. Clients MUST handle both.

## Token Response {#token-response}

On success the KATS returns a response as defined in {{Section 2.2.1 of RFC8693}}:

- `access_token`: REQUIRED. The issued credential. Following {{RFC8693}}, this member carries the credential even when it is an API key rather than an access token.
- `issued_token_type`: REQUIRED. The type of the issued credential.
- `token_type`: REQUIRED. `Bearer` {{RFC6750}} for access tokens. `N_A` for API keys, which the client presents as described by the resource server's metadata ({{rs-metadata}}).
- `expires_in`: RECOMMENDED. The lifetime of the credential in seconds. If it is absent, the client treats the credential as static.
- `scope`: As defined in {{RFC6749}}.

The response MUST include `Cache-Control: no-store`.

~~~
HTTP/1.1 200 OK
Content-Type: application/json
Cache-Control: no-store

{
  "access_token": "sk_7Hq2vX0pLr9mWc4T",
  "issued_token_type":
    "urn:ietf:params:oauth:token-type:api_key",
  "token_type": "N_A",
  "expires_in": 3600
}
~~~
{: title="Token response carrying a rotating API key"}

## Expiry and Renewal {#renewal}

The resource server alone determines whether a credential is valid. A client is not required to track the lifetime of a credential. When the resource server rejects a credential, for example with a 401 response carrying error="invalid_token" {{RFC6750}}, the client requests a new credential from the KATS and retries the request. A client MAY request a new credential at any other time.

An API key that the resource server no longer accepts can still be used to compute the authorization grant ({{grant-secret}}). The KATS MUST accept an assertion keyed with the API key it most recently issued to the client, and determines by policy for how long it does so.

When the KATS issues key K(n+1) in response to an assertion keyed with K(n), K(n) MUST remain valid until its own expiry, so that requests already in flight succeed. The KATS MAY shorten that window once the resource server has seen K(n+1) in use. Each credential SHOULD be usable as a bootstrap credential only once, so a replayed assertion cannot fork the rotation chain.

## Errors {#errors}

Errors use the format of {{Section 5.2 of RFC6749}}:

- `invalid_grant`: the assertion is invalid, has expired, or was keyed with a credential that is no longer valid.
- `unsupported_token_type`: the KATS cannot issue the requested credential type for this client or resource. This value is already registered for token revocation {{RFC7009}}. This document extends its use to the token endpoint.
- `invalid_target`: the requested resource is unknown or not served by this KATS {{RFC8707}}.

A client that receives `unsupported_token_type` when requesting an access token MAY retry, requesting an API key.

## Making API Keys Available to the Resource Server {#provisioning}

An API key carries no structure the resource server can verify on its own. When the KATS issues an API key, it MUST therefore make the key, or a verifier for it, available to the resource server before returning the key to the client. The KATS MUST also give the key's expiry, if it has one.

This document does not define the mechanism. A shared database, a key store or an internal API are all acceptable, provided the channel protects confidentiality and integrity and only the KATS can write to it. The KATS SHOULD provide a verifier, such as a hash of the key, rather than the key itself, so that the resource server's store does not hold usable keys.

The resource server MUST confirm to the KATS that it has registered each key. The KATS MUST NOT return a key to the client before it receives that confirmation, so the KATS, the resource server and the client never disagree about which keys are valid. If confirmation does not arrive in time, the KATS MUST NOT return the key, SHOULD withdraw it from the resource server, and SHOULD respond with an HTTP 503 status and a `Retry-After` header. The client keeps using its current key, which remains valid ({{renewal}}), and retries later.

This step is not needed when the KATS issues access tokens that the resource server can validate itself {{RFC9068}} or by introspection {{RFC7662}}.

# Authorization Grant Assertions {#grants}

This profile defines no new assertion type. It profiles three existing kinds of assertion, all used with the JWT bearer grant, ordered from "a secret is shared" to "nothing is set up in advance". Client authentication is separate and optional ({{client-auth}}).

A client may move from one to the next without any other change to its requests.

| Method | Specifications | KATS needs in advance | Secret shared |
| --- | --- | --- | --- |
| Secret key JWT keyed with an API key (client_secret_jwt pattern), {{grant-secret}} | {{RFC7523}} {{RFC7518}} {{OIDC-CORE}} | The API key | Yes, not sent on the wire |
| Private key JWT (private_key_jwt), {{grant-private}} | {{RFC7523}} {{OIDC-CORE}} {{CIMD}} | Client metadata URL, or a registered public key | No |
| JWT-SVID or WAG, {{grant-workload}} | {{SPIFFE}} {{WAG}} | Trust in the platform's trust anchor | No |

## Secret Key JWT Keyed with an API Key {#grant-secret}

The client computes a JWT with an HMAC {{RFC7518}} keyed with the octets of the API key it currently holds. This follows the pattern of the `client_secret_jwt` client authentication method (Section 9 of {{OIDC-CORE}}), with the API key in place of the client secret. Here the JWT is sent as the authorization grant ({{Section 2.1 of RFC7523}}), not as a client assertion ({{Section 2.2 of RFC7523}}). The JWT:

- MUST use `alg` `HS256`. A KATS MAY support stronger HMAC algorithms.
- MUST carry `iss` and `sub` equal to the Key Thumbprint of the API key, so the KATS can find the key without seeing it.
- MUST carry `aud` equal to the KATS issuer identifier {{RFC8414}}. For authorization grants, {{Section 4 of RFC10070}} allows either the issuer identifier or the token endpoint URL; this profile uses the issuer identifier only.
- MUST carry `exp`, `iat` and `jti`. The lifetime SHOULD be no more than a few minutes.

The key never travels to the KATS. A captured assertion expires quickly and, because of its `jti`, cannot be replayed.

## Private Key JWT {#grant-private}

The client signs the JWT with a private key, following the pattern of the `private_key_jwt` client authentication method (Section 9 of {{OIDC-CORE}}), and sends it as the authorization grant ({{Section 2.1 of RFC7523}}). The KATS learns the public key in one of two ways:

- **Client metadata document** {{CIMD}}: The `iss` and `sub` claims are the client's Client Identifier URL. {{CIMD}} defines a Client Identifier URL as a client_id and describes the use of keys published in the Client ID Metadata Document for client authentication ({{Section 2.2 of RFC7523}}). This profile extends that use to the authorization grant ({{Section 2.1 of RFC7523}}). The KATS treats the `iss` claim of the assertion as a Client Identifier URL, retrieves the Client ID Metadata Document from that URL, and verifies the signature of the assertion with a key from the jwks or jwks_uri property of the document. When it does so, the KATS MUST apply the requirements that {{CIMD}} places on an authorization server, including those on the format of the Client Identifier URL, on matching the client_id property of the document to that URL, and on retrieval of the document. No registration is needed.
  
- **Pre-registered key**: The client's public key is registered with the KATS in advance, together with an identifier for it. How the key is registered, and the form of the identifier, are outside the scope of this document. The iss and sub claims carry that identifier, which the KATS uses to find the key and verify the signature of the assertion. The identifier is not required to be an OAuth client identifier.

Audience, expiry and replay rules are as in {{grant-secret}}.

## JWT-SVID and Workload Authorization Grants {#grant-workload}

The client obtains a JWT-SVID {{SPIFFE}} or Workload Authorization Grant {{WAG}} whose audience is the KATS and sends it as the `assertion`. The KATS validates it against the trust anchors. Nothing is registered with the KATS and no long-lived secret exists on the client, which removes secrets management from the deployment.

# Client Authentication {#client-auth}

Client authentication is separate from the authorization grant ({{grants}}). The grant is what the credential is issued on; client authentication proves which client instance is calling. It is optional, and the grant works with or without it.

A client MAY also authenticate to the KATS on the same JWT bearer grant request, using mutual TLS {{RFC8705}}, SPIFFE credentials {{SPIFFE-OAUTH}}, or attestation-based client authentication {{ABCA}}, as {{Section 4.1 of RFC7521}} permits.

The grant type and the assertion do not change.

# Metadata and Discovery {#metadata}

Protected resource metadata lets the resource server declare what it accepts, and authorization server metadata lets the KATS declare what it can issue. Both use existing OAuth metadata documents, each with a small number of new parameters. A client that reads both knows which credential to request, without out-of-band configuration.

## Resource Server Metadata {#rs-metadata}

A resource server publishes protected resource metadata {{RFC9728}}. Its existing `authorization_servers` member lists the issuer identifier of the KATS. This document adds:

- `credential_types_supported`: REQUIRED. A JSON array of the token type identifiers ({{credential-types}}) the resource server accepts, in order of preference.
- `api_key_presentation`: REQUIRED if `credential_types_supported` includes `api_key`. A JSON object describing how the client presents an API key. Its members are `header`, the HTTP header field name (for example `X-API-Key`, a common convention shown for illustration only. This document does not define or register any header field), and optionally `scheme`, an authentication scheme that prefixes the value when `header` is `Authorization`.

~~~
{
  "resource": "https://api.example.com",
  "authorization_servers": ["https://api.example.com"],
  "credential_types_supported": [
    "urn:ietf:params:oauth:token-type:access_token",
    "urn:ietf:params:oauth:token-type:api_key"
  ],
  "api_key_presentation": { "header": "X-API-Key" }
}
~~~
{: title="Resource server accepting access tokens, with API keys as a fallback"}

## KATS Metadata {#kats-metadata}

The KATS publishes authorization server metadata {{RFC8414}}. It MUST include `grant_types_supported` with the value `urn:ietf:params:oauth:grant-type:jwt-bearer`, because the default for an omitted `grant_types_supported` does not include it ({{Section 2 of RFC8414}}). This document adds:

- `issued_token_types_supported`: REQUIRED. A JSON array of the token type identifiers the KATS can issue.

~~~
{
  "issuer": "https://api.example.com",
  "token_endpoint": "https://api.example.com/token",
  "grant_types_supported": [
    "urn:ietf:params:oauth:grant-type:jwt-bearer"
  ],
  "issued_token_types_supported": [
    "urn:ietf:params:oauth:token-type:api_key"
  ]
}
~~~
{: title="KATS co-located with the resource server, issuing API keys only"}

## Discovering the KATS

A client finds the KATS in one of three ways, in order of preference:

1. Configuration, where the client is given the resource server's metadata URL or the KATS issuer identifier.
2. The resource server's metadata at its well-known location {{RFC9728}}.
3. A `401` response from the resource server carrying the `resource_metadata` parameter in `WWW-Authenticate` {{RFC9728}}.

When the KATS is co-located with the resource server, its issuer identifier is the resource server's origin, and both metadata documents are served from that origin's `/.well-known/` path.

# Migration Path

After adopting STOP, a deployment changes its risk profile by changing the grant, the credential, or both ({{dimensions}}). The wire protocol remains the same, with the only changes in the parameters used, the grant and authentication mechanisms selected by the client and the returned artefact (API key or access token). Each change is small and can be made on its own, and a deployment can stop at any point.

## Migration Dimensions {#dimensions}

Each STOP exchange has two separate dimensions:

1. **What the client presents to the KATS:** the authorization grant assertion ({{grants}}).
2. **What the client requests from the KATS:** a credential type, in `requested_token_type` ({{credential-types}}), which will be presented to the resource server.

Any grant can be combined with any credential type. The resource server's metadata says which credential types it accepts ({{rs-metadata}}), and the KATS's metadata says which it can issue ({{kats-metadata}}).

In the table, rows are the grant and columns are the credential the client requests, receives and presents to the resource server.

| Grant presented to the KATS | Static API key | Rotating API key | Access token |
| --- | --- | --- | --- |
| None: no KATS (today) | N/A | N/A | N/A |
| Secret key JWT ({{grant-secret}}) | Available | Available | Available (see note) |
| Private key JWT ({{grant-private}}) | Available | Available | Available |
| JWT-SVID or WAG ({{grant-workload}}) | Available | Available | Available |

A deployment can move along either dimension independently. For example, a resource server can begin accepting access tokens while clients still present API-key-keyed grants, and a client can move to a private key while still receiving API keys.

**Note**: when the grant is keyed with an API key and the KATS returns an access token, the API key is used only to key the grant and is no longer sent to the resource server.

## Who Changes What {#who-changes}

The REQUIRED items below form the minimum profile. Every implementation supports them: a secret key JWT (`client_secret_jwt`) grant ({{grant-secret}}) and rotating API keys. Together they mean any key can be replaced at any time, without an outage, including after a leak. The OPTIONAL items add protection beyond that minimum, such as removing shared secrets or moving to access tokens. A deployment adopts them when its risk profile calls for it.

**Client.** Always calls the KATS before the API and presents the credential the KATS returns. Depending on the risk profile, it adds support for:

- REQUIRED: A secret key JWT keyed with an API key ({{grant-secret}})
- REQUIRED: Tracking expiry, for rotating API keys
- OPTIONAL: A private key JWT ({{grant-private}})
- OPTIONAL: A JWT-SVID or WAG ({{grant-workload}})
- OPTIONAL: Access tokens as the returned credential

**KATS.** Is deployed once, possibly on the resource server's origin, and publishes its metadata. Depending on the risk profile, it adds support for:

- REQUIRED: A secret key JWT keyed with an API key ({{grant-secret}})
- REQUIRED: Rotating API keys, provisioned to the resource server ({{provisioning}})
- OPTIONAL: A private key JWT ({{grant-private}}), fetching client metadata documents
- OPTIONAL: A JWT-SVID or WAG ({{grant-workload}}), trusting the platform's trust anchor
- OPTIONAL: Access tokens, optionally with introspection

**Resource server.** Publishes metadata naming the KATS. Depending on the credential used, it adds support for:

- REQUIRED: Accepting and acknowledging keys provisioned by the KATS, for rotating API keys
- OPTIONAL: Validating access tokens, locally or by introspection

## Moving the KATS

A KATS can start as an endpoint on the resource server's own origin, backed by the existing key store. To move it to a dedicated authorization server, the operator changes `authorization_servers` in the resource server's metadata. Clients that discover the KATS through metadata follow the change without reconfiguration.

## Backward Compatibility

A resource server that adopts this profile MAY continue to accept static API keys from clients that have not adopted it. Clients that have adopted it gain rotation as soon as the KATS starts issuing rotating keys. Operators can measure adoption by the share of requests that carry KATS-issued credentials, and can retire static keys once that share is high enough.

# Security Considerations

The security considerations of {{RFC6749}}, {{RFC7521}}, {{RFC7523}}, {{RFC8693}} and the OAuth 2.0 Security Best Current Practice {{RFC9700}} apply. In addition:

## Bootstrap Trust

A deployment that starts from an existing API key is exactly as secure as that key at the first step. An attacker who already holds K0 can request credentials as well. The protection comes afterwards: once the rotation chain has moved on, a copy of an old key is worthless.

## Rotation Chain Forking

If an attacker and the legitimate client both use K(n) to request a successor, the chain forks. A KATS SHOULD treat a second use of the same credential as a bootstrap credential as a compromise. It SHOULD then revoke every credential descended from that credential, which forces re-bootstrap. This mirrors refresh token rotation ({{Section 4.14.2 of RFC9700}}).

## HMAC Key Strength {#hmac-strength}

{{Section 3.2 of RFC7518}} requires HMAC keys at least as long as the hash output, which is 256 bits for HS256. A KATS MUST NOT accept assertions keyed with API keys shorter than that. API keys issued under this profile MUST contain at least 256 bits of entropy. Deployments with shorter legacy keys need to replace them once before adopting {{grant-secret}}.

## Key Storage at the KATS {#key-storage}

To verify an assertion keyed with an API key, the KATS needs the key itself, not only a hash of it. Many providers store only key hashes today. Because {{grant-secret}} is part of the minimum profile ({{who-changes}}), such providers need to keep a verification secret for each key during migration. Moving clients to {{grant-private}} removes that need.

## Replay

Assertions MUST carry `aud`, a short `exp` and a unique `jti`. The KATS MUST reject a `jti` it has already seen within the assertion's lifetime.

## Bearer Credentials

API keys are bearer credentials. Rotation limits how long a stolen key is useful, but does not prevent its use within that time. When the resource server supports them, sender-constrained access tokens using DPoP {{RFC9449}} or mutual TLS {{RFC8705}} remove that remaining window.

## Client Metadata Retrieval

A KATS that fetches client metadata documents is exposed to server-side request forgery and to the consequences of DNS or Web PKI compromise. The security considerations of {{CIMD}} apply.

# Privacy Considerations

Per-instance keys make requests attributable. That is the goal, but it also lets a resource server link all requests made by one instance. Key thumbprints appear in assertions and may appear in logs. Thumbprints identify keys without revealing them, but they are still stable identifiers for as long as a key lives. Fetching a client metadata document tells the client's host that the client is talking to this KATS.

# IANA Considerations

## OAuth URI Registry

Register `urn:ietf:params:oauth:token-type:api_key` in the "OAuth URI" registry {{RFC6755}}, with this document as the reference.

## OAuth Protected Resource Metadata

Register `credential_types_supported` and `api_key_presentation` ({{rs-metadata}}).

## OAuth Authorization Server Metadata

Register `issued_token_types_supported` ({{kats-metadata}}).

## OAuth Extensions Error Registry

Add the token endpoint as a usage location for `unsupported_token_type` ({{errors}}).

--- back

# Example Assertion Keyed with an API Key

Decoded header and claims of the assertion in {{fig-token-request}}. The KATS looks up the key by thumbprint and verifies the HMAC with it.

~~~
{ "alg": "HS256" }

{
  "iss": "Q2hhbmdlTWVUaHVtYnByaW50T2ZBUElLZXk",
  "sub": "Q2hhbmdlTWVUaHVtYnByaW50T2ZBUElLZXk",
  "aud": "https://api.example.com",
  "iat": 1796400000,
  "exp": 1796400120,
  "jti": "4f1c0b7e-9a2d-4c55-8e61-2d3b9f0a7c11"
}
~~~

# Relationship to Other Work

- **OAuth 2.0 Token Exchange {{RFC8693}}:** STOP borrows `requested_token_type`, `issued_token_type` and the convention that `access_token` carries any issued credential. It does not use the token exchange grant.
- Rotation discovery and rotation APIs discussed on the LEAK list: STOP answers "where do I get a new key?" through existing OAuth metadata ({{metadata}}), and "how do I rotate?" through the token endpoint ({{protocol}}). Whether keys rotate is signalled per response by `expires_in` ({{credential-types}}), not in metadata. Listing extant keys and their status is not covered here and could be a companion document.
- **Secrets managers:** a secrets manager can act as a STOP client on behalf of the workloads it serves, using a single generic client for every compliant API instead of one integration per provider.

# Open Issues

- Is reusing `requested_token_type` outside token exchange acceptable to the OAuth WG, or does STOP need its own parameter?
- Is `token_type=N_A` plus resource server metadata the right way to say how an API key is presented?
- Is `expires_in` alone enough to distinguish static from rotating keys?
- Legacy keys shorter than 256 bits, and providers that store only key hashes ({{hmac-strength}} and {{key-storage}}).
- How does an API-key-only resource server, which has no HTTP authentication scheme, signal `resource_metadata` in a `401`?
- Key listing, status and revocation: in scope, or a companion document?
- KATS metadata says only that the KATS supports the JWT bearer grant (`grant_types_supported`). How does a client learn which of the assertions in {{grants}} a KATS accepts, without out-of-band configuration?

# Acknowledgements
{:unnumbered}

To be added.
