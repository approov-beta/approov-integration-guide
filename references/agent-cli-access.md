# Give a coding agent account access through the CLI

A coding agent reads account state the same way a developer does. It runs the `approov` CLI, which calls the Approov admin API with the credentials of an installed user role. The agent needs no other server or integration. Give the agent its own `dev` role, so you can limit its lifetime and revoke it without affecting anyone else.

**Never on a production account.** The agent uses its `dev` role on a development or POC account only. For a production account, the agent writes the commands for the account owner to run. When a command that the agent ran or proposed changes something on any account, the agent tells the owner what changed. See [From POC to production, P5](production-path.md#p5-account-access-for-production).

Before selecting a role, check whether `APPROOV_MANAGEMENT_TOKEN` is set without printing its value. An [automation token](https://docs.approov.io/operations/automated-approov-cli/) overrides the selected role. If one is present, use a clean session with only the intended non-production credentials before running any Approov command.

The official [account management reference](https://docs.approov.io/cli-tool-reference/account-management/) and [user management guide](https://docs.approov.io/operations/user-management/) describe the role and user commands.

## What the `dev` role allows

The `dev` role is the default developer role. It is **not read-only**. It can make the day-to-day changes of app development, for example add an API domain, add an app registration, or add a device to force-pass. It cannot do the operations that the docs reserve for `admin`. For example, it cannot change the account security policy, remove or change API domains and pins, manage user roles, or read the account secret.

The agent therefore runs only read commands on its own. It asks the user before any command that changes the account (see [What the agent runs](#what-the-agent-runs)).

## Set up the role

The commands below use the macOS and Linux form, `eval $(approov role <role> <account>)`. On Windows, set the role as described in [Select the role on Windows](#select-the-role-on-windows).

1. An account admin adds a user for the agent. The role is `dev` by default. Use an email address that the developer who runs the agent can read, because the onboarding code goes to that address. Set a lifetime with `-expireAfter`.

   ```bash
   eval $(approov role admin <account>)
   approov users -add <developer-email> -userName 'coding-agent' -expireAfter 30d
   ```

2. The developer installs the role on the machine that runs the agent, with the onboarding code from the `Approov Onboarding` email. Keep the recovery PIN that `approov init` shows. Set a password when the CLI asks for one.

   ```bash
   approov init <account-name> <onboarding-code>
   ```

3. The developer checks the role.

   ```bash
   eval $(approov role dev <account>)
   approov whoami      # account, role, user name and expiry
   ```

Create this role on a development or POC account only, never on the production account.

## Unlock the role for the agent

The CLI reads the role password from an interactive terminal. An agent's shell is not interactive, so the agent cannot type the password.

1. In a terminal, the developer selects the role and runs one command. Type the password when the CLI asks for it.

   ```bash
   eval $(approov role dev <account>)
   approov api -list
   ```

2. The agent then selects the role at the start of each command, because each agent command can run in a new shell.

   ```bash
   eval $(approov role dev <account>) && approov policy -get
   ```

A password-protected session lasts up to one hour. `approov role .` extends an active session for the current role to a full hour. When the session ends, the developer unlocks the role again.

### Select the role on Windows

On Windows, `approov role <role> <account>` does not select a role. Set the `APPROOV_ROLE` environment variable directly to `<role>:<account>`, with the syntax of the shell that you use. A wrong form gives no error, so check the result with `approov whoami`.

| Shell | Select the `dev` role | One agent command |
|---|---|---|
| PowerShell | `$env:APPROOV_ROLE = "dev:<account>"` | `$env:APPROOV_ROLE = "dev:<account>"; approov policy -get` |
| Command Prompt (`cmd.exe`) | `set APPROOV_ROLE=dev:<account>` | `set APPROOV_ROLE=dev:<account>&& approov policy -get` |
| Git Bash | `export APPROOV_ROLE=dev:<account>` | `APPROOV_ROLE=dev:<account> approov policy -get` |

> **Do not use `set` in PowerShell.** `approov role` on Windows lists the Command Prompt form,
> `set APPROOV_ROLE=...`. In PowerShell, `set` is an alias for `Set-Variable`, so the line makes a
> PowerShell variable and the environment variable stays unset. The CLI then has no active role.
> Use `$env:APPROOV_ROLE` in PowerShell.

`approov role .` extends the session on Windows too.

`approov users -add ... -noPassword` creates a role with no password, so the agent never stops at a prompt. Then the role files on that machine are the only protection. Use it only with a short `-expireAfter`, and revoke the role when the work ends.

## What the agent runs

| Kind | Commands | Rule |
|---|---|---|
| Read, safe to run | `approov whoami`, `account -getInfo`, `api -list`, `api -check`, `api -getAll <file>`, `api -getWildcardMode`, `pin -api <domain> -list`, `pin -getManagedTrustRoots`, `policy -get`, `registration -list`, `appsigncert -list`, `forcepass -listDevices`, `forcefail -listDevices`, `device -list`, `device -getInfo <id>`, `secstrings -get`, `keyset -list`, `sdk -getConfigString`, `token -check <token>` | The agent runs these without asking. |
| Sensitive output or possible creation | `forcepass -getDevKey`, `token -genExample <domain>` | Retrieving a development key can create one on first use. It relaxes attestation for builds that supply it. Treat example tokens as credentials until expiry. Ask first, use test domains only, and never write the value into chat, logs or source control. |
| Changes the account | for example `api -add`, `registration -add`, `registration -remove`, `device -add`, `device -remove`, `forcepass -addDevice`, `forcefail -addDevice`, `pin -add`, `pin -remove`, `appsigncert -add`, `sdk -setConfigOptions` | The agent states the account, the command and its effect, and runs it only after the user agrees. |
| Needs `admin` | for example `secret` (including `-getBackendConfig`), `users`, `policy -set`, `api -remove`, `keyset -getJWKS`, [monitoring checks, changes and test email](monitoring.md) | The `dev` role cannot run these. The agent gives the command to the user, and the user runs it with an `admin` role. |

Check the role that each option needs in the official [CLI reference](https://docs.approov.io/cli-tool-reference/) before you rely on this table.

## Remove access

```bash
eval $(approov role admin <account>)
approov users -list                 # find the role ID, for example dev-1234
approov users -revoke <role-id>     # type YES to confirm
```

Revocation can take up to 30 seconds. After that, each command with the revoked role fails with `ERROR: access is revoked`.
