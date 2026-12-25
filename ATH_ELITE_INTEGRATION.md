# ATH ELITE integration

Merged from `ATHIOS_FINAL-fixed.zip` into the 5013/3013 source:

- Keychain-backed ATH ELITE license login gate
- ATH API verification SDK and response validation
- ATH ELITE login screen and supplied ATH logo as login/app icon branding
- Product display name and unsigned IPA workflow renamed to ATH ELITE
- Main UI reduced to two tabs: **Feature** and **Account**
- Account tab contains **Account**, **License**, and **Verified Device** sections matching the ATHIOS style
- Legacy 5013 feature modules remain in source for compatibility, but are not reachable from the main UI

The app bundle identifier is `com.ath.ios` and its configured App Group is `group.com.ath.ios`. Update the Apple Developer App ID, App Group registration, provisioning profile, and signing entitlements to match before signing. Sideloading tools may replace or remove unsupported App Group entitlements; verify the effective entitlements on the installed build. Build and device validation must be performed on macOS/Xcode.

## Online maintenance sync

The project now includes `MaintenanceSyncService`, `MaintenanceModels`, and `MaintenanceStatusView`. When `ATHMaintenanceAPIBaseURL` is set in `Info.plist`, the app registers a device session and polls the Cloudflare Worker every 10 seconds while the app is active. It receives maintenance state and server-managed Feature button names, then acknowledges allow-listed commands.

Patch and restore commands are authenticated and downloaded into `Application Support/ATHMaintenance` with a timestamped backup of any existing staged file. A running signed iOS app cannot rewrite its own sealed bundle; this integration therefore stages packages safely and does not claim to mutate the installed IPA directly. Existing app-specific patch services can consume the staged package after target validation and backup checks.

Set `ATHMaintenanceAPIBaseURL` to the deployed Worker URL before building. No Xcode/macOS compiler is available in the current environment, so source-level integration was completed but compile/sign/IPA validation remains required on macOS.

The matching backend package is `ATH_ELITE-cloudflare-control.zip`; its `DEPLOY.md` contains the Wrangler commands for D1, R2, the admin secret, migration, and deployment.

## License verification client contract (iOS)

The iOS client posts to `POST /api/license/verify` over HTTPS. The request includes
`key`, `device_id`, `device_name`, `os_info`, `app_bundle_id`, `app_version`, and
`dylibs`, plus the `X-ATH-Client` and `X-ATH-Bundle-ID` headers. The Worker should
treat `app_bundle_id` as an application identifier, not as a secret.

A successful response must be JSON containing `ok: true`, a non-empty `status`,
an ISO-8601 expiry string (`expires` or `expires_at`), and the exact `device_id`
that was submitted. `server_timestamp`, when provided, must be within five
minutes of the device clock. Error responses should use a non-2xx HTTP status
where appropriate and a stable `error` code such as `key_expired`,
`key_deleted`, `key_revoked`, or `key_not_found`.

The iOS client now checks HTTP status before decoding, supports the common
`expires_at` and device-ID field aliases, and rejects a response bound to a
different device. This is client-side compatibility hardening only; the Worker
implementation and its live response still need to be checked to confirm the
deployed API follows this contract. No signing secret is embedded in the app.
