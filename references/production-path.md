# From POC to production

Use the [POC report](production-and-reference.md#poc-acceptance-report) to plan the first release. Prepare a separate production account, release in observe mode, then decide whether to enforce on each route.

A coding agent does not run commands on a production account (see [P5](#p5-account-access-for-production)).

## P1. Get a production account

Use a separate Approov account for production. Keep the POC account for development and testing.

**How to get it.** The first account of a customer can be created online. Approov creates each further account by hand: contact Approov support and give the email address that must receive the onboarding credentials. That person installs the account access with `approov init` ([setup §3](setup.md#3-account-setup)).

**Why a separate account.** Turning the POC account into a production account is a different and riskier job:

- The POC account holds development settings: `always-pass` policy, force-pass devices, a development key, development signing certificates, test registrations, unpinned domains and proxy pins. Each one must be found and removed, and one that is missed weakens production.
- Developers, test machines and coding agents have used the POC keys. The production account starts with keys that they never had.
- Developers and agents keep full freedom on the development account with no risk to production.

**Production account setup**

1. API domains with a keyset key ([setup §3.3](setup.md#33-generate-a-signing-key-and-register-the-api)).
2. Backend keys from the production account with `approov secret -getBackendConfig backend.json` ([setup §3.4](setup.md#34-export-the-key-for-backend--gateway-validation)). The production verifier never uses the POC keys.
3. Message signing prerequisites, if the backend checks signatures ([package §6.6](package.md#66-recommended-token-and-signing-setup-always_proceed--combined-signing)).
4. The production policy, normally `default,default,default`. No force-pass devices, no development key.
5. Managed Trust Roots pinning. Add explicit pins only if the team owns the server certificate rotation ([package §7.4](package.md#74-account-side-pinning-verification)).
6. Secure string values, if the app uses them ([§9](failure-and-secure-strings.md#9-secure-strings-optional)).
7. [Enable production email and confirm delivery](monitoring.md#production-email-on). Check rejection reason settings separately with `approov policy -getRejectionReasons` (admin role).
8. Registrations and signing certificates ([P2](#p2-register-release-builds-android-and-google-play), [P3](#p3-register-release-builds-ios-and-the-ci-pipeline)).

**In the app.** The release build uses the production config string. The POC config string stays in debug builds only. One build talks to one account.

### Compare the two accounts

Generate this table for the customer's actual environments. Replace the example descriptions with observed values or redacted evidence from each owner. Track each row as **Verified**, **Pending** or **Blocked** and name the owner and next action for every gap. Use identifiers and deployment revisions, never key material or configuration exports. Mark optional features outside scope explicitly.

| Check | POC evidence | Production evidence required | Status / owner / next action |
| --- | --- | --- | --- |
| Account and access | Dedicated development account, restricted agent role | Separate account, named admins, no agent CLI access | Pending |
| Bundled SDK config | Test build and account ID | Release build selects only the production account | Pending |
| API hosts and paths | Pilot host and test routes | Real incoming hosts, route inventory, intended callers and exclusions | Pending |
| Token signing | Test key IDs and algorithms | Production key IDs and algorithms per host | Pending |
| Backend verifier | POC export revision | Fresh production export deployed, only matching pass keys authorize, POC credentials excluded | Pending |
| Message signing | Members tested and claims seen | Production install key claim and separate account signing key where required, member checks verified | Pending |
| Secure Strings | Test key names only | Production values provisioned privately and substitution tested if used | Pending |
| Policy | Temporary exceptions documented | Approved production policy, wildcard mode off | Pending |
| Development key and devices | Test exceptions removed after verification | No dev key in release, no force-pass, force-fail or device unpin overrides | Pending |
| TLS and proxy | Original pins and trust restored | MTR enabled, any explicit pins tested across endpoints, no proxy trust or pins | Pending |
| Registration | Actual test signer or build | Production signers, SDK-enabled IPAs and applicable extensions registered | Pending |
| Email and emergency contact | Routine email off, emergency contact retained | Operations and alert delivery confirmed, emergency contact current | Pending |
| Verifier mode | Observe or isolated test enforcement | Observe at release, approved blocking scope and rollback owner recorded separately | Pending |

A missing production account leaves migration pending. Do not copy test credentials into production to fill a gap. Before distribution, check the [release criteria](production-and-reference.md#release-in-observe-mode) against the actual release candidate.

## P2. Register release builds: Android and Google Play

Register the **Play app signing certificate**: Play Console, App integrity, App signing, "App signing key certificate" (`.der`).

```bash
approov appsigncert -add <play-app-signing-cert.der> -autoReg
```

**Release checks**

- **Upload key versus app signing key.** Users install the build that Google re-signed with the app signing key. A registered upload key does not match it.
- **Keep Play "Automatic protection" off for this integration.** It modifies the build after upload and [can conflict with runtime checks](https://support.google.com/googleplay/android-developer/answer/10183279?hl=en). The installed app then no longer matches what Approov knows, and attestation fails for Play users. Check attestation on a build installed from a Play test track before release.
- **Builds that do not come from Play** (QA APKs, Firebase App Distribution, sideloaded test builds) use the upload key or another signer. Register those signers in the development account, not in production.
- **`-autoReg` applies to every app signed by that certificate.** Check that no other app shares the key.
- **A new signing key** (a Play key upgrade or rotation) needs its certificate registered before the first build with that key reaches users.
- **Restart the app after a registration change.** The SDK checks the app registration only when the app starts, so an app that is already running keeps its earlier result. After the restart, wait for a fresh attestation and check the backend verdict for the installed build.
- **Check [Play pre-launch reports](https://support.google.com/googleplay/android-developer/answer/9842757?hl=en) separately.** A test device can fail the active policy. Check the device, build and verified rejection reason before attributing a failure to an emulator. Reproduce unexpected failures on a physical device with the Play-delivered build.

## P3. Register release builds: iOS and the CI pipeline

Apple re-signs App Store and TestFlight builds. Use the matching SDK-enabled IPA from the release pipeline. The example repeats an [unversioned registration](https://docs.approov.io/security-configuration/managing-registrations/management/) on each release to cover SDK changes. Omit `-unversioned` and register every version if individual versions must be revocable.

**1. Create an automation token (admin, once per account).** It lets the pipeline run the CLI with no password.

```bash
approov users -add ci@yourcompany.com -automation -userName "Release pipeline" -expireAfter 1y
```

This writes a `.tok` file with the management token. Store the token only in the CI secret store, as `APPROOV_MANAGEMENT_TOKEN`. Never log it, commit it or put it in the app. Use a separate token for each account, so that the production pipeline can reach only the production account. Plan the renewal before the token expires. If the token leaks, revoke it with `approov users -revoke <role-id>` and create a new one.

**2. Register each release build in the pipeline.** Inject the secret as the [CLI environment variable](https://docs.approov.io/operations/automated-approov-cli/) `APPROOV_MANAGEMENT_TOKEN` only in the protected registration job. Use a dedicated runner without locally initialized roles. Check the expected account and automation role with `approov whoami` before enabling the registration step.

```bash
set -eu
: "${APPROOV_MANAGEMENT_TOKEN:?Missing CI automation token}"
approov whoami
approov registration -add ./build/MyApp.ipa -unversioned
```

Have the account owner check the resulting registration with `approov registration -list`, including the app identity and SDK version, before the build is distributed.

**Registration checks**

- Register each embedded app extension and watch app too (`-appex`, `-watchOS`) ([setup §4](setup.md#4-register-app-signing-certificates)).
- **Every Approov SDK upgrade needs a new iOS registration**, also with `-unversioned`. Make it a pipeline step.
- Keep the registrations of the versions that users still run. Remove them only when those versions are no longer in use.
- Restart the app after a registration change ([P2](#p2-register-release-builds-android-and-google-play)).

**[Automation role permissions](https://docs.approov.io/operations/user-management/)**

| Allowed | Command |
|---|---|
| Register apps | `approov registration -add` |
| Get the SDK library | `approov sdk -getLibrary <output-path>` |
| Get the config string | `approov sdk -getConfigString`, `approov sdk -getConfig` |
| Read API and pin state | `approov api -list`, `approov api -check`, `approov pin -list` |

It cannot change policies, manage users, add or remove API domains, manage keys, change device state or generate example tokens. An admin can get an existing automation token with `approov users -list` followed by `approov users -getManagementToken <role-id>`.

## P4. Roll out enforcement in monitor mode

1. **Agree on upgrade and adoption criteria.** For each platform and channel, record the last version without Approov, first integrated version, minimum supported version, adoption target, measurement window, deadline and owner. Decide how to notify users, offer an upgrade and support anyone who cannot update. Test the upgrade prompt and recovery path before blocking.
2. **Release in observe mode.** After [release checks](production-and-reference.md#release-in-observe-mode), log each verdict and continue regardless of the Approov result. Keep existing authentication and authorization in force. Older apps may omit the token and a failed fetch can produce an empty or status-valued header. Log [redacted reason codes](troubleshooting.md#layer-6-backend-observability-without-logging-the-token).
3. **Measure actual adoption.** Compare the share of active users on supported versions against the agreed target using release analytics. Check backend traffic per route, channel and caller. Track the share of valid tokens per app version, verified rejection reasons, requests with missing tokens, signature failures and unknown callers. Compare errors and latency with the baseline. Treat client-reported versions as telemetry only. Do not use them as proof of eligibility for an exemption.
4. **Prepare operations.** [Enable elevated failure alerts](monitoring.md#enable-failure-alerts-before-blocking) based on normal traffic. Agree who can return the gateway and origin to observe mode without an app release. Set rollback triggers for unexpected rejections, errors or latency and rehearse the switch in staging.
5. **Decide per route.** If adoption falls short or a legitimate caller would be locked out unintentionally, keep that route in observe mode. Complete the [blocking checklist](production-and-reference.md#enable-blocking) and obtain explicit customer approval for the exact scope. Start with a limited route or channel and review results before expanding. Monitor signature checks before enforcing them too.

See [Approov go-live guidance](https://docs.approov.io/getting-started/go-live/) for release, upgrade and pinning checks.

## P5. Account access for production

- Give the `admin` role to a small group only. Give named `dev` roles to developers, with `-expireAfter`.
- Give the `delegate` role to an external app developer.
- Revoke a role when its owner leaves: `approov users -list`, then `approov users -revoke <role-id>`.
- **Coding agents never run commands on a production account.** The agent writes the commands for the account owner to run. If a command that the agent ran or proposed changed something on any account, the agent tells the owner what changed.

## P6. Release build hygiene

- No development key in release builds, with a CI check that fails the build if one is present.
- The Approov SDK is excluded from obfuscation and native post-processing, and the SDK hash check is a CI gate ([troubleshooting §12.5e](troubleshooting.md#125e-sdk-integrity-errors-in-a-release-build)).
- The recommended 3.7 setup: `ALWAYS_PROCEED`, combined message signing and `setUseApproovStatusIfNoToken(true)` ([package §6.6](package.md#66-recommended-token-and-signing-setup-always_proceed--combined-signing)).
- Log level `INFO`, or another way to see the Approov results in production.

## P7. Operate after the release

- Watch the account metrics (`approov metrics`), API alerts, backend decisions and user-facing errors after each release. [Retest delivery](monitoring.md#test-delivery-before-release) when contacts or routing change.
- Plan package and SDK upgrades: read the package `CHANGELOG.md`, test on the development account, and register the new iOS builds ([P3](#p3-register-release-builds-ios-and-the-ci-pipeline)).
- Send production incidents and patterns across many users to Approov support with the evidence from [troubleshooting §12.0](troubleshooting.md#120-evidence-you-can-collect) ([§14.4](production-and-reference.md#144-getting-help)).
