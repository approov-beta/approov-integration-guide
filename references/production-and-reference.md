# POC acceptance and production readiness

Record three separate decisions. Use **Verified** for observed evidence, **Pending** for checks still to run and **Blocked** for a known issue. Record the owner and next action for each unresolved item. Leave a decision pending if any required check is untested. Record why a check is outside the agreed scope when it does not apply.

## POC acceptance report

Fill in this report for the agreed pilot. Keep a short evidence record for each step in the [first-time workflow](../SKILL.md#first-time-integration). Use request IDs and redacted results. Leave credentials, raw headers, email addresses and device identifiers out of shared notes.

**Scope:** build and channel, resolved package and SDK versions, account label, client, method, hostname, checked path, verifier owner and mode. Record the expected response and agreed error and latency limits before testing.

| Check | Evidence to record | Status / owner / next step |
| --- | --- | --- |
| Baseline and integration | Previous build behavior, changes, real startup request and actual client | Pending |
| POC account | Role and host checked, [monitoring mail off](monitoring.md#poc-email-off), emergency contact retained | Pending |
| Development result | Emulator, debugger, proxy or pass override used, observed outcome and cleanup | Pending |
| Normal-policy result | Registered physical build, debugger detached, fresh attestation after restart, no pass or proxy override | Pending |
| Transport | Token observed at gateway, active client pinning checked separately, signature members observed where configured | Pending |
| Verifier | Expected and actual verdicts on the real request and [negative cases](backend-and-config.md#test-the-verifier), checked and neighboring paths, forwarded or rejected as agreed | Pending |
| User experience | Offline startup, rejection and retry results, error and latency comparison with baseline | Pending |
| Handoff | Exceptions removed or outstanding, remaining clients and routes, follow-up owner | Pending |

**POC decision:** state what the evidence proves for the agreed scope. Require one working flow, token delivery, expected verification and failure behavior, email off, recorded exceptions and no unacceptable regression. Record the customer's acceptance. An emulator-only or forced-pass result can demonstrate wiring. Leave normal-policy attestation pending until tested independently. An observe-only pilot leaves blocking untested.

**Release and enforcement decisions:** record each separately below, even if pending. Include the [customer's migration comparison](production-path.md#compare-the-two-accounts) and list gaps.

## 13. Go-to-Production Checklist

### Release in observe mode

The production owner provides evidence. Complete these checks before distributing the app with blocking off.

- [ ] The [account comparison](production-path.md#compare-the-two-accounts) confirms the separate production account, production SDK config and verifier keys. No POC keys or test build configuration remain.
- [ ] The approved production policy is active, normally `default,default,default`. Wildcard mode is off. Check `approov policy -get`, `approov api -getWildcardMode`, `approov forcepass -listDevices`, `approov forcefail -listDevices` and `approov device -list`. No development overrides remain.
- [ ] CI excludes the development key and checks [release build integrity](production-path.md#p6-release-build-hygiene). Check the [package and SDK versions](#142-version-check-commands) against the latest stable releases.
- [ ] The delivered [builds and signing identities](setup.md#4-register-app-signing-certificates) are registered. Test a clean install and an in-place upgrade from the previous public version on representative physical devices for each supported platform. Verify session continuity, first protected call, [failure recovery](failure-and-secure-strings.md#recovery-in-the-app) and a fresh normal-policy verdict.
- [ ] [POC exceptions are removed](dev-mode.md#finish-the-poc). Verify production TLS on the actual hosts, including each regional certificate chain for explicit pins. Record who updates pins before a key rotation.
- [ ] On supported 3.7.x packages, [configure combined signing and `ALWAYS_PROCEED`](package.md#66-recommended-token-and-signing-setup-always_proceed--combined-signing) after every successful initialization. Verify configured members and prerequisites. Check empty and status-valued headers, including `setUseApproovStatusIfNoToken(true)` where enabled.
- [ ] The verifier records Approov verdicts. Neither the gateway nor the origin blocks on them. Existing user authentication still applies. Check redacted diagnostics at `INFO` or equivalent. In the React Native package, disable the iOS session metadata ledger with `ApproovService.setSessionMetadataCollectionEnabled(false)`.
- [ ] [Production monitoring email is enabled and tested](monitoring.md#production-email-on). Record API coverage, the emergency contact check and confirmed receipt by the operations and alert destinations with timestamp and response owner. Missing acknowledgement leaves release pending.
- [ ] The [upgrade strategy](production-path.md#p4-roll-out-enforcement-in-monitor-mode) specifies the minimum supported versions, adoption target and measurement window. Record release scope, decision, owner and date.

### Enable blocking

Complete these checks after observing production traffic. The customer chooses the timing and scope.

- [ ] Release checks passed. Real traffic meets the agreed adoption target, error and latency limits. Document the outcome for old versions and users unable to upgrade.
- [ ] [Every legitimate caller and route](backend-and-config.md#check-callers-and-origin-access) is accounted for. Shared routes, alternate hostnames, direct origin access and cache behavior have been tested. No protected response can bypass verification.
- [ ] In an authorized blocking test, a valid request passes. Missing, empty, status-valued, invalid, failed, expired and wrong-host tokens are rejected. Missing or invalid required signatures fail independently. Verify user authentication and intended exclusions.
- [ ] [Elevated failure alerts](monitoring.md#enable-failure-alerts-before-blocking) are enabled with both thresholds verified. The team tracks missing tokens and signature errors at the backend too.
- [ ] The rollback owner rehearsed restoring observe mode without an app release. Record the triggers, test result and who monitors the rollout.
- [ ] Record the backend owner's explicit approval, routes, channels, signature requirements and start time. Plan a limited first rollout and check its results before expanding. [Approov rollout guidance](https://docs.approov.io/getting-started/go-live/)

---

## 14. Reference

### 14.1 Package API surface

Each package documents its own API in `REFERENCE.md` at the root of its repository. Read it at the tag of the version that the app uses ([where to find package documentation](package.md#61a-finding-a-packages-own-documentation)). The app calls the package API only. The package calls the Approov SDK.

### 14.2 Version-check commands

```bash
# React Native (npm)
npm info @approov/approov-service-react-native version

# Android (Maven Central): https://central.sonatype.com/artifact/io.approov/service.okhttp
#   (also service.retrofit, service.volley, service.httpsurlconn, service.grpc)
# Flutter (pub.dev): https://pub.dev/packages/approov_service_flutter_httpclient
# iOS (SwiftPM / CocoaPods tags): CHANGELOG.md in https://github.com/approov/approov-service-urlsession
#   (or approov-service-nsurlsession, approov-service-alamofire, ...)
```

Always confirm you are on the latest stable release of both the **package** and the **underlying platform SDK** (the platform SDK is a dependency of the package and upgrades on version bumps).

### 14.3 Glossary

| Term | Meaning |
|---|---|
| **Attestation** | The Approov cloud's verdict on whether an app/device is genuine and untampered. |
| **Package** | The open-source Approov library for an HTTP client (`approov-service-*`) that injects tokens and enforces pinning automatically. Older documentation calls it a service layer. |
| **`Approov-Token`** | Short-lived signed JWT added to protected requests. |
| **Mutator** | The policy object deciding what to do per fetch status (proceed, reject, substitute). 3.7.x names two standard ones: `CLOSE_FAILURE` (per-library default) and `ALWAYS_PROCEED` (recommended). |
| **Combined message signing** | Two RFC 9421 signatures on each protected request: `install` (per-install ECDSA key) and `account` (HMAC with the account message-signing key). |
| **Managed trust roots** | Pinning to a managed set of CA roots; appears as a `*` pin entry. Still provides pinning. |
| **Loggable token** | A privacy-preserving representation of the token, safe to log. |
| **Device ID** | Stable per-installation identifier; the primary correlation anchor. |
| **Session ID** | A per-launch identifier you generate to tie an app session to backend events. |
| **ARC** | Attestation Response Code: a JWT claim explaining why a token is invalid. See [references/arc-codes.md](arc-codes.md). |
| **Dev key** | A development credential that forces valid tokens regardless of attestation (never ship it). |

### 14.4 Getting help

When escalating a case, describe the expected result, the observed result, and the first check that differed. Include the following in a private support request as appropriate.
- The **device ID**, **session ID** and timestamp from the failing launch.
- The **ARC** (from [§12.1](troubleshooting.md#121-read-the-arc-from-the-token)) if a token was rejected.
- Relevant **device log lines** (`adb logcat | grep -i approov`, or the iOS log stream), with raw tokens, credentials and unrelated identifiers redacted.
- Your **package and platform-SDK versions**, and the **CLI output** of `approov api -list` and `approov policy -get`.

**Where to send it.** Route by what is broken:

| What | Where |
|---|---|
| A defect in a package (wrong behavior, crash, a symptom that contradicts its own `CHANGELOG.md`) | GitHub issue on that package's repo: `https://github.com/approov/<package-repo-name>/issues` (see [§6.1a](package.md#61a-finding-a-packages-own-documentation)) |
| Account, attestation, policy or billing questions; anything needing account-side data | Approov support at `support@approov.io`, quoting your **account ID** |
| Anything involving credentials, a suspected compromise, or account access | Approov support, and **never** include a management token, recovery PIN or config string in the message |

Before filing a package defect, check that package's `CHANGELOG.md` for the version in use: a
behavior that contradicts this guide is often an older release rather than a new bug, in which case
the answer is an upgrade and the upgrade notes matter more than the issue.
