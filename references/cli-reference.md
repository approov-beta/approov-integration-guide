# Approov CLI command reference

**Version:** Approov Tool 3.6.0, the current public release. Commands and options checked against the 3.6.0 CLI help output on 2026-12-15.
Check commands and role requirements for the installed CLI before you run them. Use the [integration skill's operating guidance](../SKILL.md#operating-guidance) for account changes. [Official CLI reference](https://docs.approov.io/cli-tool-reference/)

---

## Role and Authentication

Every command requires an active role. Without one the CLI prints an account list
instead of executing. A password-protected role asks for its password in an interactive terminal,
and the session then lasts up to one hour. `approov role .` extends an active session to a full hour.
To give a coding agent its own role, see [agent CLI access](agent-cli-access.md).

```bash
# Assume a role (must be eval'd to export the env var)
eval $(approov role admin <account>)
eval $(approov role dev <account>)

# Show current identity
approov whoami
```

**Windows:** `approov role <role> <account>` does not select a role. Set `APPROOV_ROLE` to `<role>:<account>` directly:

```powershell
$env:APPROOV_ROLE = "admin:<account>"     # PowerShell (not set: in PowerShell set is Set-Variable)
```
```bat
set APPROOV_ROLE=admin:<account>
```

The second form is for Command Prompt only. See [Select the role on Windows](agent-cli-access.md#select-the-role-on-windows).

**Automation / CI (avoid interactive passwords):**
```bash
# Create an automation user (admin does this once)
approov users -add ci@your-org.com -automation -file ci.tok

# In CI pipeline:
export APPROOV_MANAGEMENT_TOKEN=$(cat ci.tok)
approov <any-command>   # no password prompt
```

In PowerShell, set the token with `$env:APPROOV_MANAGEMENT_TOKEN = Get-Content ci.tok -Raw`.


---

## All Commands

| Command | Purpose |
|---------|---------|
| `account` | View and manage account configuration |
| `api` | Manage API domains protected with Approov |
| `appattest` | Manage App Attest for iOS device validation |
| `appsigncert` | Manage app signing certificates |
| `customjwt` | Manage creation of JWTs with custom payload |
| `device` | Manage device-specific policies and state |
| `devicecheck` | Manage DeviceCheck for iOS device authenticity |
| `forcefail` | Manage devices/app versions that always fail |
| `forcepass` | Manage devices/dev keys that always pass |
| `init` | Initialize the CLI tool |
| `installattrs` | Manage signing keys for install attribute tokens |
| `keyset` | Manage keys for signing/encrypting Approov tokens |
| `metrics` | Navigate to Approov metrics graphs |
| `monitoring` | Manage monitoring emails and API health checks |
| `password` | Set and reset passwords |
| `pin` | Manage TLS pinning for API domains |
| `playintegrity` | Manage Play Integrity for Android |
| `policy` | Manage the security policy |
| `registration` | Manage app registrations |
| `role` | Select the role for subsequent commands |
| `sdk` | Get SDK packages and config strings |
| `secret` | Manage the account symmetric secret |
| `secrules` | Manage security rules versions |
| `secstrings` | Manage secure strings (only available to passing apps) |
| `support` | Contact Approov support |
| `token` | Check tokens or generate examples |
| `users` | Issue and revoke account access |
| `web` | Manage web integrations |
| `whoami` | Show current role information |

---

## account

```
-getInfo              get the account information
-setDisplayName       sets the display name for the account
```

---

## api

```
-add <domain>         adds an API with the given domain
-allowWeb             allows an added API to be used with web protection
-check                check the API domains and their pins
-getAll <file>        gets all API configurations to a JSON file
-getWildcardMode      shows if wildcard token generation is on or off
-jwe                  makes an added API use encrypted Approov tokens
-keySetKID <kid>      makes an added API use the specified key ID from the keyset
-list                 list the API domains
-noApproovToken       indicates domain does not need an Approov token
-pinType <type>       sets pin type: matching, local, remote, or none
-port <port>          sets the port for probing if not 443
-remove <domain>      removes API with the given domain
-setAll <file>        sets all API configurations from a JSON file
-setWildcardMode      sets wildcard token generation to on or off
```

**Common usage:**
```bash
approov api -list
approov api -check
# New hostname only, after confirming the key and account:
approov api -add api.example.com -keySetKID <kid>
```

Re-adding a host replaces its configuration. Follow [API setup](setup.md#33-generate-a-signing-key-and-register-the-api) and [proxy testing](dev-mode.md#55-add-a-proxy-charles--proxyman--mitmproxy) before changing pins. An empty explicit pin list can still use Managed Trust Roots.

---

## appattest (iOS App Attest)

```
-addAuthKey <file>          adds AuthKey_*.p8 file to enable fraud checks
-addTeamID <id>             specifies team ID to enable AppAttest
-get                        gets the AppAttest configuration
-remove                     disables AppAttest
-removeAuthKey              removes auth key (disables fraud checks)
-setAssertionPeriod <n>     max period between assertions in hours, or 'always'
-setMaxRisk <n>             max risk metric for a fraud lookup
-setRateLimit <n>           max new attestations per hour, or 'unlimited'
```

---

## appsigncert

```
-add <file>           adds public signing cert (.der/.cer/.pem/.keystore/.jks)
-alias <alias>        key alias when adding a JKS .keystore/.jks file
-autoReg              marks cert as auto-registering
-dev                  marks cert as used for development
-label <text>         optional label
-list                 list added signing certificates
-remove <fingerprint> remove cert with the given fingerprint
-storePassword <pw>   optional password for .keystore/.jks
```

**Common usage:**
```bash
approov appsigncert -list
approov appsigncert -add signing.cer -label "Play Store"
approov appsigncert -add release.keystore -alias key0 -storePassword changeit
```

---

## customjwt

```
-clearKeySetKID       clears any keyset KID
-get                  gets the custom JWT configuration
-keySetKID <kid>      provides the key ID from the keyset
-setDisabled          disables the custom JWT feature
-setEnabled           enables the custom JWT feature
```

---

## device

```
-add <id>             adds device by ID (or 'latest' for most recent)
-clear                clear new-install/filtered device info or recent fetch IDs
-clearDeviceState     clear the persisted state for all devices
-configOptions <opts> sets comma-separated config options for the device
-getFetches <type>    get device IDs of recent token fetches (timed or untimed)
-getInfo <id>         get latest info from device; new-install or filtered also valid
-label <text>         sets a label for the device
-list                 list the devices
-pinMode <mode>       sets pinning mode: pin (default), unpin, block, blockAll
-policy <policy>      sets device security policy <rules>,<rejection>,<annotation>
-probeURL <url>       sets a probe URL checked on each token fetch
-remove <id>          remove the device
-removeMatching <val> remove devices matching a user name or label
```

---

## devicecheck (iOS DeviceCheck)

```
-addAuthKey <file>    adds AuthKey_*.p8 file
-banBit <bit>         bit that bans the device: none (default), bit0, bit1, both
-dev                  use Apple development API instead of production
-expiry <duration>    expiry for DeviceCheck info (e.g. 3m, default 12m)
-get                  gets the DeviceCheck configuration
-remove               removes the DeviceCheck configuration
-teamID <id>          team identifier (required with -addAuthKey)
```

---

## forcefail

```
-addApp <package>      adds app by package/bundle name (requires -appVersion)
-addDevice <id>        adds device ID to force-fail
-appVersion <ver>      specifies the version for -addApp or -removeApp
-listApps              list app versions forced to fail
-listDevices           list device IDs forced to fail
-removeApp <package>   removes app from force-fail (requires -appVersion)
-removeDevice <id>     removes device from force-fail
```

**Common usage:**
```bash
approov forcefail -addDevice <device-id>
approov forcefail -listDevices
approov forcefail -removeDevice <device-id>
approov forcefail -addApp com.example.app -appVersion 1.2.3
```

---

## forcepass

```
-addDevice <id>        adds device ID to force-pass (or 'latest' for most recent)
-changeDevKey          change the development key
-getDevKey             get the current development key
-listDevices           list device IDs forced to pass
-removeDevice <id>     remove device from force-pass
```

**Common usage:**
```bash
approov forcepass -getDevKey                  # get the dev key (created on first use)
approov forcepass -addDevice <device-id>      # force-pass a device (max 100: a new one removes the oldest)
approov forcepass -listDevices
approov forcepass -removeDevice <device-id>
```

---

## init

```bash
approov init <account-name> <onboarding-code> [<domain>]   # install a role from an onboarding email
approov init <account-name> <email> [<domain>]             # request a new onboarding code (asks for the recovery PIN)
approov init <management-token-path>                       # install a role from a management token file
approov init remove-all                                    # remove all installed roles from this machine
```

---

## installattrs

```
-add <algo>        adds a new key (HS256, HS384, HS512, RS256..RS512, PS256..PS512, ES256..ES512)
-genExample <file> generate an example install attrs token from payload file
-getJWKS <file>    writes JWKS with private keys to file
-getPEM <file>     writes PEM private key for -kid to file
-import <file>     import a private key JWK from file
-keyLength <n>     key length override for RSA or symmetric keys
-kid <id>          specifies key ID (with -add, -getPEM, -remove, -genExample)
-list              list all current keys
-remove            remove the key specified by -kid
-verify <token>    verifies the given install attrs token
```

---

## keyset

```
-add <algo>        adds a new key (HS256..HS512, RS256..RS512, PS256..PS512, ES256..ES512, A256GCMKW)
-getJWKS <file>    writes JWKS (public keys only) to file
-getJWKSURI        gets the JWKS URI enablement policy
-getPEM <file>     writes PEM (public key only) for -kid to file
-import <file>     import a private key JWK from file
-keyLength <n>     key length override for RSA or symmetric keys
-kid <id>          specifies key ID (with -add, -getPEM, -remove)
-list              list all current keys in the keyset
-remove            remove the key specified by -kid
-setJWKSURI <val>  sets the JWKS URI enablement policy: on or off
-type <val>        'pass' (default) or 'fail': which keyset for -getJWKS/-getPEM
```

**Common usage:**
```bash
approov keyset -add ES256 -kid my-key       # generate new signing key
approov keyset -list
approov keyset -getJWKS jwks.json           # export public keys for backend
approov keyset -getPEM pubkey.pem -kid my-key
```

---

## metrics

```
-url <url>              open the given metrics URL (paste a link shared from Grafana)
```

```bash
approov metrics    # open the Approov metrics graphs in the browser
```

---

## monitoring

Use the [environment-specific procedure](monitoring.md) with an admin. Routine mail stays off for dedicated POC accounts. Production requires a delivery test and acknowledgement before release, then both failure thresholds before enforcement.

```
-add <email>                    adds a monitoring email recipient
-addAPI <domain>                add continuous monitoring for the given API domain
-addAlert <email>               sets one alert-only address for API and elevated failure alerts
-get                            gets the monitoring configuration
-getHealthCheckURL              gets the account health check API URL
-port <port>                    port for -addAPI if not 443
-refreshMetricsLink             revokes old metrics links and creates a new one
-remove <email>                 removes a monitoring email recipient
-removeAPI <domain>             remove continuous monitoring for a domain
-removeAlert                    removes the alert-only address, leaving regular recipients
-removeFailureMonitoring        removes elevated failure monitoring
-resumeAPINotifications         resumes notifications from continuous API monitoring
-resumeFailureNotifications     resumes notifications from elevated failure monitoring
-selectDailySummary             select daily summaries
-selectMonthlySummary           select monthly summaries only (default)
-sendTestEmail                  sends a test email to all monitoring/alert recipients
-setEmergencyContact <info>     set the emergency contact for the account
-setFailureCountThreshold <n>   failure count threshold (use with -setFailurePercentageThreshold)
-setFailurePercentageThreshold <n>  failure % threshold for elevated failure monitoring
```

---

## password

```
-clearWithCode <code>   clear password for current user role given a reset code
-sendCode               send a password reset code to the current user role's email
-setWithCode <code>     set a password given a reset code
```

---

## pin

```
-add <pin>              adds the specified pin
-addLeafPin <type>      adds leaf cert public key pin (matching, local, or remote)
-api <domain>           specify the API domain
-forceApplyPins         force pins to be applied by all apps
-getCertChainPins       gets the public key pins
-getCertPin <cert>      gets the public key pin for a base64-encoded PEM cert
-getLeafPin <type>      gets leaf cert public key pin (matching, local, or remote)
-getManagedTrustRoots   gets the managed trust roots policy
-getPinningTestURL      gets the URL used for pinning tests
-list                   list the pins
-port <port>            port to probe if not 443 (for -getLeafPin or -getCertChainPins)
-remove <pin>           removes the specified pin
-removePinningTestURL   removes the pinning test URL
-setManagedTrustRoots   sets managed trust roots policy: on or off
-setPinningTestURL <url> sets the pinning test URL
```

**Common usage:**
```bash
approov pin -getManagedTrustRoots          # check if ManagedTrustRoots is enabled
approov pin -list                          # list all pins
approov pin -setManagedTrustRoots on       # enable (recommended for production)
```

---

## playintegrity (Android Play Integrity)

```
-addCredentials <file>          Google credentials file for Play Integrity API
-clearCloudProjectNumber        removes explicit cloud project number
-clearRequireAppIntegrity       removes app integrity verdict requirements
-clearRequireAppLicensing       removes app licensing verdict requirements
-clearRequireDeviceIntegrity    removes device integrity verdict requirements
-get                            gets the PlayIntegrity configuration
-remove                         disables PlayIntegrity
-setCloudProjectNumber <n>      sets explicit Google cloud project number
-setRateLimit <n>               max new attestations per hour, or 'unlimited'
-setRecheckPeriod <n>           hours before Play Integrity recheck required, or 'never'
-setRequireAppCert <val>        app certificate checking: on or off
-setRequireAppIntegrity <vals>  '|' separated list of acceptable app integrity verdicts
-setRequireAppLicensing <vals>  '|' separated list of acceptable app licensing verdicts
-setRequireDeviceIntegrity <vals> '|' separated list of acceptable device integrity verdicts
```

---

## policy

```
-addAnnotateFlag <flag>     adds flag to be annotated for custom annotation policy
-addOptionFlag <flag>       adds option flag for custom rejection policy
-addRejectFlag <flag>       adds flag causing rejection (e.g. rooted, frida, emulator)
-get                        gets the security policy
-getARC                     gets the ARC policy
-getARCFlagMappings <file>  gets global ARC flag mappings to file
-getAudience                gets the token audience policy
-getIPTracking              gets the IP tracking policy
-getInstallPubKey           gets the installation public key policy
-getIssuedAt                gets the token issuedat policy
-getIssuer                  gets the token issuer policy
-getRejectionReasons        gets the rejection reasons visibility policy
-getSubject                 gets the token subject policy
-removeAnnotateFlag <flag>  removes flag from custom annotation policy
-removeOptionFlag <flag>    removes option flag for custom rejection policy
-removeRejectFlag <flag>    removes flag from causing rejection
-set <policy>               sets security policy <rules>,<rejection>,<annotation>
-setARC <val>               sets ARC inclusion: on or off
-setAudience <val>          sets token audience inclusion: on or off
-setIPTracking <val>        sets IP tracking: token, full, or none
-setInstallPubKey <val>     sets install public key inclusion: on or off
-setIssuedAt <val>          sets issuedat inclusion: on or off
-setIssuer <val>            sets issuer inclusion: on or off
-setRejectionReasons <val>  sets rejection reasons visibility: on or off
-setSubject <val>           sets subject inclusion: on or off
```

**Common usage:**
```bash
approov policy -get
# See developer mode for isolated test accounts. Save the original policy first.
approov policy -set <rules>,<rejection-policy>,<annotations>
approov policy -addRejectFlag rooted
approov policy -addRejectFlag frida
approov policy -removeRejectFlag rooted
```

---

## registration

```
-add <file>              adds registration from APK/AAB/IPA file
-addFromDevice <id>      adds registration based on app last run on device ID
-appex                   also register any .ipa app extensions
-bundletool <jar>        location of bundletool jar for Android .aab registrations
-checkSigType <apk>      checks the signature type for the given Android APK
-cloneTo <dir>           clone permanent registrations to accounts in dir (delegate .tok files)
-cloneToAccounts <list>  clone permanent registrations to comma-separated accounts
-cloneToAllDelegateAccounts  clone to all available delegate accounts
-expireAfter <duration>  temporary registration duration (e.g. 2d, 3h, 4h30m, 300s)
-libraryID <id>          specific SDK library ID to register against
-list                    list current app registrations
-playSigned              Android app is Google Play signed
-remove <id>             removes the specified app registration
-removeMatching <spec>   removes old registrations for an app: <app-name>,<age e.g. 90d>
-unversioned             registration is not app-version-specific
-updateExpiry <val>      update expiry of a registration (permanent or expireAfter value)
-versionName <name>      set version name of a registered app
-watchOS                 IPA registration is for a watchOS app embedded within it
```

**Common usage:**
```bash
approov registration -list
approov registration -add app.apk                   # exact directly distributed APK
approov registration -add app.ipa -unversioned       # iOS
approov registration -add app.apk -expireAfter 2d   # temporary (dev/staging)
approov registration -removeMatching com.example.app,90d  # clean old builds
```

---

## sdk

```
-accessedURLs            gets the list of URLs the SDK may access
-getClientPackage <file> writes the package (-packageID) to file
-getConfig <file>        writes extended SDK configuration to file
-getConfigOptions        gets the list of configuration options
-getConfigString         gets the SDK configuration string (→ ApproovService.initialize())
-getLibrary <path>       writes SDK library package (.aar for Android, .zip/.framework/.xcframework for iOS)
-libraryID <id>          specific SDK library ID
-list                    lists all available SDK versions
-packageID <id>          specific package ID (with -getClientPackage)
-setConfigOptions <opts> sets comma-separated list of configuration options
-simulator               get a simulator-compatible library for iOS/watchOS .zip/.framework
-watchOS                 get a watchOS SDK library
```

**Common usage:**
```bash
approov sdk -getConfigString         # get the config string for the app
approov sdk -list                    # identify the library that matches the build
approov sdk -getLibrary reference.aar -libraryID <android-library-id>
approov sdk -getConfig config.txt    # full SDK configuration with current pins
approov sdk -accessedURLs            # URLs to exclude from proxy
```

---

## secret

```
-change                 change account secret key to a new random value
-clearKeyID             clear the key ID
-forcePrintable         force change to use only printable characters
-get <form>             get account secret key in: base64, base64url, or raw
-getBackendConfig <file> gets all backend config values to file
-getJWK <file>          get a JWK (including account secret) to file
-getJWKS <file>         get a JWKS (including account secret) to file
-getKeyID               get the current key ID
-jwe                    get JWE secret (with -get, -getJWK, or -getJWKS)
-messageSigningKey <op> manage message signing key: change, clear, get-base64, get-base64url, get-raw
-plain                  output only the secret (with -get or -messageSigningKey get ops)
-setKeyID <id>          set the key ID
```

**Common usage:**
```bash
approov secret -getBackendConfig backend.json  # preferred: all backend keys, key IDs and ARC settings
approov secret -getJWKS backend-keys.json      # account secret only, as a JWKS
approov secret -messageSigningKey change     # rotate message signing key
```

---

## secrules

```
-get                       gets the security rules versions assigned to the account
-current                   with -set or -remove, change the current security rules versions
-list                      lists all available security rules versions
-new                       use with -set to specify new rather than current rules
-remove <name>             specifies the security rules to remove
-set <name>                specifies the security rules to set (with -version)
-setNewPercent <n>         % of devices that should use the new security rules version
-version <ver>             specifies the version (with -set)
```

---

## secstrings

```
-addKey <key>            adds a new predefined secure string with the given key name
-get                     gets the secure strings status
-predefinedValue <value> used with -addKey to provide the value
-removeKey <key>         removes a predefined secure string
-setDisabled             disables the secure strings feature
-setEnabled              enables the secure strings feature
```

Use [Secure Strings setup](failure-and-secure-strings.md#91-account-setup-admin-once) for a quoted test value, verification and separate cleanup. Removing a key or disabling the feature affects existing clients.

---

## token

```
-check <token>            check validity of an Approov token or loggable token
-genExample <domain>      generate an example token for the given API domain (check the generated expiry)
-genLongLived <spec>      generate a long-lived token: <issuer>,<duration e.g. 1y, 30d>
-setDataHashInToken <val> sets data to be hashed for an example token
-setFlags <flags>         sets device property flags for ARC (e.g. rooted,debug)
-setIPK <pem-file>        set IPK (Installation Public Key) in example token
-showArcInfoCurl          show curl command to decode an ARC
-showBackendConfigCurl    show curl command to get backend configuration
-showTokenInfoCurl        show curl command to get additional token information
-type <type>              type of example token: valid (default) or invalid
```

**Common usage:**
```bash
approov token -showTokenInfoCurl          # then run printed curl against your JWT
approov token -showArcInfoCurl            # inspect ARC claim
approov token -check <jwt>               # validate a specific token
approov token -genExample api.example.com  # generate a test token
```

---

## users

```
-add <email>            provide access to user (developer role by default)
-admin                  add user with admin role
-automation             create a new automation management token
-delegate               add user with delegate role
-expireAfter <duration> duration for access (e.g. 1y, 30d)
-file <path>            file to write getManagementToken output to
-getManagementToken <role-id>  gets the raw management token for a role ID
-list                   lists all user roles
-noPassword             add user without requiring a password
-pentest                add user with pentest role
-revoke <user>          revokes the given user access
-sendOnboardingTo <email>  sends onboarding email to an existing user
-userName <name>        name of the user being issued access
```

**Common usage:**
```bash
approov users -list
approov users -add dev@example.com                           # dev role (the default)
approov users -add admin@example.com -admin
approov users -add ci@example.com -automation -file ci.tok   # CI token
approov users -revoke dev-1234                               # role ID from users -list
```

---

## web

```
-fingerprint            browser fingerprinting integration
-hcaptcha               hCaptcha integration
-recaptcha              Google reCAPTCHA integration (v2 and v3)
-list                   show web integrations
-setRefreshTokenLifetime <s>  sets refresh token lifetime in seconds
-setTokenLifetime <s>         sets Approov token lifetime in seconds
```

---

## whoami

```bash
approov whoami    # shows role, account, user name, email, expiry
```

Example output:
```
admin: <admin service URL>
configuration: /Users/.../.approov
account: my-account
role: admin
ID: admin-1234
name: firstname.lastname
email: user@example.com
expiry: 2053-02-07 12:45:07
```

---

## Common Workflows

### POC / Initial Setup (admin)

Start with [first-time integration](../SKILL.md#first-time-integration). Read the account state before changing anything.

```bash
eval $(approov role admin <account>)
approov whoami
approov policy -get
approov api -list
approov keyset -list
approov pin -getManagedTrustRoots
approov sdk -getConfigString
```

Have the admin [turn routine POC email off](monitoring.md#poc-email-off). For a new API follow [keyset and domain setup](setup.md#33-generate-a-signing-key-and-register-the-api). Keep the normal policy and TLS checks unless the test requires a [specific development exception](dev-mode.md#5-developer-mode).

### Register App for Production (admin)

Choose [the registration for the distribution channel](setup.md#4-register-app-signing-certificates). Register an SDK-enabled IPA for TestFlight or the App Store. For Play App Signing use the public Play signing certificate. Check both lists before adding anything.

```bash
approov registration -list
approov appsigncert -list
```

### Developer Mode: Force-pass a Device (dev)

Use the ID of the [specific test device](dev-mode.md#53-force-pass-a-specific-device). Avoid combining a pass override and a development key. Check the existing list before adding a device and remove the test entry afterwards.

### Force-fail a Device for Testing (dev)

Follow [the force-fail procedure](dev-mode.md#54-force-fail-a-specific-device) on a dedicated device without pass overrides. Wait for fresh attestation before reading the verifier's result.

### Inspect a Token (dev)
```bash
eval $(approov role dev <account>)
approov token -showTokenInfoCurl          # run the printed curl with your JWT
approov token -showArcInfoCurl            # to inspect ARC claim
approov token -check <jwt>
```

### Check Account State (dev)
```bash
eval $(approov role dev <account>)
approov policy -get
approov api -list
approov secstrings -get
approov pin -getManagedTrustRoots
approov registration -list
```

### Backend Key Export (admin)
```bash
eval $(approov role admin <account>)
approov secret -getBackendConfig backend.json # sensitive, separate pass and fail keys
```

### CI/CD Automation Token Setup (admin, once)
```bash
eval $(approov role admin <account>)
approov users -add ci@example.com -automation -file ci.tok
# Store the token from ci.tok in your CI secret manager
# In CI:
# export APPROOV_MANAGEMENT_TOKEN=$(cat ci.tok)
# approov registration -add app.apk
```
