# Failure Modes & Secure Strings

Covers §8–§9: mutator decisions per fetch status (`CLOSE_FAILURE` vs the recommended `ALWAYS_PROCEED`), `setUseApproovStatusIfNoToken`, surfacing the ARC to the app, and Secure Strings (setup, substitution, direct fetch, failure semantics).

---

## 8. Handle Failure Modes Gracefully

### 8.1 Mutator decisions per fetch status (3.7.x)

The service mutator decides, per token fetch status, whether a request to one of your Approov API domains fails in the app or goes out. The 3.7.x packages ship two named mutators. `DEFAULT` points to the release default: `CLOSE_FAILURE` in the per-library packages, `ALWAYS_PROCEED` in the universal packages (beta). **Approov recommends `ALWAYS_PROCEED` with combined message signing**: set it up as in [§6.6](package.md#66-recommended-token-and-signing-setup-always_proceed--combined-signing).

| Approov fetch status (API domain) | `CLOSE_FAILURE` (per-library default) | `ALWAYS_PROCEED` (recommended) |
|---|---|---|
| `SUCCESS` | Proceeds with token, available trace ID and configured substitutions. Signing depends on the installed signer | same |
| `UNKNOWN_URL` (host not added to Approov) | Proceeds untouched | same |
| `UNPROTECTED_URL` (secrets-only API) | Proceeds with secure strings only, no Approov headers | same |
| `NO_APPROOV_SERVICE` | Proceeds with an **empty** token header (or the status), no secure strings, trace header if available | same |
| `NO_NETWORK` / `POOR_NETWORK` / `MITM_DETECTED` | **Fails** in the app with a retryable network exception, unless `setUseApproovStatusIfNoToken(true)`, which lets it proceed with the status in the token header | Proceeds with an empty token header (or the status) |
| `REJECTED` and other failures | **Fails** in the app (`ApproovFetchStatusException` / rejection error) | Proceeds with an empty token header (or the status) |
| `BAD_URL` (not `https`, or unparseable) | Fails | Proceeds untouched |

**Signing is configured separately.** The named decisions alone do not install a signer. Use the package's [combined signing configuration](package.md#66-recommended-token-and-signing-setup-always_proceed--combined-signing) or verify the universal package defaults. With a signer installed, the package can also sign a request carrying an empty or status-valued token header. A valid message signature cannot make that header a passing token.

Under both mutators:

- A connection that fails the pinning check still fails.
- A token fetch never fails a request to a host that is not an Approov API domain.

> **Critical UX concern (`CLOSE_FAILURE`).** The network statuses throw back to the caller. If
> a startup flow (e.g. a splash-screen data fetch) does not catch it, the splash screen can
> freeze permanently. Always wrap startup protected calls in error handling that dismisses the
> splash and shows a user-friendly message. `ALWAYS_PROCEED` removes this class of failure, but
> keep the error handling: pinning failures and ordinary HTTP errors still reach the caller.

### 8.2 `setUseApproovStatusIfNoToken`: enable it

Without it, a request that proceeds after a failed token fetch carries an **empty** token header (only the prefix). With it, the header carries the status name, for example `Approov-Token: NO_NETWORK`. It matters most with `ALWAYS_PROCEED`, where every failure status proceeds. Like the mutator, it is reset by each successful `initialize`, so set it again afterwards.

- **All 3.7.x packages:** off by default, enable explicitly:

```kotlin
// Android
ApproovService.setUseApproovStatusIfNoToken(true)
```


```objc
// iOS
[ApproovService setUseApproovStatusIfNoToken:YES];
```

Treat the status as untrusted diagnostic context. A caller can send a status string directly. In observe mode, record the non-passing verdict. In enforcement, reject it just like a missing or empty token.

### Recovery in the app

Test each case on startup and during a normal user action. Dismiss the loading indicator, keep navigation usable and preserve the user's work where safe.

| What happens | What the user should see | What to verify |
| --- | --- | --- |
| Offline startup or temporary network failure | “You're offline. Check your connection and try again.” Offer Retry when the network returns. | Bound retries and use backoff. Restore connectivity and repeat the same operation. Check a fresh verdict. An offline request may never reach the API. |
| Pinning or TLS error | “We couldn't establish a secure connection.” Offer help and a retry after the network changes. | Keep TLS checks enabled. Never fall back to an unprotected client. |
| Approov rejects an otherwise authenticated request | “We couldn't verify this app. Update it or contact support.” Include a request ID for support. | Check the verifier's reason separately from user authentication. Do not log the user out, refresh credentials or loop on the same rejection. |
| User session expires | Follow the app's normal sign-in flow. | Refresh only for a confirmed authentication failure. Limit automatic refresh attempts and stop if the retry fails. |

Do not replay payments, orders or other writes automatically unless the operation is safe to repeat. In observe mode, a logged non-passing Approov verdict alone should not interrupt the user. Exercise blocking behavior in an authorized test environment.

### 8.3 Returning a custom JSON response with the rejection reason (ARC)

A package exception has no HTTP response. When a request reaches the verifier, the backend can return a custom error in blocking mode.

1. **Backend approach (preferred).** Return a stable application error code and request ID. Let the app distinguish an Approov rejection from an expired session. Keep detailed ARC data in restricted diagnostics and [verify its source first](troubleshooting.md#125m-backend-arc-decoding-only-decode-approov-issued-tokens).

2. **Mutator + custom error.** Override `handleInterceptorFetchTokenResult` to catch the exception and throw a typed error carrying the status string and any available ARC. This keeps the UX layer decoupled from Approov-specific types.
   > **Warning.** Do not call `getLastARC()` on a poor network. It can trigger a background attestation that returns a misleading ARC from a later, successful fetch.
3. **JWT `arc` claim.** The rejection reason is in the token's `arc` claim (Attestation Response Code). After verifying the signature, the backend can extract `arc` and surface a user-friendly message without exposing Approov internals.

---

## 9. Secure Strings (Optional)

Secure Strings lets the Approov cloud deliver secret values (API keys, bearer tokens) **only to verified app instances at runtime**. The value is never embedded in the binary. It is stored server-side and released only after a successful attestation. A rooted, hooked, or repackaged app receives nothing.

**When to use it:** any static API key you would otherwise bake into the binary or a config file. The package substitutes the real value into the request transparently: the app code only ever sees the key *name*.

### 9.1 Account setup (admin, once)

Enable Secure Strings if needed. Use a new test key name. The example uses a literal dummy value. Single quotes preserve the dollar sign in Bash and Zsh. Keep real secrets out of history, logs, chat and source control.

```bash
approov secstrings -setEnabled
approov secstrings -addKey my-api-key -predefinedValue '4$#=ExampleOnly'
approov secstrings -get
```

The CLI requests confirmation and changes affect live apps immediately. Keep the key available through the substitution test.

**Optional cleanup after testing.** Only remove a disposable test key once its consumers no longer need it. An admin can then run `approov secstrings -removeKey my-api-key`. Do not disable the feature for other apps.

### 9.2 Automatic header substitution (recommended)

Register the header name after each successful initialization and before the first request. The interceptor looks up the header value as a key in the secure-strings store and replaces it with the resolved secret before the request leaves the device.

```javascript
// React Native
ApproovService.addSubstitutionHeader('Api-Key', '');
ApproovService.addSubstitutionHeader('Authorization', 'Bearer '); // for "Bearer <key>"
ApproovService.addSubstitutionQueryParam('apikey');               // query params too
```


```swift
// iOS: NSURLSession
ApproovService.addSubstitutionHeader("Api-Key", requiredPrefix: "")
```

The app sends the *key name* as the header value (e.g. `'Api-Key': 'my-api-key'`); the interceptor resolves it against the store and substitutes the real secret.

### 9.3 Direct fetch (for request body / non-header use)

```javascript
// React Native: never cache the result
const secret = await ApproovService.fetchSecureString('my-api-key', null);
if (secret === null) { /* key name not configured: do not proceed */ }
```


```swift
// iOS
var error: NSError?
let secret = ApproovService.fetchSecureString("my-api-key", newDef: nil, error: &error)
guard error == nil, let secret = secret else { return }
```

### 9.4 Failure behavior

What a package does when a secure string fetch fails depends on the package and its version. Do not answer from this kit. Check the package that the app uses:

1. Read the "Secure strings" section of the package's `ADVANCED.md` at the tag of the version that the app uses ([where to find it](package.md#61a-finding-a-packages-own-documentation)).
2. Read the `CHANGELOG.md` entries after that version, in case the behavior changed.
3. To confirm, read the code in the package source, at the same tag, that replaces the placeholder in headers and query parameters.

In the 3.7.x packages a failed fetch does not fail the request. The status name replaces the placeholder, so the upstream API must reject that value. The key name can also reach the upstream API, so treat key names as non-sensitive.

### 9.5 Per-app-instance strings (`newDef`)

Passing a non-null `newDef` to `fetchSecureString` associates a per-device secret with this install. Subsequent calls from the same device return the per-instance value rather than the global one; pass an empty string to delete the entry. This supports per-user session tokens or per-device activation codes stored securely server-side.

> **Note.** `precheck()` requires Secure Strings to be **enabled** on the account (no keys
> need be configured). If `precheck()` fails unexpectedly, verify with
> `approov secstrings -get`.
