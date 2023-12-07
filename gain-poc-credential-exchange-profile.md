%%%
title = "GAIN PoC Credential Exchange Profile"
abbrev = "gain-poc-credential-exchange-profile"
ipr = "none"
workgroup = "gain-poc"
keyword = ["security", "openid"]

[seriesInfo]
name = "Internet-Draft"
value = ""
status = ""

[[author]]
initials="J."
surname="Vereecken"
fullname="Jan Vereecken"
organization="Meeco"
    [author.address]
    email = "jan.vereecken@meeco.me"

%%%

# GAIN POC Credential Exchange Profile

This document describes the credential exchange profile for stage 1 of the GAIN POC.

## Summary

A summary of the credential profile is provided in the table below

<table>
  <colgroup>
    <col style="width: 25%">
    <col style="width: 50%">
    <col style="width: 25%">
  </colgroup>
  <tr>
    <td><strong>Credential Format</strong></td>
    <td>SD-JWT VC</td>
    <td><a href="https://drafts.oauth.net/oauth-sd-jwt-vc/draft-ietf-oauth-sd-jwt-vc.html">IETF SD-JWT VC (v01)</a></td>
  </tr>
  <tr>
    <td><strong>Signing Algorithm</strong></td>
    <td>ECDSA - Curve P-256 + SHA256 (ES256)</td>
    <td><a href="https://datatracker.ietf.org/doc/html/rfc7518">IETF RFC7518</a></td>
  </tr>
  <tr>
    <td><strong>Key Management (Issuer)</strong></td>
    <td><code>jwt-issuer</code> well-known file</td>
    <td><a href="https://drafts.oauth.net/oauth-sd-jwt-vc/draft-ietf-oauth-sd-jwt-vc.html">IETF SD-JWT VC (v01)</a></td>
  </tr>
  <tr>
    <td><strong>Key Management (Holder)</strong></td>
    <td><code>cnf</code> claim (with JWK key binding)</td>
    <td><a href="https://drafts.oauth.net/oauth-sd-jwt-vc/draft-ietf-oauth-sd-jwt-vc.html">IETF SD-JWT VC (v01)</a></td>
  </tr>
  <tr>
    <td><strong>Issuance</strong></td>
    <td>
      <div class="block">
      <p>OID4VCI</p>
      Pre-Authorized Code Flow
      <ul>
        <li>User Pin</li>
      </ul>
      Authorization Code Flow
      <ul>
        <li>PAR</li>
      </ul>
      Only single, immediate credential issuance supported
      </div>
    </td>
    <td><a href="https://openid.net/specs/openid-4-verifiable-credential-issuance-1_0.html">OIDF OID4VCI (draft 13)</a></td>
  </tr>
</table>

## Credential Format

As credential format, SD-JWT VCs as defined in [SD-JWT-based Verifiable Credentials](https://drafts.oauth.net/oauth-sd-jwt-vc/draft-ietf-oauth-sd-jwt-vc.html) MUST be used.

The following JWT Claims MUST be supported

| Claim | Requirement |
| - | - |
| `iss` | REQUIRED |
| `iat` | REQUIRED |
| `exp` | OPTIONAL |
| `cnf` | REQUIRED |
| `vct` | REQUIRED |

- The claims above MUST NOT be made selectively disclosable by the Issuer, and are always present in the SD-JWT VC presented by the Holder.
- The `exp` claim expresses the validity of an SD-JWT VC and will be present in the SD-JWT VC issued by the Issuer.
- The `iss` claim MUST be an HTTPS URL. This value will later be used to obtain the Issuer's signing key.
- The `cnf` claim MUST include the JSON Web Key in the `jwk` sub claim.

## Key Management

### Issuer Key Management

This profile supports web-based key resolution. The public key used to validate the Issuer’s signature on the SD-JWT VC MUST be obtained from the SD-JWT VC Issuer’s metadata (so called `jwt-issuer` well-known endpoint).

- The JOSE header `kid` MUST be used to identify the respective key.
- Metadata MUST contain either `jwks` or `jwks_uri` to reference the issuer key set.

Below is a non-normative example of `jwt-issuer` metadata including `jwks`.

```json
{
    "issuer": "http://issuer.example.org",
    "jwks": {
      "keys": [
        {
          "kty": "EC",
          "use": "sig",
          "crv": "P-256",
          "kid": "1Jdpq0-Eu0KnZ4R9mapqSiFQfTVvHFg_SrLYifwz8Fc",
          "x": "HniLkguKhi6AJhe3oYTWu5vu0twbtv_CcfXKRJOTBbA",
          "y": "AKZV9n_cXTmW1FcsCDj9Omj4AlWYBv8YOuJQcx967l0",
          "alg": "ES256"
        }
      ]
    }
}
```

### Key Binding

For Cryptographic Key Binding, the `cnf` claim MUST be used. The claim MUST include a JSON Web Key in the `jwk` sub claim.

The following `jwk` claims MUST be supported

| Claim | Requirement |
| - | - |
| `kty` | REQUIRED |
| `crv` | REQUIRED |
| `x` | REQUIRED |
| `y` | REQUIRED |

Below is a non-normative example of the `cnf` claim.

```json
{
  "cnf": {
    "jwk": {
      "kty": "EC",
      "crv": "P-256",
      "x": "TCAER19Zvu3OHF4j4W4vfSVoHIP1ILilDls7vCeGemc",
      "y": "ZxjiWWbZMQGHVWKVQ4hbSIirsVfuecCE6t4jT9F2HZQ"
    }
}
```

## OpenID4VC Credential Format Profile

This section describes how the SD-JWT VC is used in conjunction with OID4VCI.

 The [OpenID4VC High Assurance Interoperability Profile with SD-JWT VC](https://openid.github.io/oid4vc-haip-sd-jwt-vc/draft-oid4vc-haip-sd-jwt-vc.html) MUST be adopted. The following sections provide clarification or describe exceptions to the aforementioned profile.

### Credential Example

The SD-JWT VC MUST be composed of the following claims.

| Claim | Type | Requirement |
| - | - | - |
| `vct` | String | REQUIRED |
| `given_name` | String | REQUIRED |
| `family_name` | String | REQUIRED |
| `birthdate` | Date | REQUIRED |

The `birthday` claim is represented in the ISO 8601:2004 `YYYY-MM-DD` format.

Note that this set of claims is intentionally kept small and simple to promote interoperability. Issuers MAY support additional claims, but Wallets and Relying Parties are not required to support these additional claims.

The following is a non-normative example of an unsecured payload of an SD-JWT VC.

```json
{
  "vct": "https://credentials.openid.net/gain-poc-simple-identity-credential",
  "given_name": "Ken",
  "family_name": "Tanaka",
  "birthdate": "1961-12-01"
}
```

The following is a non-normative example of the SD-JWT VC containing only the claims that are selectively disclosable.

```json
{
  "_sd": [
    "5fTt3uzYW-Ke6Hiks334JD-gqTPCyS0_pZ9jZyfC_SY",
    "FYM7RdYZOhMUKf0E-klsVnibw0b1_qcuUlq4dcbL7EY",
    "GhPyKMbb6cNFhNj8gcDZGx6MG-W8bQL4vgXKBXBNbLQ",
    "LRey9-q7OPOOZMb3glUI6CpszEbiAh4SbrutU9NmupM",
    "eEuvZ_wl4sMD5tybhkqvqFu7n_tTpvr6bfR8yNAG608"
  ],
  "vct": "https://credentials.openid.net/gain-poc-simple-identity-credential",
  "iss": "https://issuer.example.org",
  "iat": 1683000000,
  "exp": 1883000000,
  "_sd_alg": "sha-256",
  "cnf": {
    "jwk": {
      "kty": "EC",
      "crv": "P-256",
      "x": "TCAER19Zvu3OHF4j4W4vfSVoHIP1ILilDls7vCeGemc",
      "y": "ZxjiWWbZMQGHVWKVQ4hbSIirsVfuecCE6t4jT9F2HZQ"
    }
  }
}
```

The following are disclosures belonging to the claims from the above example.

__Claim__ `given_name`:

 * SHA-256 Hash: `eEuvZ_wl4sMD5tybhkqvqFu7n_tTpvr6bfR8yNAG608`
 * Disclosure:
 `WyI2d0p6dGQ4Z0NrTTJyalZhIiwiZ2l2ZW5fbmFtZSIsIktlbiJd`
 * Contents: `["6wJztd8gCkM2rjVa","given_name","Ken"]`

__Claim__ `family_name`:

 * SHA-256 Hash: `FYM7RdYZOhMUKf0E-klsVnibw0b1_qcuUlq4dcbL7EY`
 * Disclosure:
 `WyJWeGNvR1N1Y2JUanEzdnYxIiwiZmFtaWx5X25hbWUiLCJUYW5ha2EiXQ`
 * Contents: `["VxcoGSucbTjq3vv1","family_name","Tanaka"]`

__Claim__ `birthdate`:

 * SHA-256 Hash: `5fTt3uzYW-Ke6Hiks334JD-gqTPCyS0_pZ9jZyfC_SY`
 * Disclosure:
 `WyJZeU1uY2I1MDBTOXdvbUNoIiwiYmlydGhkYXRlIiwiMTk2MS0xMi0wMSJd`
 * Contents: `["YyMncb500S9womCh","birthdate","1961-12-01"]`

Note that the above example SD-JWT also contains two decoy digests.

The following is a non-normative example of the secured SD-JWT VC containing all the claims and disclosures.

```
eyJ0eXAiOiJzZCtqd3QiLCJhbGciOiJFUzI1NiJ9.eyJ2Y3QiOiJodHRwczovL2NyZWRlbnRpYWxzLm9wZW5pZC5uZXQvZ2Fpbi1wb2Mtc2ltcGxlLWlkZW50aXR5LWNyZWRlbnRpYWwiLCJpc3MiOiJodHRwczovL2lzc3Vlci5leGFtcGxlLm9yZyIsImlhdCI6MTY4MzAwMDAwMCwiZXhwIjoxODgzMDAwMDAwLCJfc2RfYWxnIjoic2hhLTI1NiIsImNuZiI6eyJqd2siOnsia3R5IjoiRUMiLCJjcnYiOiJQLTI1NiIsIngiOiJUQ0FFUjE5WnZ1M09IRjRqNFc0dmZTVm9ISVAxSUxpbERsczd2Q2VHZW1jIiwieSI6Ilp4amlXV2JaTVFHSFZXS1ZRNGhiU0lpcnNWZnVlY0NFNnQ0alQ5RjJIWlEifX0sIl9zZCI6WyI1ZlR0M3V6WVctS2U2SGlrczMzNEpELWdxVFBDeVMwX3BaOWpaeWZDX1NZIiwiRllNN1JkWVpPaE1VS2YwRS1rbHNWbmlidzBiMV9xY3VVbHE0ZGNiTDdFWSIsIkdoUHlLTWJiNmNORmhOajhnY0RaR3g2TUctVzhiUUw0dmdYS0JYQk5iTFEiLCJMUmV5OS1xN09QT09aTWIzZ2xVSTZDcHN6RWJpQWg0U2JydXRVOU5tdXBNIiwiZUV1dlpfd2w0c01ENXR5YmhrcXZxRnU3bl90VHB2cjZiZlI4eU5BRzYwOCJdfQ.DEMO_SIGNATURE~WyI2d0p6dGQ4Z0NrTTJyalZhIiwiZ2l2ZW5fbmFtZSIsIktlbiJd~WyJWeGNvR1N1Y2JUanEzdnYxIiwiZmFtaWx5X25hbWUiLCJUYW5ha2EiXQ~WyJZeU1uY2I1MDBTOXdvbUNoIiwiYmlydGhkYXRlIiwiMTk2MS0xMi0wMSJd~
```

## Signing Algorithm

Issuers, holders and verifiers MUST support P-256 (secp256r1) as a key type with ES256 JWT algorithm for signing and signature validation whenever this profiles requires. This includes

- SD JWT-VC
- Key Binding JWT (Holder)
- PAR Request Object

## OpenID for Verifiable Credential Issuance

This profile describes two issuance flows, both part of the OID4VCI specification.

1. Pre-Authorized Code Flow
2. Authorization Code Flow

Credentials MUST be issued immediately. At this point in time, batch and deferred issuance is not part of the conformance profile.

## Document History

-00

- Initial version
- Add version to SD-JWT VC and OID4VCI
- Add credential example
- Reference OpenID4VC HAIP with SD-JWT VC section 7.2 as the credential profile instead of defining a new one
