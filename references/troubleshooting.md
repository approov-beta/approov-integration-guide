# Troubleshoot an Approov integration

This guide covers problems that a developer meets while integrating Approov on development and test devices: during a POC or the first integration of an app. For each problem it says what evidence to collect and which check finds the cause.

Patterns that appear only across many users in production (for example failures that cluster on one network, one device model or one OS version) are out of scope. Collect the evidence in [§12.0](#120-evidence-you-can-collect) and contact Approov support ([§14.4](production-and-reference.md#144-getting-help)).

## Start with the symptom

| What you observe | First check |
| --- | --- |
| The API or gateway rejects a request, including HTTP `400`, `401` or `403` | [Check the failure stage and verifier error code](#126-diagnose-backend-rejections) |
| The app fetches a token, but the API sees no header | [Check request mutation and the active HTTP client](#layer-3-was-the-request-actually-mutated) |
| The fetch status is `NO_NETWORK`, `POOR_NETWORK` or `NO_APPROOV_SERVICE` on an emulator or test device | [Check that the device can reach Approov](#122a-the-device-cannot-reach-approov) |
| The fetch status is `MITM_DETECTED` | [Keep the Approov domains out of the proxy](dev-mode.md#55-add-a-proxy-charles--proxyman--mitmproxy), then [check that the device can reach Approov](#122a-the-device-cannot-reach-approov) |
| Attestation is rejected, or the status is `UNKNOWN_URL` | [Check the build, policy and domain](#122-expecting-pass-getting-fail-common-causes) |
| You need the reason for a rejection | [Read the ARC](#121-read-the-arc-from-the-token) |
| `app-not-registered` after an SDK upgrade, or only on TestFlight | [Register the new build](#125h-app-registration-fails-after-an-sdk-upgrade-or-on-testflight) |
| An Android app that builds its client with dependency injection sends requests without a token | [Check the client construction order](#125b-missing-token-on-requests-from-a-dependency-injected-android-client) |
| React Native on Android: the interceptor or pinner is missing | [Check the client factory](#125c-react-native-android-client-is-missing-its-interceptor-or-pinner) |
| React Native on iOS: requests use an unregistered session | [Check the session registration](#125d-react-native-ios-requests-use-an-unregistered-session) |
| `bad-hmac` only in the release build | [Compare the packaged SDK with the official artifact](#125e-sdk-integrity-errors-in-a-release-build) |
| The Android app hangs or reports an ANR in `initialize()` | [Inspect the blocked thread](#125g-android-app-hangs-during-initialization) |
| The verifier rejects a token that the app fetched | [Compare the verifier keys](#125l-the-verifier-rejects-a-token-the-app-fetched) |
| A signature member is missing, or a signature fails on one platform | [Message signing setup](package.md#66-recommended-token-and-signing-setup-always_proceed--combined-signing) and [backend verification](backend-and-config.md#101-check-message-signatures) |
| After an upgrade to 3.7.x, requests are no longer signed or no longer proceed on failures | [Install the mutator again after every `initialize`](package.md#66-recommended-token-and-signing-setup-always_proceed--combined-signing) |
| The upstream API receives a status or key name in place of a secure string | [Secure string failure behavior](failure-and-secure-strings.md#94-failure-behavior) |
| A third-party SDK makes its own HTTPS calls to your API | [Pin the third-party connections](#125k-pinning-a-third-party-sdk-that-makes-its-own-connections) |
| The data-binding hash in the token is missing or stale | [Set the hash before the fetch](#125s-the-token-carries-an-unexpected-data-binding-hash) |
| You cannot access the account or recover the PIN | [Account recovery](#account-recovery) |

## 12. Troubleshooting

### Account recovery

The emailed onboarding code, local management token, token password and recovery PIN serve different purposes. The PIN appears in the terminal after successful initialization. It never arrives by email.

- **Expired code or lost machine.** Ask another admin to check `approov users -list` privately and send a fresh code to the address already holding the role with `approov users -sendOnboardingTo <email>`. Run `approov init <account> <code>` locally and save the PIN.
- **Forgotten password with the role still installed.** Run `approov password -sendCode`, then `approov password -setWithCode <code>` in a private terminal.
- **No other admin.** If you have the PIN, start recovery locally with `approov init <account> <email>` and follow the prompt. Check the exact account, address and spam folder. Allow at least five minutes between attempts. The response does not confirm whether an account or address matched.
- **Still locked out or missing the PIN.** Check for an existing authorized installation. If none is available, contact [Approov support](production-and-reference.md#144-getting-help) for guidance. Never send a PIN, management token, password or onboarding code to support or an agent.

### 12.0 Evidence you can collect

Collect the evidence before you change anything. A fetch status, an HTTP response and a backend verification result describe different points of the same request, so record all three for one affected request, with its timestamp, platform, package and SDK versions, and hostname.

| Evidence | How to get it | What it tells you |
|---|---|---|
| Package and SDK versions | The app's manifest: `package.json`, `build.gradle`, `Package.resolved`, `Podfile.lock`, `pubspec.lock` | Which package documentation and behavior apply ([§6.1a](package.md#61a-finding-a-packages-own-documentation)) |
| Token fetch status and loggable token | The package log at `DEBUG`. The exact log lines and how to turn them on are in the "Diagnostics" section of the package's `ADVANCED.md`. Android: `adb logcat`. iOS: Console or `log stream` | Whether the SDK got a token, and the status when it did not |
| Rejection reason | The `arc` claim of the loggable token ([§12.1](#121-read-the-arc-from-the-token)) | Why attestation failed on that device |
| Reachability of Approov from the device | `approov sdk -accessedURLs`, then a request from the device ([§12.2a](#122a-the-device-cannot-reach-approov)) | Whether the device's network can reach the Approov service |
| Headers on the outgoing request | The gateway or backend request log, or a proxy capture of your API with the Approov domains excluded ([dev mode §5.5](dev-mode.md#55-add-a-proxy-charles--proxyman--mitmproxy)) | Header presence, token or status classification and signature member names, with raw values redacted |
| Backend decision | The verifier's logged result and the [verifier tests](backend-and-config.md#test-the-verifier) | Whether the backend, or something in front of it, rejects the token |
| Account state | Read-only CLI commands ([§12.4](#124-verify-account-configuration-is-consistent), [agent CLI access](agent-cli-access.md#what-the-agent-runs)) | Registered domains, pins, policy, registrations, force-pass devices |

The package never logs a raw token. Keep raw tokens, keys and secrets out of logs, chat and source control.

### 12.1 Read the ARC from the token

The **Attestation Response Code (ARC)** in the `arc` claim tells which signals contributed to a rejection. Interpret it with the active policy and the affected build. Flag meanings: [arc-codes.md](arc-codes.md).

Take the `arc` value from the loggable token in the package log, then decode it:

```bash
approov token -showArcInfoCurl     # prints a curl command; run it with the ARC for the full description
approov token -showTokenInfoCurl   # prints a curl command; run it with a token for validity, arc and expiry
```

In the backend, decode the `arc` only after the backend verifies that Approov issued the token ([§12.5m](#125m-backend-arc-decoding-only-decode-approov-issued-tokens)).

<a id="122-expecting-pass-getting-fail--common-causes"></a>

### 12.2 Expecting PASS, getting FAIL: common causes

| Symptom | First check | If confirmed |
|---|---|---|
| Rejected on a device that passed before | Compare the ARC, the build registration and the active policy with the last good request | Correct the [registration](setup.md#4-register-app-signing-certificates) or the policy |
| Rejected on an emulator or with a debugger attached | Read the ARC (`emulator`, `debug`) and check the policy for development | Choose a [development option](dev-mode.md#5-developer-mode) |
| `UNKNOWN_URL` | Compare the request's actual hostname with `approov api -list` | [Add the API domain](setup.md#33-generate-a-signing-key-and-register-the-api) if it is missing |
| `NO_APPROOV_SERVICE`, `NO_NETWORK` or `POOR_NETWORK` | Check the bundled config string, then [the device's reach to Approov](#122a-the-device-cannot-reach-approov) | Correct the config string or the device's network |
| `MITM_DETECTED` | Check whether a proxy, VPN or security app intercepts the connection to Approov | [Keep the Approov domains out of the proxy](dev-mode.md#55-add-a-proxy-charles--proxyman--mitmproxy) |
| The API rejects a request after a `SUCCESS` fetch | Check which component rejected it and whether the token reached the verifier | [Backend rejection triage](#126-diagnose-backend-rejections) |

### 12.2a The device cannot reach Approov

**Symptom.** On an emulator, simulator or test device, the fetch status is `NO_NETWORK`, `POOR_NETWORK`, `NO_APPROOV_SERVICE` or `MITM_DETECTED`, and no token arrives.

**What to check.**

1. Get the Approov service URLs for the account. The command also prints an example `curl` check for the primary Approov servers, which returns HTTP 200 when they are reachable.

   ```bash
   approov sdk -accessedURLs
   ```

2. Send a GET to one of these URLs **from the device**, not from your computer: for example from the sample app's networking code, from a debug screen in your app, or from the device browser. Record the HTTP status or the error.
3. Compare with the same request from your computer. An iOS Simulator uses the Mac's network. An Android emulator has its own network and DNS.

| Result on the device | Likely cause | Next step |
|---|---|---|
| No response, or a DNS error | The emulator has no working network or DNS | Restart the emulator with a cold boot, check its DNS, then repeat the GET |
| A certificate error, or a page from a proxy, VPN or security app | Something intercepts the connection to Approov | Exclude the Approov domains from it ([dev mode §5.5](dev-mode.md#55-add-a-proxy-charles--proxyman--mitmproxy)) |
| Blocked by a firewall or VPN | The network blocks the Approov domains | Ask the network owner to allow the URLs from step 1 |
| HTTP 200, but the fetch still fails | The device reaches Approov | Check the config string in the app ([setup §3](setup.md#3-account-setup)) and the package log |

### 12.3 Verify a token manually

```bash
approov token -genExample api.example.com               # valid example token
approov token -genExample api.example.com -type invalid # intentionally invalid token
approov token -check <token-string>                     # verify a token string directly
```

Use the [verifier tests](backend-and-config.md#test-the-verifier) to compare both requests with the same authentication. Check the verifier's decision and reason for each. In observe mode, both requests may be forwarded. In an authorized enforcement test, confirm that the invalid token causes rejection for the expected reason.

### 12.4 Verify account configuration is consistent

```bash
approov whoami                          # Which account and role are active?
approov api -list                       # Is the domain registered?
approov pin -api api.example.com -list  # Explicit domain pins
approov pin -getManagedTrustRoots       # Fallback when no explicit pins exist
approov device -list                    # Check device pinning overrides
approov policy -get                     # Is the policy appropriate for this environment?
approov forcepass -listDevices          # Any unexpected force-passes?
approov forcefail -listDevices          # Any unexpected force-fails?
approov appsigncert -list               # Is the signing certificate registered?
approov registration -list              # Is the iOS build registered?
```

### 12.5 Common integration issues

Compare the evidence before you apply a change. Several causes can produce the same status.

<a id="125b-di-singleton-race--unprotected-client-cached-permanently-android"></a>

#### 12.5b Missing token on requests from a dependency-injected Android client

**What to check.** Trace construction of the actual `OkHttpClient` used on the failing route. Compare the Hilt provider's execution time with initialization completion. A provider that selects a standard client before initialization can keep returning that client for the lifetime of the singleton.

**If confirmed.** Make initialization a prerequisite for constructing the protected client, await successful setup and keep slow initialization off the main thread. Never let dependency injection fall back silently to an unprotected client. Repeat a cold-start request and confirm that the cached client adds the token. [Dependency injection setup](package.md#64-dependency-injection--singleton-order-android)

<a id="125c-okhttpclient-factory-replaced-by-analytics-sdk-android"></a>

#### 12.5c React Native Android client is missing its interceptor or pinner

**What to check.** In the React Native package, compare `getPinningDiagnostics()` immediately after initialization with the result just before the first protected request. If `isInterceptorPresent` or `isPinnerPresent` changes to `false`, check whether another library, such as Datadog, New Relic or Firebase Performance, replaces the `OkHttpClientFactory` in that interval.

**If confirmed.** Follow the [client factory setup](package.md#71-android-okhttpclient-factory-health-check), including `ApproovService.updateClientFactory(true)`. Verify both flags and the outgoing header on the same route.

<a id="125d-ios-swizzle-conflict--session-not-registered"></a>
<a id="125d-ios-requests-use-an-unregistered-session"></a>

#### 12.5d React Native iOS requests use an unregistered session

**What to check.** If the request lacks a mutation event, inspect its `URLSession` creation time and delegate. Look for `IMP CONFLICT`, `SKIPPING session creation` or `skipping dataTaskWithRequest for unregistered session` in the native log.

**If confirmed.** Follow the React Native package's documentation for session registration ([session registration](package.md#72-ios-session-registration-and-pinning)), then retest the same request. The options are: initialize Approov after the other SDKs, `ApproovService.setMaxReswizzleAttempts(3)`, or `ApproovService.fetchWithApproov(url, options)` for a request that must not miss protection.

<a id="125e-sdk-binary-modified-by-obfuscation--build-hardening-android--ios"></a>

#### 12.5e SDK integrity errors in a release build

**Symptom.** `bad-hmac` (or another integrity failure) in the ARC for the obfuscated release build, while the debug build passes.

**What to check.** Match the exact SDK version, library ID, platform and architecture before comparing artifacts. Use the build lockfile and `approov sdk -list`. The [SDK download command](https://docs.approov.io/cli-tool-reference/app-management/) requires an output path and defaults to the latest library when the ID is omitted.

```bash
# Android example. Set LIBRARY_ID to the matching Android library ID first.
approov sdk -getLibrary reference.aar -libraryID "${LIBRARY_ID:?Select the matching SDK library}"
unzip -l reference.aar
unzip -l app.apk
```

Extract the corresponding `libapproov.so` for the same ABI from each archive into separate directories and compare both with `shasum -a 256`. For iOS use the matching device framework or archive, for example `approov sdk -getLibrary reference.xcframework -libraryID "$LIBRARY_ID"`. Compare equivalent slices before signing or linking. Do not compare a signed app executable to an SDK archive.

If the hashes differ, check the selected inputs and compare the SDK before and after each build step to isolate the change. A matching hash rules out modification of that binary only.

**If confirmed.** Exclude the Approov SDK from every post-processing step. The SDK binary must never be modified:

- **Android:** exclude `libapproov.so` from DexGuard, R8 or ProGuard native processing and from any `.so` stripping step.
- **iOS:** exclude the Approov framework or static library from iXGuard and similar tools.

The exact directive depends on the tool and the project. For DexGuard, add `-printconfiguration dexguard-final-config.txt` and look in the merged configuration for `adaptresourcefilecontents`, `encryptnativelibraries` and `keepresourcefiles`. Negate them for the SDK, for example `-encryptnativelibraries !**/libapproov.so,**`. Then repeat the hash comparison on the new build.

<a id="125g-app-hang--anr-during-initialize-keystore-key-generation-on-the-main-thread"></a>

#### 12.5g Android app hangs during initialization

**Symptom.** ANR or a long cold-start hang. The stack shows `Approov.initialize()` and Android KeyStore key generation. Often first-run only.

**What to check.** Inspect the blocked thread in the ANR trace. On a first run the SDK can generate a hardware-backed key through Android KeyStore, which is slow on some devices.

**If confirmed.** Call `ApproovService.initialize()` off the main thread (a background thread, or a background isolate on Flutter), and hold the first protected request until it completes. Cold-start the device again to confirm.

<a id="125h-registration-invalidated-by-sdk-upgrade-or-testflight-ios-vs-android"></a>

#### 12.5h App registration fails after an SDK upgrade or on TestFlight

**Symptom.** `app-not-registered` after an SDK upgrade, or on iOS TestFlight or beta builds, while Android works.

**What to check.** Compare the failing build's Approov SDK version and distribution channel with `approov registration -list`. An iOS registration, also an `-unversioned` one, is tied to the Approov SDK build in the registered IPA.

**If confirmed.**
- Register the new build: `approov registration -add app.ipa -unversioned`. Any Approov SDK upgrade needs a new registration, also a minor one.
- If only a watch app or an app extension fails, register that binary too (`-appex` or `-watchOS`), or use `appsigncert -autoReg` for builds that are not distributed through the App Store. See [setup §4](setup.md#4-register-app-signing-certificates).
- Check that the build uses the intended account, and that nothing changed the binary after you registered it.

#### 12.5k Pinning a third-party SDK that makes its own connections

**Symptom.** A separate SDK (an identity provider SDK, a payment SDK) makes HTTPS calls to your API outside the Approov-enabled HTTP client, so the Approov pins do not apply to them.

**If confirmed.** Read the Approov pins with the package's `getPins` and give them to the third-party SDK. Fetch a token first, because on a new install the pins arrive with the first fetch. Use the pins for the host, or the `*` entry (managed trust roots) when the host has none. Call `getPins` off the main thread. The exact method names are in the package's `REFERENCE.md`.

<a id="125l-backend-rejects-valid-tokens--account-secret-vs-per-domain-keyset"></a>

#### 12.5l The verifier rejects a token the app fetched

**Symptom.** The backend or Worker returns `401` for tokens that the device fetched with `SUCCESS`.

**What to check.** Compare the key that the domain uses with the verifier's algorithm and key ID. A domain on a keyset needs that keyset's key, not the account secret.

**If confirmed.** Configure the verifier from `approov secret -getBackendConfig backend.json` (admin role). It lists the key ID that each API domain uses and the matching pass and fail keys. Select by the expected host, algorithm and `kid` within the pass set. The corresponding fail key can have the same ID. Never authorize using that key.

<a id="125m-backend-arc-decoding--only-decode-approov-issued-tokens"></a>

#### 12.5m Backend ARC decoding: only decode Approov-issued tokens

Anyone can send data to your backend, so never decode an `arc` from a token that you cannot prove Approov issued:

1. Verify the token with the **pass** key. If the signature verifies, you can decode the `arc`. Authorization still requires expiry, domain and other configured checks.
2. If not, verify it with the **fail** key. If it verifies, record a failed attestation. You may decode the `arc` for diagnostics. Never treat this result as a pass.
3. Otherwise the token is of unknown origin. Ignore its `arc`.

Get the pass and fail keys, `arcEncodingSecret` and `arcFlagMappings` once with `approov secret -getBackendConfig` ([setup §3.4](setup.md#34-export-the-key-for-backend--gateway-validation)). A domain on the account secret has no fail key, so its failure tokens cannot be verified. Contact Approov support to move it to a keyset.

<a id="125s--data-binding-hash-not-reflected-in-the-token-set-it-before-the-fetch"></a>

#### 12.5s The token carries an unexpected data-binding hash

**Symptom.** A request bound to app data is rejected, or the backend sees the previous data hash.

**What to check.** Compare when the app sets the data hash with when the token is fetched for that request. A fetch that is already in progress can carry the previous value.

**If confirmed.** Set the data hash before the request that must carry it. Confirm by decoding the token's `pay` claim.

<a id="126-debugging-backend-401-rejections--systematic-triage"></a>
<a id="126-debugging-backend-401-rejections-systematic-triage"></a>

### 12.6 Diagnose backend rejections

HTTP `400`, `401` and `403` can come from several layers. Before changing the app or account, identify the component that rejected this request.

1. Record the HTTP status, request ID and any sanitized failure stage and error code. Look for fields such as `error.stage` and `error.code`. Keep raw tokens, credentials and full response bodies out of reports.
2. Match the request ID to the gateway and backend logs. If the response hides the reason, ask the verifier owner for the decision and error code. Check whether request validation or user authentication stopped the request before the verifier ran.
3. Follow the reported stage. For example, HTTP `400` with stage `approov_token` and code `token_missing` means the verifier received no token. Check [the outgoing request](#layer-3-was-the-request-actually-mutated) and whether the gateway forwarded the header. A `400` alone cannot establish that cause. If the verifier reports a signature failure, check the signature decision for that same request.

<a id="layer-0--ensure-log-level-is-sufficient-to-see-evidence"></a>

#### Layer 0: Make the package log visible

Set the package log level to `DEBUG` in a debug build. The package's `ADVANCED.md` ("Diagnostics") gives the call and the log lines it writes. No Approov log lines at all usually means a log level that hides them, not a missing interceptor.

<a id="layer-1--is-the-problem-app-side-or-backend-side"></a>

#### Layer 1: Is the problem in the app or in the backend?

Use [the verifier tests](backend-and-config.md#test-the-verifier) for the same test domain. Compare the backend's verdict for the example token with its verdict for the app request.

| Observation | Next check |
| --- | --- |
| The valid example passes and the invalid example is rejected | Continue with the token fetch and the request mutation on the failing app route |
| The verifier rejects the valid example | Check the verifier keys and configuration ([Layer 5](#layer-5-backend-or-worker-token-validation)) |
| Another check rejects the request before or after the Approov check | Supply the expected authentication, signature or binding inputs and repeat |
| The verifier marks a missing or invalid token as passing | Check the route and verifier configuration. Forwarding alone is expected in observe mode |

<a id="layer-2--was-a-token-fetched"></a>

#### Layer 2: Was a token fetched?

Look for the package's token fetch line for the request URL in the device log. It holds the loggable token, or the fetch status when there is no token.

| Fetch result | Meaning | Action |
|---|---|---|
| Loggable token | The SDK got a token | Continue to Layer 3 |
| `UNKNOWN_URL` | The SDK does not know the request's domain | Compare the hostname with `approov api -list` |
| `NO_APPROOV_SERVICE`, `NO_NETWORK`, `POOR_NETWORK` | The SDK did not reach Approov | [Check the device's reach to Approov](#122a-the-device-cannot-reach-approov) |
| `MITM_DETECTED` | Something intercepts the connection to Approov | [Keep the Approov domains out of the proxy](dev-mode.md#55-add-a-proxy-charles--proxyman--mitmproxy) |
| No line at all | The log level hides it, or the request did not go through the package | Check Layer 0, then which HTTP client sent the request |

<a id="layer-3--was-the-request-actually-mutated"></a>

#### Layer 3: Was the request actually mutated?

A fetched token does not prove that the request carries it. Check the outgoing request itself: in the backend or gateway request log, or in a proxy capture of your API with the Approov domains excluded.

| What the request carries | Meaning | Action |
|---|---|---|
| `Approov-Token` with a token | The package added the token | Continue to Layer 4 |
| No `Approov-Token` header | Possible plain client, unregistered host, exclusion or stripped header | Check the hostname, route and intermediaries, then trace the sending client ([§12.5b](#125b-missing-token-on-requests-from-a-dependency-injected-android-client), [§12.5c](#125c-react-native-android-client-is-missing-its-interceptor-or-pinner), [§12.5d](#125d-react-native-ios-requests-use-an-unregistered-session)) |
| An empty header, or a status such as `NO_NETWORK` | The fetch failed and the mutator let the request go ahead | Go back to Layer 2 |
| A different token than the app fetched | The app sets its own `Approov-Token` value | Remove the app's own header |

React Native also has `getPinningDiagnostics()`, which shows whether the interceptor and pinner are active ([§7.1](package.md#71-android-okhttpclient-factory-health-check)).

<a id="layer-4--who-knows-if-the-token-is-valid"></a>

#### Layer 4: Who knows if the token is valid?

The SDK knows only whether it fetched a token. Only the backend, and the Approov cloud through the ARC, know whether the token is valid. Decode the ARC ([§12.1](#121-read-the-arc-from-the-token)) or check the token with `approov token -check <token>`. If the ARC does not decode, check that the CLI uses the same account as the app (`approov whoami`) and that the value was copied completely.

<a id="layer-5--backend--worker-token-validation"></a>

#### Layer 5: Backend or Worker token validation

| Cause | How to confirm |
|---|---|
| **Wrong key or secret** | Export the keys again with `approov secret -getBackendConfig <file>` and compare them with the verifier's |
| **Algorithm mismatch** | The verifier expects HS256 but the key is ES256 (or the reverse). Check with `approov keyset -list` |
| **Token for a different domain** | Each registered domain gets its own token. Compare the request host with the token's domain |
| **Token expired** | Compare the token's expiry with the verifier clock and the time the request was sent |
| **`alg: none` accepted** | The JWT library must reject `none` |

<a id="layer-6--backend-observability-without-logging-the-token"></a>

#### Layer 6: Backend observability without logging the token

Record a request ID, whether the header was present, and the verifier's decision. Use a small set of reason codes, such as missing token, invalid signature or expired. Treat a status value such as `NO_APPROOV_SERVICE` as diagnostic context and reject it on routes with enforcement. Record decoded ARC flags only after [verifying that Approov issued the token](#125m-backend-arc-decoding-only-decode-approov-issued-tokens). Keep raw tokens, keys and unrelated claims out of logs.
