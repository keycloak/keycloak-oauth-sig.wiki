Here information on [Conformance Test](https://gitlab.com/openid/conformance-suite) itself is described. Please note that Conformance Test is still under development. What stated here is about tag:[release-v3.0.2](https://gitlab.com/openid/conformance-suite/tree/release-v3.0.2).

# Conformance Test Type and Each Corresponding Test Plan

  As for Certificate for OP(OpenID Provider), there are 2 conformance tests type and each corresponding test plans.

* FAPI R/W OP w/ MTLS

   In Conformance Test server's GUI, you need to select Test Plan "FAPI-RW-ID2:with mtls Test Plan".

* FAPI R/W OP w/ Private Key

   In Conformance Test server's GUI, you need to select Test Plan "FAPI-RW-ID2:with private key and mtls holder of key Test Plan".

Please refer to [Conformance Testing for FAPI Read/Write OPs](https://openid.net/certification/fapi_op_testing/) in detail.

# Difference between Test Plans
 Common points between test plans are the following:

* Target : Authorization Server (OP:OpenID Provider)
* Referred Specification : [FAPI-RW-ID2(Implementer's Draft ver 2)](https://openid.net/specs/openid-financial-api-part-2-ID2.html)
* How to realize Holder-of-Key Mechanism : [MTLS] Section 3 [Mutual TLS Client Certificate-Bound Access Tokens](https://tools.ietf.org/html/draft-ietf-oauth-mtls-14#section-3)

 Differences between test plans are the following:
* How to authenticate OAuth2 Client
  * FAPI R/W OP w/ MTLS : [MTLS] Section 2 [Mutual TLS for OAuth Client Authentication
](https://tools.ietf.org/html/draft-ietf-oauth-mtls-14#section-2) (using X.509 Certificate presented from a client in TLS Handshake)
  * FAPI R/W OP w/ Private Key : OIDC Section 9 [Client Authentication](https://openid.net/specs/openid-connect-core-1_0.html#ClientAuthentication) private_key_jwt (Using JWS Client Assertion)

# Necessity of Preparing Resource Server to Conduct OP's Conformance Test

To run OP's Conformance Test, it seems that you need to prepare Resource Server which conforms to Resource Server's requirements in FAPI-RW-ID2. Please refer to the class `AbstractFAPIRWID2ServerTestModule` method `requestProtectedResource()` as an example.

Also, it seems that such the Resource Server need to conform to some part of OpenBanking's [specifications](https://openbanking.atlassian.net/wiki/spaces/DZ/pages/5785171/Account+and+Transaction+API+Specification+-+v1.1.0#AccountandTransactionAPISpecification-v1.1.0-Endpoints). Please refer to Class `CallAccountsEndpointWithBearerToken` as an example.