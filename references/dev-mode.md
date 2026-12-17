# Development and proof of concept (POC)

## 5. Developer Mode

First try the registered build on a physical device with the normal policy, debugger detached and no proxy. If the customer only has an emulator, proceed with a documented exception and mark the normal-policy check pending. Keep exceptions in test builds and test accounts. Record who will restore each change and when. For a debugger **and** a proxy, choose an attestation option first and then a separate proxy option. Verify the pass result again after any device override.

| What the tester needs | Choose the smallest useful change | What this proves |
| --- | --- | --- |
| One stable emulator, simulator or device with a debugger | [Force-pass its device ID after initialization](#53-force-pass-a-specific-device) | The backend can receive a passing token from this device. |
| Rotating test devices with a dedicated debug build | [Development key](#51-development-key-simplest-per-app-instance) | The debug build can exercise the passing path. |
| A whole team on an isolated development account | [Account-wide always-pass](#52-account-wide-always-pass-easiest-for-a-team) | Testers can exercise the integration under a relaxed policy. |
| A genuine failed attestation | [Force-fail one dedicated device](#54-force-fail-a-specific-device) | The verifier distinguishes an authentic failure from a pass. |
| Inspect HTTPS to the API | [Set up the proxy separately](#55-add-a-proxy-charles--proxyman--mitmproxy) | The app can reach the test API through the proxy. |

**Separate three decisions.** The cloud's `always-pass` rejection policy relaxes attestation. The app's `ALWAYS_PROCEED` mutator lets the request continue when a token fetch fails. Neither changes the OS trust store or bypasses Approov TLS pinning. A backend in observe mode records the verdict while forwarding the request. Blocking requires a separate enforcement decision.

Check the baseline first. Use [agent CLI access](agent-cli-access.md#what-the-agent-runs) for permissions. Confirm each change with the account owner. Keep device IDs and exports in the team's restricted test notes.

```bash
approov whoami
approov policy -get
approov device -list
approov forcepass -listDevices
approov forcefail -listDevices
```

### 5.1 Development key: simplest, per-app-instance

A development key affects every device running code that supplies the key for that account. Keep it out of source control, logs and release builds. After approval, retrieve it locally with `approov forcepass -getDevKey`. The command can create a key on first use.

Inject the value through a debug-only build setting. Add the appropriate line to the existing post-initialization setup, before the first request. Keep the [mutator and signing setup](package.md#66-recommended-token-and-signing-setup-always_proceed--combined-signing) in that same path. Do not initialize a second time to apply a development key.

| Package | Debug-only call after successful initialization |
| --- | --- |
| React Native | `await ApproovService.setDevKey(devKey);` |
| Android | `ApproovService.setDevKey(devKey)` |
| iOS | `try ApproovService.setDevKey(devKey)` |

Check the selected release's API. Fail CI if the key or debug configuration reaches a release artifact. If a key leaks, coordinate rotation with the owner using `approov forcepass -changeDevKey`. This invalidates the previous key for the team.

### 5.2 Account-wide always-pass: easiest for a team

Use only on a dedicated test account whose apps can all use the relaxed policy. An admin records the original three policy segments and changes only the middle one. For an account starting at `default,default,default` the example is:

```bash
approov policy -set default,always-pass,default
approov policy -get
```

This allows emulators, debuggers and unregistered builds to obtain passing tokens under typical development conditions. It cannot fix connectivity or TLS failures. [Policy details and exceptions](https://docs.approov.io/security-configuration/security-policies/fundamentals/)

Restore the exact recorded policy with `approov policy -set <original-policy>` and verify with `approov policy -get`. Use `default,default,default` only if that was the recorded policy.

### 5.3 Force-pass a specific device

**Plan during account setup.** Select the test device, record existing overrides and agree who will remove the temporary entry and when. Leave the override pending while you install the package and wire the request. You can proceed without a device ID.

**Activate after initialization.** Launch the debug build. If initialization is lazy, trigger the protected flow once. Read the [Approov device ID](package.md#65-verify-initialization-device-id--session-id) from restricted debug logs for this session. A reset or replacement emulator can have a different ID. If initialization fails, fix setup first.

Confirm approval for this device and check the list again before adding it. Skip the addition if the device is already listed. At the default limit of 100, a new entry can evict the oldest. Avoid displacing another tester's entry.

```bash
approov forcepass -listDevices
# Only add an approved, absent device when there is room.
approov forcepass -addDevice <device-id>
approov forcepass -listDevices
```

Wait for a fresh attestation, repeat the same request and verify the verdict on the backend. Record the result as an override. When finished, remove only the entry added for this test with `approov forcepass -removeDevice <device-id>` and check the list again.

### 5.4 Force-fail a specific device

Use a dedicated device without a device pass override or embedded dev key. Avoid stacking overrides. Check capacity first, as the force-fail list also defaults to 100 entries.

```bash
approov forcefail -addDevice <device-id>
approov forcefail -listDevices
```

Wait for a fresh attestation and exercise the same request. Verify a failure verdict and continued forwarding in observe mode, or rejection in an authorized blocking test. Check that the UI recovers. Test loss of connectivity separately. Remove the temporary entry with `approov forcefail -removeDevice <device-id>` and check that a fresh attestation returns to the expected result.

### 5.5 Add a proxy (Charles / Proxyman / mitmproxy)

Use a test account and build. If a redacted backend log answers the question, leave TLS protection intact. For interception, work through all three checks below. Never capture live credentials or share raw tokens.

#### 1. Keep the SDK connection direct

Run `approov sdk -accessedURLs` and exclude the listed Approov service domains from TLS interception. The list does not include the customer's API. Intercept only the agreed test API. If the SDK reports `MITM_DETECTED`, check the bypass list, network trust and captive portals before changing API pins.

#### 2. Configure the test app

On supported 3.7.x packages, apply [`ALWAYS_PROCEED` with combined signing](package.md#66-recommended-token-and-signing-setup-always_proceed--combined-signing) after each successful initialization. Installing a second bare mutator would remove the signer. With no token, expect an empty header or a status value. Neither counts as a pass. A failed TLS check still stops the request.

Check that the test device and app trust the proxy root. On iOS, install the test profile and enable full trust for the root. On Android, use a debug-only network security configuration if the app excludes user-added CAs. Keep those exceptions out of release builds.

#### 3. Choose one API pinning option

Record the original host settings, key ID, explicit pins, device overrides and Managed Trust Roots (MTR) state. `unpinned` in the domain pin list means there are no explicit pins. **MTR can still apply.** See [dynamic pinning](https://docs.approov.io/security-configuration/dynamic-pinning/).

```bash
approov api -list
approov pin -api <incoming-hostname> -list
approov pin -getManagedTrustRoots
```

**One device.** Prefer this for a single tester. On a dedicated device without an existing device entry, [unpin for that device](https://docs.approov.io/security-configuration/managing-devices/administration/) with `approov device -add <device-id> -pinMode unpin`. This removes explicit pinning and MTR for the app on that device across API hosts. It can also affect the device's policy. Preserve existing entries and settings. Remove a new entry with `approov device -remove <device-id>` after the test.

**One proxy certificate for a test host.** Export the proxy's public root certificate as PEM. Use `approov pin -getCertPin proxy.pem`, then `approov pin -api <incoming-hostname> -add <pin>`. Explicit pins take precedence over MTR for that host. If the proxy pin is the only explicit pin, direct connections can fail. Remove only the newly added pin with `approov pin -api <incoming-hostname> -remove <pin>`.

**Isolated POC account with multiple testers.** Only use this when the owner accepts an account-wide change. For a **new** test host, keep its signing key when adding it without explicit pins.

```bash
approov api -add <incoming-hostname> -keySetKID <key-id> -pinType none
```

For an **existing** host, avoid re-adding it. That would replace settings. Record each explicit pin and, with approval, remove it using `approov pin -api <incoming-hostname> -remove <pin>`. Confirm the list is empty. If MTR is on, an admin must also disable it for this option. If already off, leave it unchanged. **This affects all apps on the account and removes MTR protection for every host relying on it.**

```bash
approov pin -setManagedTrustRoots off
approov pin -getManagedTrustRoots
approov pin -api <incoming-hostname> -list
approov api -list
```

Check that the intended key ID still applies. Wait for a fresh token and pin configuration, then relaunch the app if needed. A cached token can delay the update. Retest with the proxy and check the verifier result. A successful proxy capture alone establishes neither a passing attestation nor production pinning.

### Finish the POC

1. Stop interception. Restore the recorded MTR setting immediately (`approov pin -setManagedTrustRoots on` if it was on). Restore removed pins, remove temporary proxy pins and restore any device entries and host settings changed for the test. Remove temporary proxy trust from the test device and build.
2. Remove test-only dev keys from the build and temporary force-pass or force-fail entries. Restore the saved policy. Verify with the baseline commands, `approov api -list`, `approov pin -api <incoming-hostname> -list` and `approov pin -getManagedTrustRoots`. Escalate any remaining change to the owner before routing live traffic.
3. Have the administrator confirm [POC monitoring email remains off](monitoring.md#poc-email-off). Leave the emergency contact and diagnostics in place.
4. Wait for fresh configuration and attestation. Repeat the request directly on a registered physical device with no debugger. Recheck the active client's pinning and the backend verdict. Record anything still untested, including enforcement if the POC was observe-only.
