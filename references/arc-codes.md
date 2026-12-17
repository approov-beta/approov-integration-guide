# Approov ARC Codes (reference)

Companion to `SKILL.md`. An **ARC (Attestation Response Code)** is a claim carried in a *failing* Approov token that encodes **why** attestation failed (one or more flags). It is your primary troubleshooting clue.

> 🔒 **Verify against the docs.** The flag **names** below are the commonly-seen set, but the authoritative list and the exact encoding→meaning mapping are **account-specific** and must come from the live source (see "How to decode"), not from memory or web search. Confirm against <https://approov.io/docs>.

## How to decode an ARC

- **On device:** find the `arc` value in the logged (loggable) token or device logs.
- **CLI:** `approov token -showArcInfoCurl` (emits a curl that decodes it), or `approov token -check <token>` (decodes the `arc` if present).
- **Backend (offline):** `approov secret -getBackendConfig out.txt` (CLI ≥ 3.6.0) returns `arcEncodingSecret` + `arcFlagMappings` so the backend decodes locally. **Only decode Approov-issued tokens.** See the 3-step logic in [troubleshooting.md §12.5m](troubleshooting.md#125m-backend-arc-decoding--only-decode-approov-issued-tokens).
- **Mappings are account-specific:** the numeric encoding → flag mapping comes from `arcFlagMappings` (and `approov policy -getARCFlagMappings`). There is **no fixed global numeric table**. Fetch it live.

## Common ARC / rejection flags

| Flag | Means | Where to look |
|------|-------|---------------|
| `app-not-registered` | App binary / signature not registered (or cloned, SDK-version mismatch, or an unregistered embedded watch app / extension) | register the build: [§4](setup.md#4-register-app-signing-certificates), [troubleshooting §12.5h](troubleshooting.md#125h-registration-invalidated-by-sdk-upgrade-or-testflight-ios-vs-android) |
| `bad-hmac` | SDK integrity check reported a mismatch, most often because an obfuscator or build step modified the SDK binary | Compare the packaged SDK with the official artifact for that version, and exclude `libapproov.so` / the Approov framework from the tool. [Release-build checks](troubleshooting.md#125e-sdk-binary-modified-by-obfuscation--build-hardening-android--ios), [DI race](troubleshooting.md#125b-di-singleton-race--unprotected-client-cached-permanently-android) |
| `debug` / debugger attached | A debugger is attached | dev mode for dev devices: [dev-mode.md](dev-mode.md) |
| `rooted` / `magisk` / `zygisk` | Rooted Android / root-hiding frameworks | genuine detection; for a dev device use force-pass |
| `jailbroken` | Jailbroken iOS | genuine detection |
| `emulator` | Android emulator, and **also every 64-bit Android x86 device, which includes Intel/AMD Chromebooks** | dev: always-pass/force-pass ([dev-mode.md](dev-mode.md)); Play-Store automated-test emulators are transient (no crash); Chromebooks: contact Approov support |
| `ios-simulator` | iOS simulator | dev mode |
| `ios-app-on-mac` | iOS app running on macOS | expected behaviour, policy decision |
| `frida` / `frida-hook` | Frida instrumentation / hooking | genuine detection |
| `game-guardian` | GameGuardian present | genuine detection |
| `cloned` | Cloned / repackaged app | keep `app-not-registered` in the reject policy ([troubleshooting §12.5m](troubleshooting.md#125m-backend-arc-decoding--only-decode-approov-issued-tokens)) |
| `tampered` | App tampering detected | genuine detection |
| `scan-fail` | Runtime scan did not complete | investigate; can be transient on first run |
| `mitm-detected` / `MITM_DETECTED` | TLS interception on the path | proxy / AV / VPN: [dev mode §5.5](dev-mode.md#55-add-a-proxy-charles--proxyman--mitmproxy), [troubleshooting §12.2a](troubleshooting.md#122a-the-device-cannot-reach-approov) |
| `risky-device` | Device flagged risky | policy decision |
| `adb-enabled` / `dev-settings-enabled` | USB debugging / developer settings on | dev device → dev mode |
| `rate-limit` | Too many requests | back off / review limits |

## What you can determine yourself from your own traffic

Every Approov token carries a **device identifier** (`did` claim), and, when ARC is enabled for
the account, the **ARC claim** holding the device-property flags for that attestation. Your
backend therefore already has everything needed to build population-level views without asking
Approov:

- distinct devices per detection, not just attestation counts
- per-device attestation volume and its distribution
- how a detection's rate varies with device volume

Get the ARC encoding secret (`arcEncodingSecret`) with `approov secret -getBackendConfig <file>`
(admin role), then decode the ARC claim per token.

Two limits worth knowing before you plan around this:

1. **Decoding a *failing* token's ARC requires the domain to be on a keyset.** The default
   account secret is pass-only, so a failing token cannot be authenticated and its ARC must not
   be trusted ([§12.5m](troubleshooting.md#125m-backend-arc-decoding-only-decode-approov-issued-tokens)).
   Check with `approov secret -getBackendConfig`, which reports `isPassKeyPresent` /
   `isFailKeyPresent` per domain. This matters whenever the population you care about is
   rejected traffic.
2. **The flags are verdicts, not evidence.** Device hardware identity (model, board, processor
   architecture) is not in the token and is not in the ARC. Detections of the same kind are
   reported under one flag; for example every kind of emulated or virtualized Android
   environment arrives as `emulator`, with no way to tell them apart. That is deliberate:
   determining what a device really is uses considerably more evidence than is reported back,
   and publishing it would tell an attacker which values to keep mutually consistent.

## Policy: which flags reject vs annotate

Control per-flag behaviour with `approov policy -addRejectFlag <flag>` / `-addAnnotateFlag <flag>` (admin role). A **reject** flag invalidates the token; an **annotate** flag only records the reason in the token's `anno` claim.

**Example reject set:** `debug, bad-hmac, app-not-registered, cloned, emulator, ios-simulator, ios-app-on-mac, frida, frida-hook, scan-fail, tampered, zygisk`. Read the account's active set with `approov policy -get`.

## See also
- Read the ARC during triage: [troubleshooting.md §12.1](troubleshooting.md#121-read-the-arc-from-the-token)
- Backend ARC decoding (3-step): [troubleshooting.md §12.5m](troubleshooting.md#125m-backend-arc-decoding--only-decode-approov-issued-tokens)
- Roles for `policy` / `secret` commands: see the official CLI reference (<https://ext.approov.io/docs/latest/approov-cli-tool-reference/>)
