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

- [ ] Confirm the monitored directories configured for FIM.
- [ ] Make a harmless test file change and verify that Wazuh records it.
- [ ] Review SCA failures and select a small set of applicable, low-risk remediations.
- [ ] Check for Avast events in Windows Application logs and verify whether Wazuh already receives them.
- [ ] Document one alert investigation from signal through disposition.

## Update template

Copy this section for each lab session:

```markdown
## YYYY-MM-DD — Short milestone

### Goal
- 

### Work completed
- 

### Evidence / result
- 

### Issues and decisions
- 

### Next actions
- [ ] 
```

