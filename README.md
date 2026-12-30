# Wazuh Home SOC Lab

A small defensive monitoring lab built on a personal PC. The project documents the setup, telemetry validation, alert triage, and planned integrations in a safe, reproducible way.

## Lab architecture

```mermaid
flowchart LR
  W[Windows 11 Pro endpoint<br/>Wazuh agent] -->|encrypted agent connection| M[Ubuntu Server VM<br/>Wazuh manager]
  M --> I[Wazuh indexer]
  I --> D[Wazuh dashboard]
  D --> A[Analyst: triage, SCA, FIM]
```

The Wazuh indexer is the search and analytics backend for this deployment, so a separate OpenSearch node is not part of the current lab.

## Current implementation

- **Hypervisor:** VMware Workstation
- **Wazuh server:** Ubuntu Server VM, Wazuh all-in-one deployment
- **Monitored endpoint:** Windows 11 Pro with a Wazuh agent
- **Initial validation:** agent reports Active; endpoint inventory and Security Configuration Assessment (SCA) data are visible

## Findings and limitations

- An initial SCA snapshot reported 124 passed, 349 failed, and 9 not applicable checks. The selected policy is named **CIS Microsoft Windows 11 Enterprise Benchmark v3.0.0**, while the endpoint is Windows 11 Pro. Applicability must be reviewed before remediation; the score is not an infection indicator.
- One Windows Event ID 4625 was reviewed. It was a failed network logon attempt for the disabled Guest account, and the source address mapped to the monitored endpoint itself. This single event does not establish malicious activity or identify the process that initiated it.
- Avast telemetry collection has not yet been validated. The lab will first check Windows Event Viewer and then add a Wazuh log source only if needed.

## Progress

See [PROGRESS.md](PROGRESS.md) for completed tasks and the next work items.

## Safety and privacy

- This lab monitors systems owned or authorized by the operator.
- No passwords, enrollment tokens, private IP addresses, raw logs, VM disks, or screenshots are stored in this repository.
- Findings are described with scope and uncertainty; a failed baseline check is not treated as proof of compromise.

## Next milestones

1. Validate File Integrity Monitoring (FIM) with a harmless file change in a configured monitored directory.
2. Review SCA checks for applicability to Windows 11 Pro and remediate selected items one at a time.
3. Validate Windows event collection and document a repeatable alert-triage workflow.
4. Test Avast event visibility, then document the Wazuh collection configuration if required.
5. Add endpoint visibility and network telemetry integrations in stages.

