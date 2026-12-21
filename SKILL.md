---
name: approov-integration-guide
description: >
  Add Approov to an existing mobile app and verify one real request through its API or gateway.
  Use for first-time integration, proof of concept (POC), emulator, debugger or proxy setup,
  ApproovService and HTTP client wiring, token validation, pinning and message signing.
  Also covers Approov upgrades, integration reviews, Secure Strings, ARC diagnostics, monitoring email and production rollout.
---

# Integrate Approov into an existing app

## First-time integration

Start here when the app has no Approov integration. Work in the app repository. Follow one existing request from cold start to the API or gateway before expanding coverage. Explain the next check, the expected result and what to do if it fails. Read the linked reference for each step before acting.

### 1. Trace a working request

Inspect manifests, lockfiles, dependency injection and HTTP client construction. Identify the platform, build variant, signer, distribution channel and the client that actually sends the request. Include startup, retries, background work and SDKs that replace clients. Choose the [package for that client](references/package.md#61-identify-your-package). If none fits, [check universal package coverage with Approov](references/package.md#61c-no-package-for-your-network-stack). Do not propose direct SDK integration.

Record one non-production HTTPS method, incoming hostname, path, existing authentication and expected response. Identify who operates the verifier and whether its code or configuration is in scope. Check the app **before changes** and note errors and latency. Clarify any missing decisions, especially whether the POC is observe-only or includes a separate enforcement test. Keep production blocking out of the initial integration. Identify any other callers sharing this route, including older apps, websites, partners and server jobs.

### 2. Prepare the account and test device

Follow [account setup](references/setup.md#3-account-setup) and the [operating guidance](#operating-guidance). Check the account, role, policy, registrations and existing overrides. Have the admin [turn off POC monitoring email](references/monitoring.md#poc-email-off) and confirm that no recipients remain. Keep the emergency contact, metrics and backend observation. Use a physical device without a debugger for the first normal-policy result where possible.

For an emulator, simulator, debugger or intercepting proxy, [plan the development exception](references/dev-mode.md#5-developer-mode). Record its scope, owner and removal steps. Leave activation pending until the SDK initializes. A new app has no Approov device ID to supply yet.

Account policy (`always-pass`) affects attestation. The client mutator (`ALWAYS_PROCEED`) controls requests after token fetch failures. Neither makes a proxy certificate trusted. Keep any result obtained under an override separate from normal-policy evidence.

### 3. Match the API host and verifier

Compare the **actual destination hostname** with `approov api -list`. Register hostnames in Approov and choose checked paths at the gateway. Check redirects and subdomains. [Configure a new host with its key ID](references/setup.md#33-generate-a-signing-key-and-register-the-api) only if needed. Re-adding an existing host replaces its settings.

When backend changes are in scope, [configure the verifier](references/setup.md#34-export-the-key-for-backend--gateway-validation) for the same host, algorithm and pass keys. Otherwise give the backend owner the setup and test steps and continue client work. Fail keys are for diagnostics only. Preserve user authentication. Agree which signatures the verifier checks and confirm [signing prerequisites](references/package.md#66-recommended-token-and-signing-setup-always_proceed--combined-signing) before creating or rotating any key.

### 4. Install and initialize

[Check compatibility before installation](references/package.md#check-compatibility-before-installation). Compare the app's platform, build tools and HTTP libraries with the selected release's requirements. Resolve conflicts before adding the dependency.

**Treat bypass mode as a setup failure.** The package examples catch a rejected config and call `initialize` with an empty string (`""`). This starts bypass mode: requests go out with no Approov token, and the backend stays the enforcement point. Keep that fallback. During the POC, a start in bypass mode means the config is wrong. After initialization, check the package's protection check (`isApproovProtectionEnabled()` in most 3.7.x packages). Bundle the intended account's SDK config and confirm that the backend rejects requests with no valid token.

Use the [platform quickstart](https://approov.io/resource/quickstarts/) and [release documentation](references/package.md#61a-finding-a-packages-own-documentation) to install the package. Verify the resolved HTTP library, package and SDK versions.

[Initialize and configure](references/package.md#63-initialize-before-any-protected-request) before releasing protected traffic. On supported 3.7.x packages use the recommended `ALWAYS_PROCEED` with combined signing. Reapply runtime settings after **every** successful initialization. If initialization fails, follow the package example: it logs the failure and falls back to bypass mode. Never substitute an ordinary client.

### 5. Wire the existing request

Use the package's client, session or interception mechanism on the real call path. Preserve the app's authentication, timeouts and retries. Check [Android singleton construction](references/package.md#64-dependency-injection--singleton-order-android) and [React Native diagnostics](references/package.md#71-android-okhttpclient-factory-health-check) where applicable. Look for clients created early or replaced by another SDK. Build the app and run its relevant tests.

If step 2 identified an exception, run the debug build and confirm [successful initialization](references/package.md#65-verify-initialization-device-id--session-id). For a [single-device override](references/dev-mode.md#53-force-pass-a-specific-device), obtain the Approov device ID from this run. Activate only the approved exception, then request a fresh attestation and verify the result in step 7.

### 6. Register what testers install

Follow [registration by channel](references/setup.md#4-register-app-signing-certificates). Match Android's delivered signer, including Play re-signing. For iOS App Store or TestFlight, register the matching IPA **built with Approov**. Verify each channel separately. After registration changes, restart the app and check a fresh attestation. If an override lets you defer registration, mark it pending.

### 7. Prove what happened on the same request

Cold-start the app. Correlate the device, gateway and backend using a request ID. Collect [client evidence](references/package.md#7-verify-protection-is-active-pinning--token-injection) and a [verifier decision](references/backend-and-config.md#10-backend-token-enforcement) separately.

- **Attestation:** confirm a pass verdict under the intended policy. A successful token fetch can return a failure token.
- **Transport:** confirm the API received the token and expected signatures. Verify the active client's pinning independently. A device ID or token log alone proves neither.
- **Backend:** check the verifier's decision before business logic. In observe mode, verify the annotation or log and continued forwarding. An HTTP 200 alone cannot tell you whether verification ran or blocking is active.

### 8. Exercise failures and recovery

Run the [verifier cases](references/backend-and-config.md#test-the-verifier) with fixed user credentials. Include missing, invalid, expired, empty and status-valued headers, and missing or invalid required signatures. Compare a build without Approov and a neighboring unchecked path where available. For a [Cloudflare Worker POC](references/backend-and-config.md#cloudflare-worker-poc), check the origin request.

In observe-only scope, check verdicts and leave blocking off. In an authorized enforcement test, require a valid request to pass and each negative case to be rejected for the expected reason. Test [offline startup, retries and rejection messages](references/failure-and-secure-strings.md#recovery-in-the-app).

For an unexpected rejection, including HTTP `400`, `401` or `403`, [identify which layer rejected the request](references/troubleshooting.md#126-diagnose-backend-rejections). Match the request ID to the verifier logs and inspect the failure stage and error code before changing settings.

### 9. Restore and report

[Undo temporary exceptions](references/dev-mode.md#finish-the-poc), obtain a fresh attestation and repeat the real request on a registered build under the intended policy. Compare behavior, errors and latency with the baseline. Identify remaining clients and routes before claiming broader coverage.

Use the [acceptance report](references/production-and-reference.md#poc-acceptance-report). Mark each phase **Verified** (observed evidence), **Pending** (untested or deferred) or **Blocked** (specific issue and owner). Keep results from emulators, development overrides and proxy sessions separate from normal-policy evidence.

## Three decisions

Report each decision separately. Never infer readiness from the previous phase.

1. **POC complete?** Show a real app flow, token delivery, expected verifier results, failure recovery and baseline comparison. Confirm POC monitoring email is off and record exceptions. State exactly what was demonstrated. A passing override leaves normal-policy attestation unverified.
2. **Ready to release in observe mode?** Populate the [account comparison](references/production-path.md#compare-the-two-accounts) with the evidence from each environment owner. Check the [release criteria](references/production-and-reference.md#release-in-observe-mode), including a clean install, upgrade and [confirmed production email delivery](references/monitoring.md#production-email-on). Only the production owner runs production commands.
3. **Ready to enforce?** Check the [blocking criteria](references/production-and-reference.md#enable-blocking) against real traffic, all legitimate callers, trusted ingress, caches, legacy versions, failure alerts and rollback. Get explicit approval from the app owner for the agreed scope before blocking. A POC can finish with release and enforcement still pending.

## Operating guidance

- Use the agent's own [CLI dev role](references/agent-cli-access.md) only on a confirmed development or POC account. Check for an inherited `APPROOV_MANAGEMENT_TOKEN` without displaying it. If present, use a clean session before any CLI call. Start each macOS/Linux command with `eval $(approov role dev <account>) &&`. On [Windows](references/agent-cli-access.md#select-the-role-on-windows) set `APPROOV_ROLE` in the correct shell. Confirm with `approov whoami`. Without access, continue independent work and request redacted results from the account owner.
- Never run commands on a production account. Write them for the account owner, and tell the owner what changed if a command that you ran or proposed changed something ([production access](references/production-path.md#p5-account-access-for-production)).
- Only run [safe reads](references/agent-cli-access.md#what-the-agent-runs) independently. Confirm sensitive reads first. Before an account or enforcement change, state the target, effect and restoration plan and obtain approval. Give admin-only commands to the account owner. Check permissions and syntax against the [official CLI documentation](https://docs.approov.io/cli-tool-reference/).
- Keep raw tokens, secret keys, credentials and backend exports out of logs, chat and source control. Use [redacted diagnostics](references/troubleshooting.md#layer-6--backend-observability-without-logging-the-token).

## Other tasks

For a narrower request, use just the relevant procedure.

- [Plan the move from POC to production](references/production-path.md) or [check monitoring email](references/monitoring.md).
- [Review an existing integration](references/integration-evaluator.md) or [upgrade from 3.5.x](references/package.md#61b-upgrading-from-35x-to-37x).
- [Investigate a symptom](references/troubleshooting.md#start-with-the-symptom), [interpret an ARC](references/arc-codes.md) or [configure Secure Strings](references/failure-and-secure-strings.md#9-secure-strings-optional).
- Look up [CLI commands](references/cli-reference.md), [package APIs](references/package.md#61a-finding-a-packages-own-documentation) or [common questions](references/faq.md).
