# Backend Token Enforcement & Account Configuration Checks

Covers §10–§11: proving the backend accepts valid and rejects invalid/missing tokens, and the account-consistency command checklist.

---

## 10. Backend Token Enforcement

The package supplies the token on requests from its HTTP client. The API or gateway makes the enforcement decision before the request reaches business logic. For the first production release, roll out enforcement in monitor mode ([From POC to production, P4](production-path.md#p4-roll-out-enforcement-in-monitor-mode)).

### Test the verifier

Agree on the scope first. In **observe mode**, record each verdict and forward regardless of the Approov result. Keep origin enforcement of Approov off too. Check ordinary user authentication, routing and upstream health independently. In an **authorized enforcement test**, reject every non-passing case before business logic. Never switch a customer's observe-only pilot to blocking to run these checks.

Hold the hostname, checked path, method and user credentials constant. Use fresh test inputs for each hostname. The curl examples below isolate token checks. Supply the route's usual authentication. For binding or signature requirements, use a compatible test harness or the real app. A bare curl request cannot prove signed-request acceptance.

In a private local terminal generate examples with `approov token -genExample api.example.com` and `approov token -genExample api.example.com -type invalid`. Load just the token values into local `VALID_TOKEN` and `FAIL_TOKEN` shell variables without shell history, tracing or logging. Check the expiry. Check the backend validation result alongside the HTTP status. [Approov token CLI reference](https://docs.approov.io/cli-tool-reference/debugging-monitoring-testing/#token-commands)

```bash
# Token-only examples for a dedicated test route
printf 'Approov-Token: %s\n' "${VALID_TOKEN:?}" | curl -H @- https://api.example.com/endpoint
printf 'Approov-Token: %s\n' "${FAIL_TOKEN:?}" | curl -H @- https://api.example.com/endpoint
unset VALID_TOKEN FAIL_TOKEN
curl https://api.example.com/endpoint
curl -H "Approov-Token;" https://api.example.com/endpoint
curl -H "Approov-Token: NO_NETWORK" https://api.example.com/endpoint
```

The [curl header syntax](https://curl.se/docs/manpage.html#-H) uses a trailing semicolon to send an empty field. Check whether a gateway normalizes empty fields to missing ones. Neither input may pass.

| Test input on a checked route | Expected verifier result | In enforcement |
| --- | --- | --- |
| Passing token with required credentials and signatures | Pass | Continue to normal API checks |
| Genuine failure token | Failed attestation, even when its fail-key signature verifies | Reject |
| Missing, empty or status-valued header | No valid token | Reject |
| Unknown signer, malformed token or unexpected algorithm | Untrusted token | Reject |
| Correctly signed but expired test fixture | Expired | Reject |
| Token for a different host | Wrong domain or audience | Reject |
| Valid token with a missing or invalid required message signature | Signature check fails | Reject |

Also send a real request from the registered app, repeat with the previous build without Approov, and compare a neighboring unchecked route. Correlate the request ID and the verifier decision. An unchecked path should retain its original behavior. Confirm that the app can recover from an error.

### Cloudflare Worker POC

For the [Approov beta Worker](https://github.com/approov-beta/approov-verifier-cloudflare-worker#quickstart), record the tested revision and check its requirements. Use these steps only for an agreed Cloudflare pilot.

1. Start with the exact `workers.dev` hostname, a dedicated ES256 key ID and `APPROOV_MODE = "annotate"`. Use only synthetic data and test tokens with an echo upstream. Verify the host and separate pass and fail keys. For this quickstart the admin must place the export as `approov-config.json` beside `wrangler.toml` in the private deployment workspace. Ensure it is ignored by Git. Run `npm run validate:config` before an approved deployment and remove the local copy afterwards.
2. Check `tokenResult` for passing (`PASS`), genuine failing (`FAIL`), missing (`MISSING_HEADER`), unknown signer (`INVALID_SIG`) and expired (`EXPIRED`) inputs. Check the [outcome reference](https://github.com/approov-beta/approov-verifier-cloudflare-worker#outcome-reference) for the deployed revision. The Worker adds `Approov-Result` to the **upstream request**. Inspect origin evidence or structured Worker logs. Only an echo service reflects it to the client.
3. Before routing to staging, agree on rollback ownership and save the previous route, DNS and upstream. Use the actual origin and verify the incoming hostname and key ID. Reuse a matching registration. Register only if absent, then refresh the export and generate new test inputs. Set `APPROOV_PROTECTED_PATHS` to the pilot prefixes. A Worker route can still invoke the Worker for other paths. The path setting limits verification and annotation, while the app attaches tokens by configured host.
4. Repeat the tests on the routed API. Verify that unchecked paths are unannotated and that neither Worker nor origin blocks based on Approov. Compare errors and latency to the original app. If routing fails, restore the previous route or custom-domain and DNS configuration and confirm origin health. Deleting a custom domain alone does not restore an origin.

Check [message signing support](https://github.com/approov-beta/approov-verifier-cloudflare-worker#message-signing-checks) on the deployed revision. Record `messageSigningResult` separately from `tokenResult`. If both signatures are required, set `APPROOV_MESSAGE_SIGNING_REQUIRED = "both"` on a compatible revision and test each missing member. Check the install public key claim and supply the account signing secret via the Worker secret store. If only token validation is in scope, leave signature verification pending.

Record the observed verdicts separately from enforcement. An observe-only POC succeeds when the expected verdicts appear, unchecked paths stay unannotated, and the apps continue to work within the agreed error and latency limits. Enforcement remains pending.

### Check callers and origin access

Before enabling blocking, build a row for **each hostname, method and route** from gateway configuration, access logs and service owners. Record client type, supported versions, authentication, verification point, expected verdict, test evidence and owner. Include older apps, browsers, WebViews, partners, webhooks, scheduled jobs and internal services.

1. For mobile-only routes, verify every supported client uses the protected path. For shared routes, separate callers onto distinct routes or use independently authenticated policies for authorized non-mobile callers. Keep unresolved routes in observe mode. A missing token, version header or user agent cannot establish an exemption.
2. Identify where rejection occurs. If the gateway enforces, restrict origin traffic to trusted ingress. If the backend relies on a gateway annotation, authenticate that hop and ensure the gateway strips or replaces caller-supplied verdict headers. For Cloudflare, only trust `Approov-Result` from the authorized Worker path. If another entry point must exist, require its own equivalent verification.
3. Check alternate hostnames, direct origin access, failover routes and CDN rules. Bypass shared caches on protected paths or verify every request before a cached response can be returned. Never reuse another request's authorization decision.
4. In authorized staging tests, confirm a legitimate request succeeds. Repeat without a valid token after warming the cache. Verify direct and alternate paths cannot return protected data without validation, and a client-supplied verdict cannot grant access. Confirm legitimate non-mobile calls and excluded paths still work. Record the decision at the enforcing layer.

See the [Worker's trusted ingress guide](https://github.com/approov-beta/approov-verifier-cloudflare-worker/blob/main/docs/backend-enforcement.md). In an observe-only pilot, record untested blocking checks as pending.

### Check verifier configuration

- [Configure pass keys for the expected host](setup.md#34-export-the-key-for-backend--gateway-validation). Only use `kid` to select among trusted keys for that host. Never merge fail keys into the authorization set. [Pass and fail key sets](https://docs.approov.io/operations/managing-key-sets/)
- Token signature verified using the algorithm matching your keyset (HS256 symmetric, or ES256/RS256 asymmetric). `none` and other algorithms are rejected.
- Expiry is enforced server-side.
- Reject tokens for another domain. If keys are shared across hosts, enable and validate the expected audience with the account owner before relying on domain isolation.
- The account secret is not visible in mobile source, CI logs, or build config.
- Token check runs in middleware **before** business logic, on **all** protected routes.

### 10.1 Check message signatures

With combined signing the app sends one `Signature` and one `Signature-Input` header (RFC 9421) with up to two members, `install` and `account`, over the same covered components:

```
Signature-Input: install=("@method" "@target-uri" "approov-token" ...);created=...;expires=...;alg="ecdsa-p256-sha256", account=("@method" "@target-uri" "approov-token" ...);created=...;expires=...;alg="hmac-sha256"
Signature: install=:<base64>:, account=:<base64>:
```

| Member | Verify with | Token claim | Account setup |
|---|---|---|---|
| `install` | the install public key carried in the token (base64 DER) | `ipk` | `approov policy -setInstallPubKey on` |
| `account` | per-device key = HMAC-SHA-512(account message-signing key, device ID), and signature = HMAC-SHA-256 | `mskid` (key ID), `did` (device ID) | `approov secret -messageSigningKey change`, then `-messageSigningKey get-base64` for the backend |

**Checks:**
- Verify the token **first**, then the signature(s), and require the `approov-token` component to be covered.
- Explicitly require the agreed members. For combined verification, require both valid signatures and their corresponding token claims. The presence of a claim alone cannot prove the request was signed.
- Enforce `created` / `expires`. The 3.7.x packages take these from the Approov servers' clock, so device clock skew no longer pushes them out of range. Keep the backend clock in NTP sync.
- Coordinate key changes with every verifier owner before rotation. Verify the new `mskid` is supported and plan for outstanding tokens.

Full procedures: [Installation Message Signing](https://docs.approov.io/operations/message-signing/installation/) and [Account Message Signing](https://docs.approov.io/operations/message-signing/account/).

---

## 11. Account Configuration Checks

Use [role-appropriate access](agent-cli-access.md#what-the-agent-runs). An admin checks monitoring. The production owner runs all production commands.

```bash
approov api -list                        # all registered protected domains
approov api -getWildcardMode             # must be OFF in production
approov appsigncert -list                # registered signing certificates
approov pin -api <domain> -list          # explicit pins per domain
approov pin -getManagedTrustRoots        # fallback for domains without explicit pins
approov device -list                     # check for pinning overrides
approov policy -getRejectionReasons      # is rejection-reason logging enabled?
approov monitoring -get                  # admin checks recipients and alert settings
```

**Checks:**
- Every domain that should be protected is listed; subdomain variants are distinct.
- Wildcard mode is `OFF` in production.
- [Check explicit pins and Managed Trust Roots](package.md#74-account-side-pinning-verification) for every protected domain. An empty pin list alone is inconclusive. Check device overrides too.
- Rejection reasons are enabled if the backend should include ARC in error responses.
- Check [monitoring email by environment](monitoring.md). Dedicated POC accounts have no email recipients. Production needs confirmed delivery before release and both elevated failure thresholds before blocking. Contact configuration alone does not enable failure alerts.
- The registrations match the actual delivered artifacts and signing identities. Check `approov registration -list` for individual builds.
