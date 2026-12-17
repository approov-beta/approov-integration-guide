# Monitoring email by environment

| Account | Required outcome | Evidence |
| --- | --- | --- |
| Dedicated POC or development | Routine monitoring email off | No monitoring recipients or alert address |
| Production before release | Email enabled and tested | Operations and alert recipients confirm delivery, monitored API hosts checked |
| Production before blocking | Elevated failure alerts enabled too | Count and percentage thresholds verified against normal traffic |

Keep the production account separate from POC and development. The **account administrator** runs these commands. An agent provides instructions and records redacted results. Never use the POC removal procedure on a production or mixed-use account. If the environment is unclear, leave settings unchanged and record the owner and next check.

**Start each procedure by checking the target.** Match the account to the environment inventory and confirm the admin role. Review the existing recipients privately before changing them. Replace angle-bracket placeholders with actual values.

```bash
approov whoami
approov monitoring -get
```

Keep the emergency contact current in both environments. It lets Approov reach the team during a serious incident. If needed, set it with `approov monitoring -setEmergencyContact "<operations contact>"`. Changing email delivery does not change attestation policy, metrics, API checks, backend logging or enforcement.

## POC email off

New accounts can already send summaries and API alerts to the signup address. Intentional failures and proxy tests create noise. Turn routine mail off during setup, before testing.

1. If elevated failure monitoring is enabled, run `approov monitoring -removeFailureMonitoring` before removing recipients. CLI 3.6.0 hides thresholds when no recipients are configured. This alone leaves summaries and API alerts active.
2. If an alert recipient is present, run `approov monitoring -removeAlert`.
3. For **each** listed monitoring recipient, including the signup address, run `approov monitoring -remove <email>`. Skip entries already absent.
4. Run `approov monitoring -get` again. Expect `no monitoring emails configured` on CLI 3.6.0. The emergency contact may still appear. If a recipient remains, leave this check open. Verify again at POC handoff.

Keep metrics and backend observe mode available for diagnosis. Do not restore routine mail during proxy or policy cleanup. Selecting monthly summaries or removing one monitored domain will not silence the account.

## Production email on

Before release, agree who responds to alerts and who receives usage summaries. Check that any existing destinations still belong to the intended team. Confirm the out-of-hours emergency contact. Inspect the current settings first. Keep correct recipients and add only missing ones. There is one alert-only address. Coordinate any replacement with its owner. Run only the changes needed, then check the resulting configuration and API list.

```bash
approov monitoring -add <operations-email>
approov monitoring -addAlert <alerting-email>
approov monitoring -selectMonthlySummary
approov monitoring -get
approov api -list
```

Regular recipients receive summaries and monitoring alerts. The alert-only address excludes summaries. Use `-selectDailySummary` if the team wants daily updates too. Check each production hostname and port for API monitoring (`monitorPort` in CLI 3.6.0). For a missing public endpoint, use `approov monitoring -addAPI <hostname>` with `-port <port>` if needed, then recheck. Document an equivalent health check and owner for private endpoints that Approov cannot reach.

### Test delivery before release

1. Review the complete recipient list and notify the on-call team. The test goes to **all** monitoring and alert recipients and may open an incident.
2. The production admin runs `approov monitoring -sendTestEmail`.
3. Confirm receipt at each intended destination, including any downstream alerting system. Record environment, timestamp, receiving team, acknowledgement and response owner. Omit addresses and contact details from shared reports.
4. If delivery is unconfirmed, mark release readiness **Pending**. Check spelling, spam filtering, distribution lists and alert routing. Correct the issue and repeat the test. A successful CLI exit alone does not establish delivery.

Retest after recipient or routing changes. This test checks delivery only. Verify API monitoring and failure thresholds separately.

### Enable failure alerts before blocking

Elevated attestation failure alerts are off by default. During the first production release in observe mode, measure normal traffic and failures over representative 15-minute intervals. Include peaks and quiet periods. Have the owner select both a minimum failure count and a percentage that warrant investigation. Keep this check pending until a baseline exists.

```bash
approov monitoring -setFailureCountThreshold <count> -setFailurePercentageThreshold <percentage>
approov monitoring -get
```

Use a positive integer count and an integer percentage from 0 to 100. Confirm elevated failure monitoring is enabled and both values match the agreed settings. Both thresholds apply in the same 15-minute window. Review failures alongside backend verdicts and app versions. Requests that never reach attestation, including older clients, need separate backend monitoring.

See [Approov service monitoring](https://docs.approov.io/operations/service-monitoring/) for recipient management, notification intervals and API checks.
