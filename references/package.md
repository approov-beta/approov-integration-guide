# Install, Initialize & Verify the Package

Covers §6–§7: choosing the package and its 3.7.x version, upgrading from 3.5.x, config string provenance, initialization order (incl. the Android DI race), device/session ID logging, the recommended `ALWAYS_PROCEED` + combined-signing setup, and verifying pinning + token injection are actually active.

---

## 6. Install & Initialize the Package

### 6.1 Identify your package

| Platform | Package (install coordinate) | Repo (`github.com/approov/…`) | Latest release (checked 2026-12-15) | Where to check version |
|---|---|---|---|---|
| React Native (Android + iOS) | `@approov/approov-service-react-native` | `approov-service-react-native` | **3.7.0** | npm / `package.json` |
| Flutter: HttpClient | `approov_service_flutter_httpclient` | `approov-service-flutter-httpclient` | **3.7.0** | pub.dev / `pubspec.lock` |
| Flutter: Dio + HTTP/2 | `approov_service_flutter_dio_http2` | `approov-service-flutter-dio-http2` | **3.7.0** | pub.dev / `pubspec.lock` |
| .NET MAUI | `approov-service-net-httpclient` | `approov-service-net-httpclient` | 3.5.5 | NuGet / `.csproj` |
| Unity | `approov-service-unity` | `approov-service-unity` | 1.0 | package manifest |
| Android: OkHttp | `io.approov:service.okhttp` | `approov-service-okhttp` | **3.7.2** | Maven Central / `build.gradle` |
| Android: Retrofit | `io.approov:service.retrofit` | `approov-service-retrofit` | **3.7.1** | Maven Central / `build.gradle` |
| Android: Volley | `io.approov:service.volley` | `approov-service-volley` | **3.7.0** | Maven Central / `build.gradle` |
| Android: HttpsURLConnection | `io.approov:service.httpsurlconn` | `approov-service-httpsurlconn` | **3.7.0** | Maven Central / `build.gradle` |
| Android: gRPC | `io.approov:service.grpc` | `approov-service-android-java-grpc` | **3.7.0** | Maven Central / `build.gradle` |
| Android: WebView | `approov-service-android-webview` | `approov-service-android-webview` | 1.2 | `build.gradle` |
| iOS: URLSession (Swift) | SwiftPM `approov-service-urlsession`, pod `ApproovURLSession` | `approov-service-urlsession` | **3.7.1** | `Package.resolved` / Podfile.lock |
| iOS: URLSession (Objective-C) | SwiftPM / pod `approov-service-nsurlsession` | `approov-service-nsurlsession` | **3.7.0** | `Package.resolved` / Podfile.lock |
| iOS: Alamofire | SwiftPM `approov-service-alamofire`, pod `ApproovSession` | `approov-service-alamofire` | **3.7.0** | `Package.resolved` / Podfile.lock |
| iOS: AsyncHTTPClient | SwiftPM | `approov-service-ios-swift-asynchttpclient` | **3.7.0** | `Package.resolved` |
| iOS: gRPC | SwiftPM | `approov-service-ios-swift-grpc` | **3.7.0** | `Package.resolved` |
| iOS: WebView | SwiftPM / CocoaPods | `approov-service-ios-webview` | 0.5.2 | `Package.resolved` / Podfile.lock |

Versions in bold are in the 3.7 line. The other packages have no 3.7 release yet, so the 3.7 guidance in this kit (for example [§6.6](#66-recommended-token-and-signing-setup-always_proceed--combined-signing)) does not apply to them. Check their own `README.md`.

Every 3.7.x package depends on the **Approov SDK 3.7.0** (Android `io.approov:approov-android-sdk:3.7.0`, iOS pod/SwiftPM `approov-ios-sdk` tag `3.7.0`). Release versions move. Check the current version in the package's `CHANGELOG.md` ([§6.1a](#61a-finding-a-packages-own-documentation)), not in the column above.

> **Universal packages (beta).** `io.approov:service.android`, `approov-service-ios` and
> `@approov/approov-react-native` (one package per platform for every networking stack) are
> 3.7.2-beta.1 pre-releases. Their repositories are under `github.com/approov-beta`. The Android
> package is on Maven Central and the React Native package is on npm. iOS uses SwiftPM or CocoaPods
> from the GitHub repository.
> They already ship the recommended defaults of [§6.6](#66-recommended-token-and-signing-setup-always_proceed--combined-signing).
> Use them when no per-library package above fits your network stack, and contact Approov first
> ([§6.1c](#61c-no-package-for-your-network-stack)).

Confirm: which package(s) you use per platform; that the **same config string** is used by every package in the app; the exact version in `package.json` / `build.gradle` / `Package.swift` / Podfile; and that no package is initialized more than once.

#### Check compatibility before installation

For a first installation, compare the working app's deployment target, toolchain and resolved HTTP libraries with the [selected release's requirements](#61a-finding-a-packages-own-documentation). If they conflict, identify the smallest compatible change and rebuild the baseline before adding Approov.

For [Android OkHttp 3.7.2](https://github.com/approov/approov-service-okhttp/blob/3.7.2/README.md#adding-the-dependency), check the following before editing dependencies.

- Check `minSdk` (API 23 or later). Apps compiling Kotlin need Kotlin 2.1 or later. Read the app's Kotlin plugin version from its build files or version catalog. The Kotlin line in `./gradlew --version` reports Gradle's embedded Kotlin and can differ from the app's compiler.
- Check [Android Gradle Plugin compatibility with Kotlin](https://developer.android.com/build/kotlin-support) and [Gradle compatibility with the JDK](https://docs.gradle.org/current/userguide/compatibility.html).
- Inspect the version catalog, dependency constraints and resolved OkHttp modules. The package brings OkHttp 5.3.2. It also supports 4.12.x, but declaring 4.12.0 alone does not keep Gradle from selecting 5.3.2. Keep OkHttp modules aligned.
- Run these commands before and after installation. Substitute the app module and variant. Compare the selected versions and rebuild. If you see incompatible Kotlin metadata, check the compiler and Android Gradle Plugin against the resolved libraries before debugging SDK initialization.

```bash
./gradlew --version
./gradlew :app:dependencies --configuration debugRuntimeClasspath
./gradlew :app:assembleDebug
```

### 6.1a Finding a package's own documentation

Every package is a public GitHub repository named after the package, under the `approov`
organisation (universal beta packages: `approov-beta`):

```
https://github.com/approov/<package-repo-name>
```

e.g. `https://github.com/approov/approov-service-okhttp`,
`https://github.com/approov/approov-service-flutter-httpclient`. Each repo has these files at its
root. Read them at the tag of the version that the app uses.

| File | Use it for |
|---|---|
| `README.md` | install, setup, supported versions, platform minimums, upgrade notes |
| `ADVANCED.md` | behavior in depth: default decisions, service mutators, message signing, secure strings, diagnostics |
| `REFERENCE.md` | **the API**: every public method and option, with its contract and failure behavior |
| `CHANGELOG.md` | **behavior changes by version**: the file that settles "is this a bug or my code?" |

This kit does not repeat the package API. For a method name, signature or option, read that
package's `REFERENCE.md`.

**Always check `CHANGELOG.md` against the customer's exact version before describing what their build
does.** Packages do not change behavior in lockstep, and this guide documents current intended
behavior, not every shipped release. A symptom that contradicts this guide is more often an older
release than a customer mistake.

Two commands that pin down the version when the customer is unsure: the manifest column above, and
`approov whoami` for the account/CLI side. There is no way to read the package version from
account-side data, so if the customer cannot tell you, ask for the manifest file itself.

### 6.1b Upgrading from 3.5.x to 3.7.x

Read the "Upgrading from 3.5.x" section of the target package's `README.md`, and its `CHANGELOG.md`, first. The points below are the changes that most often surprise integrators.

- **iOS: register the new build.** The 3.7.x packages bring Approov SDK 3.7.0, and any SDK change needs a fresh iOS registration, even with `-unversioned` ([troubleshooting §12.5h](troubleshooting.md#125h-registration-invalidated-by-sdk-upgrade-or-testflight-ios-vs-android)). Android registration by signing certificate is not affected.
- **Choose the token decisions explicitly.** The per-library 3.7.x packages add the named mutators `CLOSE_FAILURE` (their default, the 3.5.x decisions) and `ALWAYS_PROCEED`. Approov now recommends `ALWAYS_PROCEED` with combined message signing ([§6.6](#66-recommended-token-and-signing-setup-always_proceed--combined-signing)).
- **Initialize first, then configure.** Every successful `initialize`, also a repeat with the same config, resets the runtime configuration to its defaults. The reset covers:
  - the service mutator, and so message signing
  - `setUseApproovStatusIfNoToken`, the token and trace header names, and the binding header
  - substitution headers, substitution query parameters and exclusions
  - on Android, the `OkHttpClient` builders

  If the app configures before `initialize`, or initializes again later, it loses these settings with no error. The package keeps the logging level.
- **Removed APIs.** `prefetch()`, `setProceedOnNetworkFail(...)`, `setApproovInterceptorExtensions(...)` and the failure-cache setters (`setFailureCacheTtlMs`, `setFailureCacheTTL`) are gone. Use `setServiceMutator(...)` instead.
- **Secure strings no longer fail the request.** A failed secure string fetch now writes the status name in place of the placeholder (for example `X-Api-Key: REJECTED`) and the request goes ahead ([§9.4](failure-and-secure-strings.md#94-failure-behavior)). A backend that checks the value must expect this.
- **Android message-signing imports moved** to a per-package namespace, for example `io.approov.util.sig.*` → `io.approov.util.okhttp.sig.*`.
- **Android OkHttp.** okhttp and retrofit 3.7.x bring OkHttp 5.3.2 (apps that compile Kotlin need Kotlin 2.1+). An app that stays on OkHttp 4.12+ still works. Keep all OkHttp artifacts on one version.
- **Logging.** Native and Flutter packages use `setLoggingLevel(...)`, with the default `INFO`. React Native keeps `setLogLevel(...)`.

### 6.1c No package for your network stack

Do not integrate the Approov SDK directly. A direct integration must do all the work that a package does for you:

- add the token and the signatures to each request
- check the TLS connection against the Approov pins
- apply new pins when the configuration changes

A mistake in any of these leaves the API unprotected, with no error.

If no per-library package in the [table above](#61-identify-your-package) fits your network stack, use the universal package for your platform. It is in the beta channel:

| Platform | Universal package | Network stacks |
|---|---|---|
| Android | [`io.approov:service.android`](https://github.com/approov-beta/approov-service-android) | OkHttp (also Retrofit and Ktor on OkHttp), `HttpsURLConnection`, Volley, gRPC, Cronet |
| iOS | [`approov-service-ios`](https://github.com/approov-beta/approov-service-ios) | every `URLSession`, including clients built on it such as Alamofire and AFNetworking |
| React Native | [`@approov/approov-react-native`](https://github.com/approov-beta/approov-react-native) | React Native 0.82 or later, New Architecture only |

Contact Approov support at `support@approov.io` first, with the platform, the network stack and your account ID. We confirm that the package covers your stack, and we help you with the beta release. Do not use a beta package in a production app before you speak to Approov.

### 6.2 Config string provenance

- Use the exact string from the onboarding email or `approov sdk -getConfigString`.
- **Bundle it in the app** rather than fetching it remotely. A remote fetch adds a startup failure mode: if it fails, the app may start in bypass mode, with no Approov protection.
- **Treat bypass mode as a setup failure.** The package examples catch a rejected config and call `initialize` with `""`, which starts bypass mode. Requests then go out with no Approov token, and the backend stays the enforcement point. Keep that fallback and its log line. After initialization, check the package's protection check (`isApproovProtectionEnabled()` in most 3.7.x packages). The package's `REFERENCE.md` gives the name. Correct a malformed bundled value and rebuild.

> **Verify.** Is the config string hardcoded or fetched at runtime? If fetched, is a
> cached last-known-good value used as a fallback? Does the app log a start in bypass mode,
> and does the backend reject requests with no valid token?

### 6.3 Initialize before any protected request

- **React Native:** `await ApproovService.initialize("<config>")` (or await the `approovReady` state from `useApproov()`) **must** complete before any `fetch()`/`axios` call to a protected endpoint.
- **Android:** `ApproovService.initialize(context, "<config>")` must complete before any `ApproovService.getOkHttpClient()` or any Retrofit/OkHttp request using the protected client.
- **iOS:** `[ApproovService initialize:config comment:nil error:&err]` (ObjC) or `try ApproovService.initialize(config: config)` (Swift URLSession 3.7.1) must succeed before the first URL-session request.

**Wire the real call path.** With OkHttp use the package client as shown below. For [Swift URLSession 3.7.1](https://github.com/approov/approov-service-urlsession/blob/3.7.1/README.md), use `ApproovURLSession(configuration: .default)` or the appropriate configuration in place of the original session. For React Native, verify interception on the actual request after other SDKs finish initializing. For every stack, follow the selected package's quickstart and check startup, retries, redirects and background clients.

**Initialization failure modes:**

| Cause | Symptom | Fix |
|---|---|---|
| Malformed / truncated config string | Initialization throws, rejects a promise or returns an error | Correct the bundled config and rebuild. Until then, the package example runs in bypass mode |
| Config conflict: another package already initialized with a different config | Exception on the second call | Use the same config throughout; a successful repeat initialization can reset runtime settings, including signing |
| `fetch`/request issued before awaiting `initialize` | Requests proceed without a token | Strictly gate network activity behind initialization state |
| Remote config fetch failed → `""` passed to `initialize` | The app runs in bypass mode, and requests carry no Approov token | Bundle the config string in the app binary |

### 6.4 Dependency injection / singleton order (Android)

A Hilt provider that returns a plain client while initialization is pending can cache it for the app's lifetime. Instead, inject a single owner of the protected client. Make the real request await it. Keep network initialization off the UI thread and let failures reach the caller.

Example for [OkHttp 3.7.2](https://github.com/approov/approov-service-okhttp/blob/3.7.2/REFERENCE.md). Supply the app's existing builder settings, including authentication and timeouts. Review interceptors for token logging and changes to signed content.

```kotlin
@Singleton
class ProtectedClient @Inject constructor(
    @ApplicationContext private val context: Context,
    private val config: AppConfig
) {
    private val client by lazy(LazyThreadSafetyMode.SYNCHRONIZED) {
        val account = config.approovConfigString
        require(account.isNotBlank()) { "Missing Approov configuration" }
        ApproovService.initialize(context, account)
        ApproovService.setServiceMutator(
            ApproovDefaultMessageSigning.combined(ApproovServiceMutator.ALWAYS_PROCEED)
        )
        ApproovService.setUseApproovStatusIfNoToken(true)
        // Use the app's existing builder factory here if it has one.
        // ApproovService.setOkHttpClientBuilder(existingBuilder())
        ApproovService.getOkHttpClient()
    }

    suspend fun get(): OkHttpClient = withContext(Dispatchers.IO) { client }
}
```

In the startup coroutine, obtain `protectedClient.get()` before issuing the request. On failure, dismiss the loading UI and show an error. Retry only after addressing the cause. A failed lazy initialization leaves no cached client. Do not call `initialize` again in `Application.onCreate` or fall back to a plain client. Check for [slow first-run key generation](troubleshooting.md#125g-android-app-hangs-during-initialization) on cold start.

### 6.5 Verify initialization: device ID + session ID

Add diagnostics to the existing setup function **after** initialization and configuration. Do not add a second initializer for logging. For example, in the Android setup above, obtain `ApproovService.getDeviceID()` and correlate it with a per-launch session ID in restricted debug logs. Use the equivalent call from the selected package. Prefer request IDs in shared reports. A device ID confirms SDK access only. It cannot establish a passing attestation, pinning or token delivery.

Use a fresh session ID for each launch. Follow the app's privacy and retention rules for device identifiers. Do not log the raw token or credentials.

### 6.6 Recommended token and signing setup: `ALWAYS_PROCEED` + combined signing

**Recommendation (3.7.x).** Install the `ALWAYS_PROCEED` decisions together with **combined message signing** (install + account signatures).

- **`ALWAYS_PROCEED`** never fails a request in the app because of its token fetch. On `NO_NETWORK`, `POOR_NETWORK`, `MITM_DETECTED`, `REJECTED` and the other failure statuses, the app still sends the request to your API domain. The request has an **empty** `Approov-Token` header and no secure strings. Trace header availability depends on the package and status. With `setUseApproovStatusIfNoToken(true)`, the token header holds the status name. Handle transport errors and backend rejections in the app. A connection that fails the pinning check still fails.
- **Combined signing** adds two RFC 9421 signatures to every request that carries the token header. They are members of one `Signature` / `Signature-Input` pair:
  - `install`: `ecdsa-p256-sha256`, with a per-install key in the Keystore or Secure Enclave.
  - `account`: `hmac-sha256`, with a per-device key that comes from your account message-signing key.

  Verify the signed method, URL, token header and applicable body digest on the backend. A token check alone cannot establish that the signed request is intact. If the package cannot make one signature, the request goes ahead with the other signature, or unsigned. The package logs this once per process.

> **`ALWAYS_PROCEED` moves enforcement to the backend.** It is safe only when the backend
> rejects a missing, empty or status-valued `Approov-Token` on every protected route. The
> backend must also check the signatures that you set it up to check ([§10](backend-and-config.md#10-backend-token-enforcement)).
> Prove that with the negative tests in §10 **before** you ship it.

**Per package** (call it after `initialize` succeeds):

| Package | Code |
|---|---|
| Android okhttp, retrofit, volley, httpsurlconn, grpc (Kotlin) | `ApproovService.setServiceMutator(ApproovDefaultMessageSigning.combined(ApproovServiceMutator.ALWAYS_PROCEED))` |
| iOS urlsession, alamofire, asynchttpclient, grpc, nsurlsession (Swift) | `ApproovService.setServiceMutator(ApproovDefaultMessageSigning.combined(decisions: .ALWAYS_PROCEED))` |
| iOS nsurlsession (Objective-C) | `[ApproovService setServiceMutator:[ApproovDefaultMessageSigning combinedWithDecisions:ApproovAlwaysProceedMutator.shared]];` |
| Flutter httpclient, dio-http2 | `ApproovService.setServiceMutator(ApproovDefaultMessageSigning.combined(ApproovServiceMutator.ALWAYS_PROCEED));` |
| React Native (`@approov/approov-service-react-native`) | `await ApproovService.setServiceMutatorType(ApproovService.MutatorPreset.ALWAYS_PROCEED, { signature: 'both' });` |
| Universal packages (beta) | nothing: `ALWAYS_PROCEED` and combined signing are their defaults |

**Install it again after every successful `initialize`.** In the per-library packages the signer *is* the service mutator. Each successful `initialize`, also a repeat with the same config, puts back the default mutator ([§6.1b](#61b-upgrading-from-35x-to-37x)). This removes the signer and the `ALWAYS_PROCEED` decisions with no error. Keep all configuration calls (mutator, `setUseApproovStatusIfNoToken`, substitution headers) together in one function that runs after each `initialize`. Installing a different mutator, or `setServiceMutator(null)`, removes it too. In React Native with `ApproovProvider`, re-apply it in `onInitialized` or in an effect keyed on `approovInitCount`. Do not use `onInit`, which runs before `initialize`.

For React Native, await the configuration promise before marking the protected client ready. If using an effect, gate callers on configuration completion for the current initialization count. A ready flag for initialization alone can race the first request.

**Custom decisions.** To sign under decisions of your own, pass your mutator to `combined(...)` instead of installing it directly. On Android, if you do not pass a custom mutator through `combined`, it must return `true` from `supportsProtectionRefresh()`. If not, a request that doze holds goes out with a stale token and signature (see "Message signing" in the package's `ADVANCED.md`).

**Account prerequisites.** Check existing settings with the account owner. Reuse an existing message-signing key. The `change` command rotates an existing key and can disrupt other verifiers. The admin should only run it for initial creation or a planned rotation. Keep key output in the backend secret store.

```bash
approov policy -setInstallPubKey on          # tokens carry the install public key (ipk claim); needed to verify the install signature
approov secret -messageSigningKey change     # creates (or rotates) the account message-signing key; tokens then carry its key ID (mskid)
approov secret -messageSigningKey get-base64 # read it out for the backend
```

Without the install public key, the backend cannot verify the `install` signature. Without an account message-signing key, the app sends only the `install` signature. Backend verification is in [§10.1](backend-and-config.md#101-check-message-signatures).

> **Do not write a default port in request URLs.** The signed `@target-uri` is the URL as
> the networking stack sends it. OkHttp and Dart drop `:443`. iOS `URLSession` keeps an
> explicit `:443`, and a verifier that rebuilds the URL without it then fails. Write
> `https://api.example.com/v1`, never `https://api.example.com:443/v1`.

---

## 7. Verify Protection Is Active (Pinning & Token Injection)

A correctly wired package applies the account’s pinning configuration automatically. Check the active client and the account separately.

<a id="71-android--okhttpclient-factory-health-check"></a>

<a id="71-android-okhttpclient-factory-health-check"></a>

### 7.1 React Native on Android: OkHttpClient factory health check

> **Known issue: factory replacement.** An analytics/observability SDK (Datadog, New
> Relic, Firebase Performance) that initializes after Approov may overwrite the shared
> React Native `OkHttpClientFactory`, stripping the Approov interceptor and pinner from the
> active client with no error.

```javascript
// React Native: check and heal
const diag = await ApproovService.getPinningDiagnostics();
if (Platform.OS === 'android' && (!diag.isInterceptorPresent || !diag.isPinnerPresent)) {
  console.warn('[Approov] interceptor/pinner missing: healing OkHttpClient');
  await ApproovService.updateClientFactory(true);
}
```

Run `getPinningDiagnostics()` **twice**: once immediately after initialization (before the first request) and once after the first protected request.

`getPinningDiagnostics()` and `updateClientFactory()` exist only in the React Native package. In a native Android package, the app sends protected requests through the client that the package gives it, for example `ApproovService.getOkHttpClient()`. Check token injection on the outgoing request ([§7.3](#73-on-device-log-verification-both-platforms)) and verify pinning separately ([§7.4](#74-account-side-pinning-verification)).

<a id="72-ios--session-registration-and-pinning"></a>
<a id="72-ios-session-registration-and-pinning"></a>

### 7.2 React Native on iOS: session registration and pinning

In the React Native package, pinning on iOS operates through `NSURLSession` delegate swizzling. A session created before Approov initialization, or whose delegate class is not in the interception policy, may bypass pinning silently.

```javascript
// React Native: capture diagnostics after the first protected request
const diag = await ApproovService.getPinningDiagnostics();
// Inspect: sessionsWithoutPinning, unpinnedSessions, missedSessions
```

**Key iOS log lines** (Console.app, or Datadog/Sentry breadcrumbs):

| Log line | Meaning |
|---|---|
| `Registered session ...` | Session was intercepted by Approov |
| `task mutation [...]` | Request was mutated (token injected) |
| `SKIPPING session creation ... (not in interception policy)` | Delegate class not allowlisted: pinning bypassed |
| `skipping dataTaskWithRequest for unregistered session` | Session creation missed: no pinning |
| `IMP CONFLICT` | Another SDK overwrote Approov's swizzled methods |
| `PINNING BLOCKED connection ...` | Pinning actively rejected the server certificate |
| `forwarding without pin verification` | Request forwarded but pin verification did not complete |

> **Verify.** Any `IMP CONFLICT`, `SKIPPING`, or `sessionsWithoutPinning > 0` signals mean
> another SDK is conflicting with the swizzle chain. See
> [§12.5d](troubleshooting.md#125d-ios-swizzle-conflict--session-not-registered) for fixes.

### 7.3 On-device log verification (both platforms)

Confirm the **loggable token** appears after the first protected request. The loggable token is a safe, privacy-preserving representation of the Approov token that can be logged without exposing the real signed JWT.

```bash
# Android
adb logcat | grep -i approov
```

Look for: `ApproovProvider: starting` · `initialized on deviceID` · `token for <url>` (at `DEBUG`) · and (potential issues) `MITM_DETECTED` / `NO_NETWORK`.

```bash
# iOS
xcrun simctl spawn booted log stream --predicate 'subsystem contains "Approov"'
```

Look for: `task mutation [200 GET https://...]` (request mutated with token) · `PINNING BLOCKED` (pinning working: expected on a MITM).

> **Verify.** Can you see token-injection logs (`token for` / `task mutation`) for a
> request to a protected endpoint? If missing, check the log level, hostname and actual client first.

### 7.4 Account-side pinning verification

**Check the pinning state of each domain:**

```bash
approov api -check     # TLS connection test + pin match for all registered domains
approov api -list      # lists all domains with their type, algorithm, and pinning indicator
```

Check the explicit pins and account fallback together. Monitoring status alone does not identify the effective trust policy.

```bash
approov pin -api <incoming-hostname> -list
approov pin -getManagedTrustRoots
approov device -list
```

| Domain pins | Account MTR | Expected checks without device overrides |
| --- | --- | --- |
| Explicit pins | Either | The chain must match an explicit pin. Investigate `no pin match` before proceeding. |
| None or `unpinned` | On | Managed Trust Roots still apply, even after `-pinType none`. |
| None or `unpinned` | Off | Only ordinary platform trust remains unless the app adds other checks. Restore the intended protection before live use. |

Check for [device overrides](dev-mode.md#55-add-a-proxy-charles--proxyman--mitmproxy). Wait for fresh configuration. Account checks describe the intended policy. To verify the active client, use package diagnostics or a controlled negative test with a test-only certificate chain trusted by the OS but outside the configured pins or MTR. Keep the Approov service domains direct. Confirm a pinning rejection, then restore the normal connection and verify success. If only token injection is observable, report pinning as pending. [Approov dynamic pinning](https://docs.approov.io/security-configuration/dynamic-pinning/)

> **Key rule.** Explicit pins **override** MTR for that domain. A certificate rotation breaks the connection if no public key in the new chain matches an explicit pin. Coordinate replacement pins before rotating keys.

---
