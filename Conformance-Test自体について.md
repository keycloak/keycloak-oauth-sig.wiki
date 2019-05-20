[Conformance Test](https://gitlab.com/openid/conformance-suite)自体についてのページです。Conformance Testは随時変更される可能性があります。ここで記載されている内容は、tag:[release-v3.0.2](https://gitlab.com/openid/conformance-suite/tree/release-v3.0.2)について調査したものです。

# Conformance Testの種別（テストプラン）

  OP(OpenID Provider)向けのCertificateの種別に応じて2つあります。

* FAPI R/W OP w/ MTLS

   GUIで選択するテストプランは"FAPI-RW-ID2:with mtls Test Plan"となります。

* FAPI R/W OP w/ Private Key

   GUIで選択するテストプランは"FAPI-RW-ID2:with private key and mtls holder of key Test Plan"となります。

参照: [Conformance Testing for FAPI Read/Write OPs](https://openid.net/certification/fapi_op_testing/)

# テストプランの違い
 前述のテストプランに共通な点は、以下となります。

* テストの対象：認可サーバー（OP:OpenID Provider）向け。
* テストが検査対象とする標準仕様：[FAPI-RW-ID2（Implementer's Draft ver 2）](https://openid.net/specs/openid-financial-api-part-2-ID2.html)。
* Holder-of-Key Mechanismの実現方法：[MTLS]のSection 3 [Mutual TLS Client Certificate-Bound Access Tokens](https://tools.ietf.org/html/draft-ietf-oauth-mtls-14#section-3)。

 この2つの異なる点は、以下となります。
* クライアントの認証方法
  * FAPI R/W OP w/ MTLS : [MTLS]のSection 2 [Mutual TLS for OAuth Client Authentication
](https://tools.ietf.org/html/draft-ietf-oauth-mtls-14#section-2)にある方法（クライアントの証明書の利用）。
  * FAPI R/W OP w/ Private Key : OIDCのSection 9 [Client Authentication](https://openid.net/specs/openid-connect-core-1_0.html#ClientAuthentication)にある方法の内、private_key_jwtによる方法。

# リソースサーバーの存在

OP向けのConformance Testですが、FAPI-RW-ID2の要件に準拠したリソースサーバーを用意する必要があるようです。`AbstractFAPIRWID2ServerTestModule`の`requestProtectedResource()`あたりを参照ください。

また、リソースサーバーは、OpenBankingの一部の[仕様](https://openbanking.atlassian.net/wiki/spaces/DZ/pages/5785171/Account+and+Transaction+API+Specification+-+v1.1.0#AccountandTransactionAPISpecification-v1.1.0-Endpoints)に沿って実装する必要があるように見えます。`CallAccountsEndpointWithBearerToken`あたりを参照ください。