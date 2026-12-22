# Approov Client Integration Kit

Integrate Approov into a mobile app and verify that its API or gateway enforces app attestation. This kit is for engineers working with an Approov package and for coding agents helping them implement, review, or troubleshoot the integration.

| I want to… | Start here |
| --- | --- |
| Integrate Approov into an app | [Follow the integration path](#integration-path) |
| Give a coding agent the integration workflow | [Use the agent skill](#use-with-a-coding-agent) |
| Review an existing integration | [Integration evaluator](references/integration-evaluator.md) |
| Investigate a failing request | [Troubleshooting](references/troubleshooting.md#start-with-the-symptom) |

## How the integration works

The Approov SDK and cloud service assess the app and device. The package connects the SDK to the app's HTTP client, attaches a short-lived `Approov-Token` to requests for configured APIs, and applies the configured TLS pins. The API or gateway validates the token and enforces the result alongside its existing user authentication.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/how-it-works-dark.svg">
  <img alt="Without Approov, your app and anyone with a copied API key both get a response. With Approov, three steps protect the API. 1: the app proves to the Approov cloud that it is genuine and gets a short-lived token. 2: the Approov package sends the token and signatures with each request over a pinned TLS connection. 3: the API or gateway checks them, so only your genuine app gets a response. The API rejects a request without a valid token." src="images/how-it-works-light.svg">
</picture>

The diagram shows the intended result with blocking enabled. Verify three separate milestones. Check (1) a passing attestation, (2) a request that carries the token, and (3) an API that enforces the token. In an observe-only POC, check the verifier's decision while requests continue to the origin. Test blocking separately in an authorized test environment. [Understand the Approov flow](https://docs.approov.io/introduction/understand-approov-flow/)

## Before you begin

- Start with one app build, one API domain, and one representative request in a test environment.
- Identify the platform, HTTP client, app signing or distribution channel, and where the backend will validate the token. Use the [package selector](references/package.md#61-identify-your-package). If no package fits your network stack, use a [universal package and contact Approov](references/package.md#61c-no-package-for-your-network-stack). Do not integrate the SDK directly.
- Have an Approov account, access to the onboarding details, and a way to build and test the app. Use the Approov CLI for account setup and checks. [Prerequisites](references/setup.md#2-prerequisites)

## Integration path

Use the [first-time workflow](SKILL.md#first-time-integration) to track the evidence for each step.

| Step | What to verify |
| --- | --- |
| 1. Trace a working request | Record the baseline, actual HTTP client, incoming hostname, path and authentication. Agree on observe-only or separate enforcement testing. |
| 2. [Prepare the account](references/setup.md#3-account-setup) and [test device](references/dev-mode.md#5-developer-mode) | Confirm the account and policy. [Turn off routine POC email](references/monitoring.md#poc-email-off). Plan any emulator, debugger or proxy exceptions and their removal. |
| 3. [Match the host and verifier](references/setup.md#33-generate-a-signing-key-and-register-the-api) | Check the domain, signing algorithm and key ID. Only pass keys can authorize a request. |
| 4. [Install and initialize](references/package.md#6-install--initialize-the-package) | [Check compatibility](references/package.md#check-compatibility-before-installation) before installing. Bundle the config string. If the app starts in bypass mode, fix the config before you continue. On supported 3.7.x packages, apply `ALWAYS_PROCEED` with combined signing after every initialization. |
| 5. [Wire the request](references/package.md#63-initialize-before-any-protected-request) | Confirm the existing call uses the package's client or interception mechanism. Build and test. After initialization, obtain the device ID for any approved [single-device exception](references/dev-mode.md#53-force-pass-a-specific-device). |
| 6. [Register the delivered build](references/setup.md#4-register-app-signing-certificates) | Verify the actual Android signer or the matching SDK-enabled iOS build for each distribution channel. |
| 7. [Verify a real request](references/package.md#7-verify-protection-is-active-pinning--token-injection) | Check the attestation result, outgoing token, configured signatures, pinning and verifier decision independently. |
| 8. [Exercise failures](references/failure-and-secure-strings.md#8-handle-failure-modes-gracefully) and [test validation](references/backend-and-config.md#test-the-verifier) | Verify recovery, negative cases and expected behavior in the selected mode. For HTTP 400, 401 or 403, [check the verifier error code](references/troubleshooting.md#126-diagnose-backend-rejections). |
| 9. [Remove exceptions](references/dev-mode.md#finish-the-poc) and report | Repeat under the intended policy and complete the [POC acceptance report](references/production-and-reference.md#poc-acceptance-report). |

[Secure Strings](references/failure-and-secure-strings.md#9-secure-strings-optional) can be added when the app needs credentials delivered at runtime.

## After the POC

- **Release in observe mode.** [Compare the POC and production accounts](references/production-path.md#compare-the-two-accounts), confirm [production monitoring email delivery](references/monitoring.md#production-email-on) and test clean installs and upgrades. Use the [release checklist](references/production-and-reference.md#release-in-observe-mode).
- **Enable blocking separately.** Review actual traffic, legacy versions, shared callers, origin access, alert thresholds and rollback. Follow the [enforcement checklist](references/production-and-reference.md#enable-blocking) and get explicit approval from the backend owner.

## Use with a coding agent

Keep [`SKILL.md`](SKILL.md) and the complete `references/` directory together. The agent can follow the workflow without this README or the diagrams. If your tool supports Agent Skills, install the kit under the skill directory name `approov-integration-guide`. [Agent Skills format](https://agentskills.io/specification)

```bash
git clone https://github.com/approov-beta/approov-integration-guide.git <skills-directory>/approov-integration-guide
```

> Use the Approov integration skill to add Approov to this app. Start with one existing test API request in observe mode. Guide me through account setup, wire the client, and show which checks you verified and which still need testing.

The agent works from the app repository. For development or POC checks it uses its own `dev` role. The production account owner runs all production commands. Set up and unlock that role as described in [agent CLI access](references/agent-cli-access.md).

## Documentation and versions

The kit's examples target Approov CLI 3.6.0, Approov packages 3.7.x, and SDK 3.7.0. Confirm commands and APIs against the installed version and its official documentation. [Approov documentation](https://docs.approov.io/) · [Mobile app quickstarts](https://approov.io/resource/quickstarts/) · [CLI reference](https://docs.approov.io/cli-tool-reference/)
