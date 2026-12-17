# Setup: prerequisites, account, signing certificates

Covers §2–§4: prerequisites, account creation, SDK config string, signing key + API registration, account policy, and app signing-certificate registration (incl. CI automation tokens).

---

## 2. Prerequisites

- An Approov trial or paid account and the onboarding email (see [§3.1](#31-create-an-approov-account)).
- The **Approov CLI**, downloaded and activated for your platform.
- Ability to modify the **app** (add the dependency, call `initialize`).
- Ability to modify the **backend / gateway** so it can verify the `Approov-Token` header.
- Standard platform toolchains: Android Studio / Gradle (Android), Xcode (iOS), Node + the React Native toolchain (if/when migrating to RN).

---

## 3. Account Setup

### 3.1 Create an Approov account

1. Sign up at **https://approov.io/signup**. Include a recognizable project name.
2. An automated email arrives with a CLI download link and an activation command.
3. Download the CLI and run the activation command promptly. Onboarding codes normally expire after one day.
4. Set a password and save the **recovery PIN** securely when `approov init` prints it. The PIN is not emailed. Keep credentials and the onboarding email private. For expired codes or missing credentials, see [account recovery](troubleshooting.md#account-recovery).
5. Run `approov whoami` and confirm the intended account and role. An admin can add collaborators with `approov users -add <email>`. Give the agent [separate development access](agent-cli-access.md) only on a POC or development account.

### Monitoring and ownership

Agree who manages the verifier, restores account settings and responds to emergencies. Keep the emergency contact current. Ask the administrator to confirm the [email settings for the environment](monitoring.md) before testing.

- On a **dedicated POC account**, [disable monitoring email](monitoring.md#poc-email-off), including the signup recipient. Record confirmation that no monitoring emails are configured. Keep metrics and backend observation on.
- On a **separate production account**, [enable and test delivery](monitoring.md#production-email-on) before release. Leave production commands to the account owner.

### 3.2 Get the SDK config string

The package needs the SDK config to initialize. The short config identifies the account and can be bundled in the app. Keep management tokens and backend verification secrets out of the app. If using a full config, export it **after** setting up the API and its intended pins.

| Variant | Command | When to use |
|---|---|---|
| Short config (default) | `approov sdk -getConfigString` | Most apps; embedded as a constant |
| Full config (with pins) | `approov sdk -getConfig <file.txt>` | When the app must have its pins from the first run, with no network call for them |

> **Enumerating the Approov cloud domains** (for firewall rules or proxy SSL-bypass lists)
> is a separate command: `approov sdk -accessedURLs`. It lists the URLs the SDK may access
> and includes an example `curl` reachability check. The list covers only Approov's own
> service URLs. It does not include your API domains.

> **Tip.** Bundle the config string in the app binary. Remote provisioning (Firebase
> Remote Config, etc.) adds an unnecessary startup failure mode, and the config changes very
> rarely.

### 3.3 Generate a signing key and register the API

```bash
# Check the target account, hostname and any existing key before making changes.
approov whoami
approov api -list
approov keyset -list
```

Use the incoming hostname only, without the scheme, path or port. If the host already exists, compare its key ID, algorithm, pins and other settings with the verifier. Reuse matching settings. Stop before replacing an existing configuration. A gateway path filter does not limit which requests the app protects on this host.

For a **new** hostname, agree on a compatible key with the verifier owner. Reuse an appropriate existing key or create one.

```bash
# Create a key only if needed.
#   ES256: asymmetric; for API Shield / JWKS-based validation.
#   HS256: symmetric (shared secret); for a Worker / middleware that holds the secret.
approov keyset -kid <your-key-name> -add ES256

# Register the protected API endpoint with that key.
# ALWAYS pass -keySetKID. Omitting it silently falls back to the account secret (see warning below).
approov api -add api.example.com -keySetKID <your-key-name>

# Verify the registered APIs.
approov api -list

# Verify the TLS connection is reachable from your machine.
approov api -check
```

> **⚠️ Always register APIs with `-keySetKID`.** `approov api -add <domain>` **without**
> `-keySetKID` does not fail. It silently signs that domain's tokens with the **default
> account secret (HS256)**. This trips up many integrations, because the account secret is:
> (1) **shared across every domain**, so it gives no per-API key isolation and no clean
> per-domain rotation; and (2) **pass-only: it has no fail key** (`isFailKeyPresent: false`),
> so genuine Approov *failure* tokens can never be ARC-decoded (see
> [§12.5m](troubleshooting.md#125m-backend-arc-decoding-only-decode-approov-issued-tokens)).
> Create a keyset key first (`approov keyset -kid <name> -add ES256`) and pass its KID on
> **every** `api -add`. Note that `api -add` on an existing domain **replaces** its whole
> configuration, so re-supply all existing options when assigning the KID. If a domain is
> already on the account secret, contact Approov support for a staged migration rather than
> switching in one step. Related: [§12.5l](troubleshooting.md#125l-backend-rejects-valid-tokens--account-secret-vs-per-domain-keyset).

### 3.4 Export the key for backend / gateway validation

Have an admin export the configuration to a restricted location outside the checkout. If a deployment tool requires a local copy, follow its [specific instructions](backend-and-config.md#cloudflare-worker-poc) in a private workspace. Refresh it after changing a domain or key. Keep the entire file private, including its ARC secret, mappings and any symmetric keys.

```bash
approov secret -getBackendConfig backend.json
```

Use the domain mapping to check the expected key ID and algorithm against the verifier configuration. Never publish the export as a JWKS endpoint.

- For a keyset domain, allow only the expected **pass** keys from `passJWKS` for authorization. For a legacy domain on the account secret, use its configured `defaultPassJWKS` material separately.
- Keep `failJWKS` separate. A fail key can share the same `kid` and algorithm as its pass key. A match confirms a genuine **failed** attestation for [ARC diagnostics](troubleshooting.md#125m-backend-arc-decoding-only-decode-approov-issued-tokens). It must never grant access.
- In a verifier that expects the full export, preserve the distinct key sets. In a generic gateway that accepts a JWKS for authorization, supply only the appropriate pass keys. Verify the expected host or audience, expiry and any required signatures too. See [Approov backend configuration](https://docs.approov.io/backend-integration/foundation/).

The account message-signing key is not in this file. Get it with `approov secret -messageSigningKey get-base64` if the backend checks the `account` signature ([§10.1](backend-and-config.md#101-check-message-signatures)).

> **Start in observe mode.** Keep user authentication active. Run [positive and negative tests](backend-and-config.md#test-the-verifier) in the agreed test environment. Production blocking also requires [the full enforcement checks](production-and-reference.md#enable-blocking) and explicit customer approval.

### 3.5 Check account policy

```bash
approov policy -get
```

Save the complete policy before testing. Emulators, debuggers and unregistered builds can fail under the default policy. Start with a registered physical device when possible. For development exceptions and proxy testing, [choose the appropriate setup](dev-mode.md#5-developer-mode) and plan restoration first.

---

## 4. Register App Signing Certificates

Check the build testers actually install. Record the app ID, distribution channel, signer and embedded SDK version. Verify registration before the first normal-policy attestation. An override can let a POC proceed while registration is pending. A passing override cannot prove the build is registered.

| Distribution | What to register |
| --- | --- |
| Google Play | Public app signing certificate from Play Console. The upload key can differ. |
| Direct Android or UAT | Check the delivered APK after any re-signing. For a narrow pilot, register that exact SDK-enabled APK with `approov registration -add app.apk` instead of trusting a shared signer. |
| App Store or TestFlight | The matching IPA built **after** integrating Approov. Check each channel separately. |
| Physical iOS development device | The development signing certificate if its scope is acceptable, or register the specific SDK-enabled IPA. |

Check `approov appsigncert -list` for certificate registrations and `approov registration -list` for individual artifacts. `-autoReg` extends registration to apps signed by that certificate. It does not guarantee a passing attestation. The `-dev` option changes attestation behavior separately. [App registration requirements](https://docs.approov.io/security-configuration/managing-registrations/app/)

### Android: Google Play signing certificate

Google Play re-signs apps after upload, so the certificate used in production is **Google's**, not your upload key. Register the Google-managed certificate:

```bash
# Download from the Play Console:
#   Release → Setup → App signing → "App signing key certificate" (.der)
approov appsigncert -add <google-play-cert.der> -autoReg
```

The `-autoReg` flag covers future versions with that signer. Check that its scope is appropriate for every app sharing the certificate.

> **Before a Play release.** Register the app signing key certificate, not the upload key. Keep
> Play "Automatic protection" off for this integration: it changes the app after upload, and
> attestation then fails for Play users. After a registration change, restart the app, because
> the SDK checks the app registration only when the app starts. Then check a fresh attestation
> on the delivered build. See
> [From POC to production, P2](production-path.md#p2-register-release-builds-android-and-google-play).

> **Note: debug builds.** Debug builds use a separate keystore. Register it separately
> if you want debug builds to attest, and keep it out of production accounts.

### iOS: App Store / TestFlight

Use the matching IPA from the build pipeline. Apple re-signs distributed builds. Do not auto-register a shared Apple signing certificate. Use an unversioned registration when later app versions with the same embedded SDK should also be recognized.

```bash
approov registration -add ./build/app.ipa -unversioned
approov registration -list
```

For an exact build or per-version revocation, omit `-unversioned` and register each release. Any Approov SDK change requires a fresh IPA registration, even for an [unversioned registration](troubleshooting.md#125h-app-registration-fails-after-an-sdk-upgrade-or-on-testflight).

> **Certificate-based registrations.** When rotating a registered signing certificate,
> register the new signer before distributing builds that depend on it.

> **Embedded watchOS apps and app extensions.** An `.ipa` can contain more than one
> executable that embeds the Approov SDK: the main app, an embedded **watchOS app**, and
> **app extensions** (share/Siri/widget/notification), plus the watch app's own extensions.
> Each has its own identity and must be registered. Registering the main app alone does
> **not** cover them:
> - **App Store / TestFlight:** register each embedded binary. Use `-appex` for app
>   extensions and `-watchOS` for an embedded watch app with `approov registration -add`,
>   and verify with `approov registration -list`. Automate it in CI.
> - **Development / Enterprise / ad-hoc:** a single `approov appsigncert -add <cert> -autoReg`
>   covers **every** binary signed by that certificate (main app, watch app, all extensions),
>   and does not count toward the registration limit. (Not usable for App Store / TestFlight, because
>   Apple re-signs those.)
>
> Watch for: the main app attests fine but a widget, share extension, or the watch app
> reports `app-not-registered`: that embedded binary was never registered.

> **One build, one account.** Configure a production build to use **only** your production
> Approov account. If a build talks to more than one account (e.g. a development account left
> configured alongside production), attestations and failures split across both and a
> registration in one account will not help the other.

**CI/CD.** For release builds, register from the build pipeline with an automation token. See [From POC to production, P3](production-path.md#p3-register-release-builds-ios-and-the-ci-pipeline).
