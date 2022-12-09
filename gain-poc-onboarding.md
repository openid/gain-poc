# GAIN PoC Technical (IDP) Onboarding

IDPs: Please provide information required to test your IDP implementation: How to onboard, what test data to use, etc.

Note: For the role of the RP, this demo implementation can be used: https://github.com/yescom/gain-poc-examples

## IDP: yes.com Ecosystem

**Description:**

[*yes®*](https://yes.com) is an open banking ecosystem that provides
identity assurance and electronic signature services based on online
banking identities.

**Contact:**

Technical issues: *partner.support\@yes.com*; everything else: Daniel
Fett, *danielf\@yes.com*

**Access:**

yes.com provides the "Test IDP", issuer URL
https://testidp.sandbox.yes.com/issuer/10000002. Credentials are
provided on[
](https://yes.com/docs/rp-devguide/latest/ONBOARDING/index.html)[*this
website*](https://yes.com/docs/rp-devguide/latest/ONBOARDING/index.html).
If you need custom credentials, e.g., a custom redirect URI, please send
a mail to [*partner.support\@yes.com*](mailto:partner.support@yes.com)
with the data provided on the website.

The FAPI2 security profile must be used.

**Test users:**

A range of test user accounts with differing sets of data are available,
e.g.: Peter, Erika, Paula, Hans, Anna (no password required). The user
details available for the respective users are available[
](https://jsonformatter.org/json-pretty-print/?url=https://testidp.sandbox.yes.com/services/userdetails/)[*here*](https://jsonformatter.org/json-pretty-print/?url=https://testidp.sandbox.yes.com/services/userdetails/).

**Note:**

The account chooser described in the documentation can be skipped.
OpenID Connect Discovery starts with the issuer URL of the Test IDP
provided above.


## IDP: BankID Sweden

**Description:**

bankid.com provides identity verification and signature services to
almost every (\> 98%) adult Swedish citizen.

**Contact:**

Technical issues: *teknikinfo\@bankid.com*

(Please include the word GAIN in the subject line)

Everything else: Carl Hössner *carl.hossner\@bankid.com*

**Access:**

OpenID Configuration:

[*https://gain.oidc.pki.nu/.well-known/openid-configuration*](https://gain.oidc.pki.nu/.well-known/openid-configuration)

JWKS endpoint

[*https://gain.oidc.pki.nu/jwks*](https://gain.oidc.pki.nu/jwks)

We'll register RP:s present in this document on or before the 29th of
november.

**Test users:**

In order to integrate with the BankID OpenID Connect Provider för the
GAIN PoC, you will need to obtain a *test *BankID for iOS or Android.
First, you need to download the BankID app from App Store or Google Play
and configure the app for test according to these instructions:

[*https://www.bankid.com/en/utvecklare/test/skaffa-testbankid/testbankid-konfiguration*](https://www.bankid.com/en/utvecklare/test/skaffa-testbankid/testbankid-konfiguration)

Then obtain and install a BankID for test by following the instructions
here:

[*https://www.bankid.com/en/utvecklare/test/skaffa-testbankid/test-bankid-get*](https://www.bankid.com/en/utvecklare/test/skaffa-testbankid/test-bankid-get)

Usage: After your Client has redirected the browser to BankID:s OpenID
Provider and the QR-code is shown, open the BankID app and tap the
\"Scan QR\" button in order to identify yourself.

**Note:**

Note that the timeout of the test system is 30 seconds, so if you\'re
getting errors after entering your PIN, please try again since you need
to both scan the QR code and enter your PIN within 30 seconds.

## IDP: Dizme

**Description:**

[*DIZME*](https://dizme.io) is the first decentralized identity network
that combines the benefits of the SSI world as well as the compliance to
eIDAS regulation perimeter.

**Contact:**

Technical issues: *sergio.shevchenko\@etuitus.it*

All other issues: *daniele.citterio\@infocert.it*

**Access:**

OpenID Configuration:

[*https://gain-oidc-cl.dizme.io/.well-known/openid-configuration*](https://gain-oidc-cl.dizme.io/.well-known/openid-configuration)

**Test users:**

In order to test you need obtain client\_id and secret calling

POST on https://gain-oidc-cl.dizme.io/v2.0/intra-backoffice/client with

-   redirect\_url
-   scope - only openid is supported
-   domain - domain of your service, without https://
-   img\_url - externally available png or jpg image url

this will return you **client\_id** and **secret**.

You will also need to obtain Verified Credential in Dizme App available
on Google Play Store or Apple AppStore. When starting the registration
procedure (on username selection screen, click Advanced), select Stage
Net. Once accessed, you need a Verified Identity credential;

-   if you are an Italian citizen you can add your own id documents
    directly in the wallet.\
    Select Add Credentials and Add Verified Identity

-   otherwise go to[
    ](https://back2work.dizme.io/self_login)[*https://back2work.dizme.io/self\_login*](https://back2work.dizme.io/self_login)
    and scan the QR code to connect to DepoPortal IdP and create a self
    Verified Identity to be used in the Interop Testing environment.

## IDP: Authlete

### Description:

[Authlete](https://www.authlete.com/) is a set of Web APIs with which developers can implement their own authorization servers / OpenID providers that conform to OAuth 2.0, OpenID Connect, Financial-grade API, and other related global standards.

### Contact:

| Purpose   | Email Address        |
|:----------|:---------------------|
| General   | info@authlete.com    |
| Business  | bizdev@authlete.com  |
| Sales     | sales@authlete.com   |
| PR        | pr@authlete.com      |
| Technical | support@authlete.com |

or via the [contact form](https://www.authlete.com/contact/).

### Access:

#### Server Configuration

| Configuration          | Value                                                            |
|:-----------------------|:-----------------------------------------------------------------|
| Issuer Identifier      | https://fapidev-as.authlete.net/                                 |
| Discovery Endpoint     | https://fapidev-as.authlete.net/.well-known/openid-configuration |
| Authorization Endpoint | https://fapidev-www.authlete.net/api/authorization               |
| Token Endpoint         | https://fapidev-as.authlete.net/api/token                        |
| UserInfo Endpoint      | https://fapidev-as.authlete.net/api/userinfo                     |
| JWK Set Document       | https://fapidev-as.authlete.net/api/jwks                         |

#### Client Configuration

| Configuration  | Value              |
|:---------------|:-------------------|
| Client ID      | `5899463614448063` |
| Client Type    | confidential       |
| Authentication | `self_signed_tls_client_auth` ([RFC 8705](https://www.rfc-editor.org/rfc/rfc8705.html) [Section 2.2.1](https://www.rfc-editor.org/rfc/rfc8705.html#section-2.2.1)) |
| Private Key    | [key.pem](https://github.com/yescom/gain-poc-examples/blob/main/credentials/authlete/key.pem)   |
| Certificate    | [cert.pem](https://github.com/yescom/gain-poc-examples/blob/main/credentials/authlete/cert.pem) |
| Redirect URIs  | https://fapidev-api.authlete.net/api/mock/redirection/11794872185 <br> http://localhost:3000/yes/oidccb |

#### Example

* [Authorization request with response_type=id_token](https://fapidev-www.authlete.net/api/authorization?client_id=5899463614448063&response_type=id_token&nonce=123456789&scope=openid&redirect_uri=https://fapidev-api.authlete.net/api/mock/redirection/11794872185&claims={"id_token":{"verified_claims":{"verification":{"trust_framework":null},"claims":{"given_name":null,"family_name":null,"birthdate":null,":age_18_or_over":null}}}},"transformed_claims":{"age_18_or_over":{"claim":"birthdate","fn":["years_ago",["gte",18]]}}})

### Test users:

| Configuration | Value  |
|:--------------|:-------|
| Login ID      | `inga` |
| Password      | `inga` |
| Datasets      | [document_800_63A.json](https://github.com/authlete/java-oauth-server/blob/master/src/main/resources/ekyc-ida/examples/response/document_800_63A.json) + [document_UKTDIF.json](https://github.com/authlete/java-oauth-server/blob/master/src/main/resources/ekyc-ida/examples/response/document_UKTDIF.json) |

### Resources

* [java-oauth-server](https://github.com/authlete/java-oauth-server/) - Source code of the authorization server
* [OpenID Connect for Identity Assurance, explained by an implementer](https://darutk.medium.com/oidc4ida-93aedffa3058) - Technical article


## TA/IDP/OP: oidc-federation.online

**Description:**

oidc-federation.online is an indipendent and non-profit project whose purpose is to promote the adoption of OpenID Connect Federation.

**Contact:**

Technical issues: *demarcog83@gmail.com*

**Access:**

**Trust Anchor**

[https://trust-anchor.oidc-federation.online/.well-known/openid-federation](https://trust-anchor.oidc-federation.online/.well-known/openid-federation)

[https://trust-anchor.oidc-federation.online/.well-known/openid-federation?format=json](https://trust-anchor.oidc-federation.online/.well-known/openid-federation?format=json)

**Trust Anchor demo onboarding interface**

It validates the entity configuration and the authority_hints before accepting any submission.

[https://trust-anchor.oidc-federation.online/onboarding/registration/](https://trust-anchor.oidc-federation.online/onboarding/registration/)


**Relying Party**

[https://trust-anchor.oidc-federation.online/oidc/rp/.well-known/openid-federation](https://trust-anchor.oidc-federation.online/oidc/rp/.well-known/openid-federation)

[https://trust-anchor.oidc-federation.online/oidc/rp/.well-known/openid-federation?format=json](https://trust-anchor.oidc-federation.online/oidc/rp/.well-known/openid-federation?format=json)

**Relying Party landing page**

[https://trust-anchor.oidc-federation.online/oidc/rp/landing](https://trust-anchor.oidc-federation.online/oidc/rp/landing)


**OpenID Provider for interop tests**

[https://trust-anchor.oidc-federation.online/oidc/op/.well-known/openid-federation](https://trust-anchor.oidc-federation.online/oidc/op/.well-known/openid-federation)

[https://trust-anchor.oidc-federation.online/oidc/op/.well-known/openid-federation?format=json](https://trust-anchor.oidc-federation.online/oidc/op/.well-known/openid-federation?format=json)


**Test users:**

username: **user**
password: **oidcuser**

**Note:**

oidc-federation.online is based on [spid-cie-oidc-django](https://github.com/italia/spid-cie-oidc-django) and on the italian implementation profile of OpenID Connect Federation and OpenID Connect iGov.

Gain-PoC participants who want to navigate/manage the administration interface (backend) can ask for credentials and a guided tour.