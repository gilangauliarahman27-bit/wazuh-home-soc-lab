# Lab progress

## 2026-12-25 — Initial Wazuh deployment

### Completed

- Deployed Wazuh all-in-one in an Ubuntu Server virtual machine.
- Enrolled a Windows 11 Pro endpoint (documented here as `windows-endpoint-01`).
- Confirmed the endpoint is Active and that system inventory and SCA results are available.
- Reviewed one Event ID 4625 for a failed network logon to the disabled Guest account. The source resolved to the endpoint itself; no compromise was confirmed.
- Revoked the exposed enrollment token and replaced it before continuing agent enrollment.

### SCA snapshot

| Result | Checks |
| --- | ---: |
| Passed | 124 |
| Failed | 349 |
| Not applicable | 9 |

The selected benchmark is the CIS Windows 11 Enterprise benchmark, but the endpoint runs Windows 11 Pro. Validate check applicability before changing endpoint settings.

### Next actions

- [x] Confirm the monitored directories configured for FIM.
- [ ] Make a harmless test file change and verify that Wazuh records it.
- [ ] Review SCA failures and select a small set of applicable, low-risk remediations.
- [ ] Check for Avast events in Windows Application logs and verify whether Wazuh already receives them.
- [ ] Document one alert investigation from signal through disposition.

## Task notes

Use one note block for each task. Add the actual date when you work on it, then update the checkbox above when the task is complete.

```markdown
## 2026-12-30 — Confirm FIM monitored directories

### Goal
- Identify which Windows folders the Wazuh agent currently monitors for file changes.

### Work completed
- Reviewed the Wazuh File Integrity Monitoring dashboard and its monitored-directories list for agent Tama (001).

### Evidence / result
- The dashboard lists these six monitored paths:
  - `C:\ProgramData\Microsoft\Windows\Start Menu\Programs\Startup`
  - `C:\Windows`
  - `C:\Windows\System32`
  - `C:\Windows\System32\drivers\etc`
  - `C:\Windows\System32\Wbem`
  - `C:\Windows\System32\WindowsPowerShell\v1.0`
- FIM Inventory showed 38 file records. The Findings tab reported no file changes for this agent in the selected last-24-hours window.

### Issues and decisions
- The empty Findings view means no changes were found in the selected time range; it does not test whether a new change will be detected.

### Next actions
- [ ] Make a harmless test file change inside one monitored directory and verify that Wazuh records it.
```

```markdown
## YYYY-MM-DD — Validate FIM event collection

### Goal
- Make a harmless change in a configured monitored directory and confirm Wazuh records it.

### Work completed
- Not started.

### Evidence / result
- Not recorded yet.

### Issues and decisions
- Not recorded yet.

### Next actions
- [ ] Create or edit a plain text test file in a monitored directory, then verify the event in Wazuh.
```

```markdown
## YYYY-MM-DD — Review applicable SCA remediations

### Goal
- Review failed checks and choose a small, low-risk set that applies to this Windows 11 Pro endpoint.

### Work completed
- Not started.

### Evidence / result
- Not recorded yet.

### Issues and decisions
- The current policy is named for Windows 11 Enterprise; verify applicability before changing settings.

### Next actions
- [ ] Inspect failed checks, validate each setting's applicability, and select a small remediation set.
```

```markdown
## YYYY-MM-DD — Check Avast event visibility

### Goal
- Determine whether Avast events are present in Windows Application logs and arrive in Wazuh.

### Work completed
- Not started.

### Evidence / result
- Not recorded yet.

### Issues and decisions
- No Avast-specific Wazuh collection has been validated yet.

### Next actions
- [ ] Run a normal Avast scan, inspect Windows Application events, then look for corresponding events in Wazuh.
```

```markdown
## YYYY-MM-DD — Document a Windows logon alert investigation

### Goal
- Record one alert investigation from initial signal through triage and disposition.

### Work completed
- Reviewed one Event ID 4625 for a failed network logon to the disabled Guest account; the source resolved to the monitored endpoint itself.

### Evidence / result
- The event reports a failed authentication attempt. No successful Guest logon or compromise was confirmed. Raw logs and private IP addresses are intentionally omitted.

### Issues and decisions
- One event does not establish brute force or identify the initiating process. Keep Guest disabled and monitor for recurrence.

### Next actions
- [ ] Add a concise, sanitized timeline and final disposition to the portfolio notes.
```
