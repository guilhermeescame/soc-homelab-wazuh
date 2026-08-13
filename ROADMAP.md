# Project Roadmap

The single reference for milestone status across the project. The [README](./README.md) covers the context behind the lab: architecture, technology choices, and goals.

## Project status

**Complete.** Three chapters, 25 milestones, everything validated: Core SOC Visibility (C1), Endpoint and Detection Engineering (C2), and Response and Automation (C3).

## How status is tracked

The model separates *installed* from *proven*. A milestone reaches **Validated** only after it meets its success criteria and I review the supporting evidence.

| Status | Meaning |
|---|---|
| Planned | Not started. |
| In Progress | Started, outcome not yet complete. |
| Implemented | Configured and running, formal validation still pending. |
| Partially Validated | Some expected results confirmed; success criteria not fully met. |
| Validated | Success criteria met and evidence reviewed. |
| Deferred | Belongs to a later chapter. |

## Chapter 1 – Core SOC Visibility

Goal: reliable telemetry from firewall, network, identity, and endpoints, centralized in Wazuh and validated through two investigation scenarios.

| ID | Milestone | Done when | Status |
|---|---|---|---|
| C1-01 | Project foundation and scope | Scope, boundaries, success criteria, and documentation approach reviewed and stored in the repository. | Validated |
| C1-02 | Infrastructure baseline | ESXi resources, virtual networking, VM inventory, IP plan, traffic paths, and known limitations documented and reviewed. | Validated |
| C1-03 | FortiGate segmentation baseline | Interfaces and firewall policies documented; allowed and denied traffic paths tested, logged, and supported by reviewed evidence. | Validated |
| C1-04 | Wazuh Agent onboarding | Active Directory, Windows 10, Debian, and Suricata report as active agents, each identified in Wazuh under the naming convention. | Validated |
| C1-05 | FortiGate telemetry integration | FortiGate syslog received, identified, and available for investigation in Wazuh. | Validated |
| C1-06 | Suricata sensor validation | Capture interface configured and Suricata recording controlled traffic in `eve.json`. | Validated |
| C1-07 | Suricata and Wazuh integration | Wazuh ingesting `eve.json` through the host agent and identifying the expected Suricata events. | Validated |
| C1-08 | UC-01: Network discovery | A controlled discovery test from Kali produces the expected Suricata and FortiGate telemetry. Evidence and a STAR-based investigation report reviewed. | Validated |
| C1-09 | UC-02: Authentication failures | Controlled authentication failures against Active Directory produce the expected Windows Security Events and Wazuh alerts. Evidence and a STAR-based investigation report reviewed. | Validated |
| C1-10 | Chapter 1 review and closure | Evidence sanitized, limitations and lessons learned recorded, chapter success criteria reviewed. | Validated |

## Chapter 2 – Endpoint and Detection Engineering

Goal: turn visibility into detection. Sysmon telemetry on the Windows endpoint, a custom rule validated against a controlled scenario, tuned against false positives, and mapped to MITRE ATT&CK.

| ID | Milestone | Done when | Status |
|---|---|---|---|
| C2-01 | Chapter scope and acceptance criteria | Scope, boundaries, success criteria, and the detection workflow reviewed and stored in the repository. | Validated |
| C2-02 | Sysmon deployment on Windows 10 | Sysmon running with a documented configuration; Wazuh receiving and identifying its events. | Validated |
| C2-03 | Sysmon telemetry validation | A controlled test event traced end to end and the endpoint's normal baseline behavior documented. | Validated |
| C2-04 | UC-03: Suspicious PowerShell execution | The controlled scenario produces the expected Sysmon telemetry in Wazuh. Evidence and a STAR-based investigation report reviewed. | Validated |
| C2-05 | Custom Wazuh detection rule | At least one custom rule alerting on the UC-03 activity; the rule committed with the reasoning behind its conditions. | Validated |
| C2-06 | False-positive review and tuning | The rule run against normal endpoint activity, false positives documented, and the tuning re-tested. | Validated |
| C2-07 | MITRE ATT&CK mapping | Each validated detection mapped to the technique it covers and to what it misses. | Validated |
| C2-08 | Chapter 2 review and closure | Evidence sanitized, limitations and lessons learned recorded, chapter success criteria reviewed. | Validated |

## Chapter 3 – Response and Automation

Goal: turn detection into action. Alert enrichment that separates known hosts from unknown ones, a small and reversible Active Response, controlled notifications, and the full cycle validated by re-running a Chapter 1 attack. The design decisions behind the milestones are in the [Chapter 3 Scope](./docs/14-chapter-3-scope.md).

| ID | Milestone | Done when | Status |
|---|---|---|---|
| C3-01 | Chapter scope and acceptance criteria | Scope, boundaries, success criteria, and the response workflow reviewed and stored in the repository. | Validated |
| C3-02 | CDB list enrichment | A list of known lab hosts on the manager and a child rule raising authentication failures from unknown sources; both behaviors tested with reviewed evidence. | Validated |
| C3-03 | Active Response on the domain controller | The `netsh` response triggering on the elevated rule only, blocking the offending source, and the timeout reversing it; block and reversal observed in a controlled test. | Validated |
| C3-04 | Discord notifications | Alerts at level 12 and above reaching Discord through a committed custom integration; notifications received for the elevated rule and for rule 100100. | Validated |
| C3-05 | Response safeguards | Operational risks and their mitigations documented and reviewed before UC-04 runs. | Validated |
| C3-06 | UC-04: Full response cycle | The UC-02 brute force re-run produces the elevated alert, the active block, the contained attack, the automatic reversal, and the notification, each step with evidence. STAR report reviewed. | Validated |
| C3-07 | Chapter 3 review and closure | Evidence sanitized, limitations and lessons learned recorded, chapter success criteria reviewed. | Validated |
