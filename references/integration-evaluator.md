# Approov Integration Evaluator

## Purpose

Evaluate whether a customer integration actually enforces Approov protection end to end. The output should be evidence-based: identify what is protected, what is bypassable, what is missing, and what must change before the integration can be considered correct.

Use current official Approov documentation when exact SDK versions, package names, or platform quickstart APIs matter. Prefer these sources:

- Approov quickstarts: https://approov.io/resource/quickstarts/
- Direct SDK integration (to assess an existing one only, never as a recommendation): https://docs.approov.io/direct-sdk-integration/
- Reference guide: https://ext.approov.io/docs/latest/approov-usage-documentation/
- Official examples: https://github.com/approov

## Triage

First classify the integration scope:

- **API Protection**: mobile app fetches an Approov token and backend/API gateway rejects requests without a valid token.
- **Runtime Secrets Protection**: app retrieves/substitutes secrets at runtime instead of shipping them in the app.
- **Dynamic Pinning**: app applies Approov-managed public key pins to protect channels carrying Approov tokens or secure strings.
- **Advanced features**: token binding, message signing, custom JWTs, installation attributes, App Attest/Play Integrity, DeviceCheck, web protection.

Then identify:

- Mobile platform and framework: Android, iOS, watchOS, HarmonyOS, React Native, Flutter, Cordova, Ionic, Unity, KMM, Xamarin, MAUI, etc.
- Network stack: OkHttp, Retrofit, HttpsUrlConnection, URLSession, Alamofire, Ktor, Axios/XMLHttpRequest, fetch, gRPC, API gateway, custom client.
- Backend stack or gateway: Express, FastAPI, Spring, NGINX, Kong, Cloudflare Worker, AWS API Gateway, Tyk, Laravel, etc.
- Protected domains/endpoints and any expected exclusions.
- Whether you have source code, built artifacts, runtime logs, Approov CLI output, network captures, or only a customer description.

## Evidence To Gather

Collect concrete evidence before judging correctness:

- App manifests/build files and dependency declarations showing the Approov SDK/package and version.
- Approov initialization code and where it runs during app startup.
- All HTTP client construction paths and API call helpers. Look for bypass clients.
- Backend middleware/gateway configuration that validates Approov tokens.
- Tests or scripts proving valid, missing, invalid, and expired tokens are handled correctly.
- Approov account evidence when available:
  - `approov api -list`
  - `approov api -getWildcardMode`
  - `approov appsigncert -list`
  - `approov registration -list`
  - `approov pin -api <domain> -list`
  - Redacted admin evidence from `approov monitoring -get` and the production owner’s delivery acknowledgement where applicable
  - `approov policy -getAudience`, `-getIssuer`, `-getIssuedAt`, `-getSubject`, `-getRejectionReasons`
- Runtime evidence:
  - Android logs such as `adb logcat | grep Approov`
  - iOS/macOS Console logs filtered for `Approov`
  - observed request headers showing `Approov-Token` on protected API calls, without exposing full production tokens
  - backend access logs showing rejection of unprotected traffic

Do not ask the developer to share account secrets, private keys, full production tokens, management tokens, or onboarding emails. Redact secrets in findings.

## Correctness Criteria

### Mobile SDK or Package

Pass criteria:

- The customer used the official quickstart/package for the actual platform and network stack. A direct SDK integration is a finding: recommend the per-library or universal package for that stack ([no package for your stack](package.md#61c-no-package-for-your-network-stack)).
- Approov is initialized once early in app startup with the correct account config before protected API calls can run.
- Protected traffic goes through the Approov-aware client/interceptor/wrapper. There are no alternate clients, debug paths, feature flags, retry paths, background jobs, WebViews, native modules, or upload/download libraries that call protected APIs without Approov.
- Tokens are fetched immediately before protected requests. App code does not cache Approov tokens; the SDK handles caching internally and performs checks on each fetch.
- Synchronous token fetches are not made on the main/UI thread.
- Fetch failures are handled by status:
  - network/MITM/poor-network failures lead to a user-initiated retry or appropriate failure state
  - unknown/unprotected URL behavior is intentional and matches account configuration
  - unexpected errors are logged safely
- Raw Approov tokens are not logged in production. Use loggable token support or redacted logs for diagnostics.
- Development keys, forced-pass mechanisms, demo domains, wildcard mode, and temporary registration mechanisms are absent from production builds unless explicitly justified and scoped.

Common mobile failure patterns:

- Approov package installed but the app still uses an unwrapped HTTP client.
- Only one demo request is protected; real authenticated endpoints are not.
- Token fetch is performed at login only, then cached by app code.
- A precheck is treated as the only protection. Precheck is only a user-experience aid; protected APIs must still require valid Approov tokens.
- `UNKNOWN_URL` or `UNPROTECTED_URL` appears in logs for endpoints that the developer believes are protected.
- Secure strings are fetched but original hardcoded API keys or bearer credentials remain in source, resources, logs, or build config.

### Backend API Enforcement

Pass criteria:

- Every endpoint that requires Approov protection rejects requests with no token, malformed token, incorrectly signed token, and expired token.
- Token validation runs in middleware, gateway policy, or an equivalent centralized layer before business logic and expensive downstream processing.
- Approov checking is independent from user authentication. User auth proves who is calling; Approov proves the calling software is a valid app instance.
- The backend verifies the JWT signature using the configured algorithm and key material for that API domain:
  - default account domains usually use `HS256` with the account secret, which must be stored as a backend secret only
  - keyset domains may use asymmetric algorithms such as `RS256`, allowing backend verification with public key material
  - JWE domains require decryption/verification logic matching the account configuration
- Only pass keys authorize requests. A verified fail-key signature identifies a genuine rejection even if it has the same key ID.
- The backend rejects algorithm confusion attempts. It must not accept `none` or unexpected algorithms.
- The backend enforces token expiry with synchronized server time and a minimal grace period only if needed.
- If audience, issuer, issued-at, subject, token binding, or custom claims are enabled, the backend verifies the expected claims.
- Example valid and invalid tokens generated by `approov token -genExample <domain>` and `-type invalid` are covered by tests or manual verification.

Common backend failure patterns:

- Middleware decodes JWTs without verifying signatures.
- Signature verification is correct, but only some routes are protected.
- Backend accepts expired tokens or ignores expiry.
- Backend trusts Approov token information endpoints for online validation. Those endpoints are for diagnostics; production validity must be checked locally by verifying the token.
- Account secret appears in mobile code, frontend code, repository history, logs, CI output, or client configuration.
- Backend accepts tokens issued for one domain/account/user context on another protected API.

### Approov Account Configuration

Pass criteria:

- Each protected hostname is present in `approov api -list`; subdomains are explicitly listed because domains are distinct.
- No protected API relies on wildcard mode in production. Wildcard mode is for discovery and gradual transition only.
- Domains that should be token-protected are not configured as `type:none`/`-noApproovToken` unless they intentionally use only pinning or managed trust roots.
- App signing certificates and/or app registrations match the shipped Android/iOS/watchOS/HarmonyOS builds.
- Temporary registrations and development app signing certificates are not left as production dependencies.
- [Monitoring email](monitoring.md) is off for the dedicated POC account. Production API monitoring is checked and test delivery acknowledged before release. Both elevated failure thresholds are verified before blocking.
- [Caller coverage and origin access](backend-and-config.md#check-callers-and-origin-access) are verified, including shared routes, legacy versions, origin restrictions and cached responses.
- Dynamic pins or managed trust roots are configured for domains that carry Approov tokens or secure strings.
- Keyset configuration, `kid`, algorithm, and backend verification keys match.

### Dynamic Pinning

Pass criteria:

- Protected token/secure-string channels are pinned unless there is a documented compensating control.
- If an existing integration calls the SDK directly, the app calls `getPins("public-key-sha256")` or `getPinsJSON` and applies those pins to the actual TLS stack.
- Pinning logic uses domain-specific pins first, then `*` managed trust root pins if present, otherwise leaves unconfigured domains unpinned.
- The app responds to dynamic configuration updates. If the networking stack bakes pins into a client instance, the client is rebuilt when Approov reports configuration changes.
- Non-standard ports are accounted for in pin collection and validation.

Common pinning failure patterns:

- Pins are retrieved but never wired into the TLS stack.
- Pins are only applied to one HTTP client while other clients bypass them.
- Static pins were copied from an old certificate and no update path exists.
- Pinning is disabled to make a corporate proxy or debugging tool work in production.

### Token Binding

Pass criteria:

- Token binding is used when Approov tokens should be bound to user authorization data or another stable request context.
- The app sets binding data through the SDK/package, commonly via `setDataHashInToken` or the quickstart's binding-header mechanism.
- The backend recomputes the SHA-256 hash of the same binding value and compares it with the `pay` claim.
- The bound value is stable enough to avoid excessive token refetching. Do not bind to data that changes every request unless the design accounts for latency and rate limits.
- `approov token -genExample <domain> -setDataHashInToken <data>` is used to test backend binding logic.

Common token-binding failure patterns:

- App sets binding data but backend ignores `pay`.
- Backend checks `pay` against the wrong value, encoding, prefix, or header.
- Binding uses a bearer token that is frequently refreshed, causing unexpected token fetch latency.

### Runtime Secrets Protection

Pass criteria:

- Secrets are removed from app source, resources, build config, repository history, logs, and packaged artifacts.
- The app uses the official secure string or substitution mechanism for the relevant network stack.
- Protected secrets are only fetched/substituted for apps that pass Approov attestation.
- Failure to fetch/substitute a secret fails closed for security-sensitive requests.
- Header prefixes such as `Bearer ` are handled by the package configuration rather than string-splicing mistakes.

Common secrets-protection failure patterns:

- Approov retrieves a secret, but the same API key remains hardcoded as a fallback.
- Debug builds, test fixtures, CI variables, or mobile resources still include production secrets.
- Secret substitution happens after logging, so logs expose the substituted secret.

## Severity Guidance

Use severity based on exploitability and protection bypass:

- **Critical**: production protected API can be called without a valid Approov token; backend secret/private key exposed to clients; token signature not verified; hardcoded production secret remains in shipped app when secrets protection is claimed.
- **High**: important endpoints bypass middleware; app has alternate unprotected HTTP clients; expired/invalid tokens accepted; production depends on wildcard mode, development key, or temporary registration; token binding is claimed but not verified server-side.
- **Medium**: dynamic pinning incomplete; tokens logged in production; poor failure handling allows confusing or insecure fallback; account monitoring/registration gaps could cause outage or delayed detection.
- **Low**: docs, test coverage, diagnostics, or operational hygiene issues that do not currently bypass protection.

## Review Workflow

1. Map the expected protection model and enumerate the APIs/secrets that must be protected.
2. Review mobile initialization and dependency setup for the exact platform/network stack.
3. Trace every protected request from call site to network send. Confirm it receives Approov behavior and cannot bypass it.
4. Review backend/gateway enforcement before business logic. Confirm missing, invalid, incorrectly signed, expired, wrong-claim, and wrong-domain tokens are rejected.
5. Compare source behavior with Approov account configuration.
6. Check runtime evidence: logs, token generation tests, backend responses, and metrics if available.
7. Produce findings with file paths, line numbers, command outputs, request examples, and a clear remediation.

## Output Format

Lead with findings, ordered by severity. For each finding include:

- **Title**
- **Severity**
- **Evidence**
- **Why it matters**
- **Remediation**
- **Validation**

For rollout reviews, give [separate POC, release and enforcement decisions](production-and-reference.md#poc-acceptance-report) with unresolved checks and owners.

After findings, include:

- **Protected surface**: what appears correctly protected.
- **Unverified assumptions**: data you did not have.
- **Recommended tests**: specific valid/invalid token, missing header, expired token, pinning, and bypass-client checks.
- **Source docs used**: links to the Approov docs or quickstarts consulted.

If there are no findings, say so directly and list the residual risks or missing evidence.
