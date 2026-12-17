# Approov integration FAQ

Find answers to common platform and policy questions. Use the linked procedure and official documentation to confirm behavior for the installed version and active account. [Agent workflow](../SKILL.md#operating-guidance)

**Q. My backend returns 401 for a token the app fetched successfully. Why?**
Most often the backend was given the **general account secret** but the domain signs tokens with a **keyset**, so the signature never matches. Use the keyset entry whose `kid` matches the domain.
*Source: [references/troubleshooting.md §12.5l](troubleshooting.md#125l-backend-rejects-valid-tokens--account-secret-vs-per-domain-keyset).*

**Q. What timeout should the attestation path (proxy/gateway) use?**
Leave the timeouts at their defaults. The SDK tries the primary, the secondary and then the failover Approov endpoint, each with its own timeout. If you must set a timeout on a proxy, gateway or app-level wait around a token fetch, make it at least the sum of the primary, secondary and failover timeouts, so that the SDK can try all three. Approov support can give you the current values. A shorter timeout ends the fetch early and causes retries that increase latency.

**Q. After upgrading the Approov SDK, iOS attestations fail (Android still works). Why?**
An unversioned **iOS** registration is keyed to the Approov SDK version, so bumping the SDK invalidates it. Re-register the new build (`approov registration -add app.ipa -unversioned`). iOS **does** support app-signing-certificate auto-registration for **development / enterprise** builds, but **not** for App Store / TestFlight (Apple re-signs those with a shared certificate). Released iOS apps use unversioned CLI registration. Android auto-registers via its signing cert, independent of SDK version.
*Source: [references/troubleshooting.md §12.5h](troubleshooting.md#125h-registration-invalidated-by-sdk-upgrade-or-testflight-ios-vs-android).*

**Q. Is `MITM_DETECTED` always a real attack?**
No. The SDK reports `MITM_DETECTED` for any TLS trust failure on its own connection to Approov. Typical causes are a debugging, corporate or ISP proxy, a VPN or antivirus that inspects traffic, and a captive portal. Test the device's reach to Approov on a clean network, and **never disable pinning** to "fix" it.
*Source: [dev mode §5.5](dev-mode.md#55-add-a-proxy-charles--proxyman--mitmproxy) and [troubleshooting §12.2a](troubleshooting.md#122a-the-device-cannot-reach-approov).*

**Q. How do I let my own dev/test device pass without weakening production?**
Use a dev key or force-pass that device; both are non-production and must never ship.
*Source: [references/dev-mode.md](dev-mode.md).*

**Q. Do I have to fetch tokens or configure pins myself?**
The package handles fetching and pinning for requests it controls. Initialization alone cannot protect a plain client. Use the package client for OkHttp and the package session for Swift URLSession. With React Native, confirm interception after other SDKs initialize. Check the actual request at the gateway and verify the active client's pinning separately.
*Source: [Wire the request](package.md#63-initialize-before-any-protected-request) and [verify protection](package.md#7-verify-protection-is-active-pinning--token-injection).*

**Q. Does always-pass allow a debugging proxy?**
No. It changes the cloud's attestation policy. `ALWAYS_PROCEED` changes how the app handles a token fetch failure. Neither disables TLS checks. Follow [proxy setup and restoration](dev-mode.md#55-add-a-proxy-charles--proxyman--mitmproxy).

**Q. How does my backend verify the token, and decode the ARC safely?**
Authorize only with the pass key for that API and all required verifier checks. A fail-key match authenticates a failure for diagnostics only. Ignore the ARC if neither key verifies the token. An admin can export separate key sets with `approov secret -getBackendConfig backend.json` (CLI ≥ 3.6.0).

*Source: [§10](backend-and-config.md#10-backend-token-enforcement) + [references/troubleshooting.md §12.5m](troubleshooting.md#125m-backend-arc-decoding--only-decode-approov-issued-tokens) + [references/arc-codes.md](arc-codes.md).*

**Q. What does an ARC code mean?**
It encodes *why* attestation failed (one or more flags). Decode it with `approov token -showArcInfoCurl` or on the backend; the exact encoding→flag mapping is **account-specific** (from `arcFlagMappings`).
*Source: [references/arc-codes.md](arc-codes.md).*

**Q. A third-party SDK (e.g. ForgeRock) makes its own HTTPS calls. Can Approov pin those?**
Yes. Read Approov's managed pins via `getPins`/fetchPins and pass them to that SDK, but fetch a token first so config + pins are populated.
*Source: [references/troubleshooting.md §12.5k](troubleshooting.md#125k-pinning-a-third-party-sdk-that-makes-its-own-connections).*

**Q. Which role do I need for a CLI command, and which role should a coding agent use?**
Most reads and day-to-day changes work with a `dev` role. Operations that can affect production apps or expose secrets need `admin` (some accept `admin` or `delegate`), for example `secret`, `users`, `policy -set` and `api -remove`. Give a coding agent its own `dev` role, and let it run only read commands without asking ([agent CLI access](agent-cli-access.md)). Confirm each command's role in the official CLI reference.
*Source: official CLI reference <https://docs.approov.io/cli-tool-reference/>.*
