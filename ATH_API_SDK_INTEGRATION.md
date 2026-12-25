# ATH SDK v1.1.2 integration

- Bundle ID: `com.ath.ios`
- API host: `https://athcheat.shop`
- Verify endpoint: `POST /api/sdk/verify`
- Package: `ATH ELITE`
- SDK protocol: request HMAC v2 (timestamp, nonce, body SHA-256) and response HMAC v2.

The app's `ATHAPILicenseSDK.swift` now uses the ATH SDK v1.1.2 request and response
contract. The prior Worker endpoint `/api/license/verify` is no longer used for
license verification.

## Security warning

The supplied SDK configuration contains an HMAC secret. A secret embedded in an
iOS app can be extracted from a distributed IPA, so this integration follows the
provided SDK protocol for compatibility but is not a strong secret boundary.
For production, ask the API operator for a public-client flow or a server-side
proxy that keeps the HMAC secret off-device. Rotate the supplied HMAC secret if
this SDK ZIP has been shared publicly.

## Required server response

The endpoint must return `ok`, `status`, `expires`, `request_nonce`,
`server_timestamp`, `response_signature`, and `device_id`. The response signature
must use the exact ATH SDK v1.1.2 canonical response format.
