# Blue Team SOC Monitoring with Wazuh

**ITSimplera Institute — Internship Program · Batch 02 · Week 1 Task**
**Intern:** Diana Mikayelyan · **Role:** Blue Team Intern

## Objective

Deploy and configure a Wazuh SIEM environment to build a centralized security monitoring setup. This includes connecting a Windows and a Linux endpoint via the Wazuh Agent, configuring File Integrity Monitoring (FIM), and validating that security alerts are generated correctly.

## Lab Network

| Machine | IP Address | Role |
|---|---|---|
| Wazuh Manager (Ubuntu) | 192.168.200.10 | Manager, Indexer, Dashboard |
| Ubuntu Agent | 192.168.200.20 | Linux endpoint — `blueteam-linux-sentinel` |
| Windows Server 2022 | 192.168.200.30 | Windows endpoint — `win-server-30` |
| Kali Linux | 192.168.200.40 | Reserved for future exercises |

## What Was Done

1. **Deployed the Wazuh Manager** on Ubuntu and verified `wazuh-manager`, `wazuh-indexer`, and `wazuh-dashboard` services were active, with ports 1514, 1515, and 443 listening.
2. **Installed and registered the Wazuh Agent** on both a Linux (Ubuntu) and a Windows Server 2022 endpoint.
3. **Resolved a real version-mismatch issue**: the Windows agent was initially installed at v4.9.2 against a v4.14.7 Manager, which silently prevented it from staying connected. Fixed by uninstalling the old agent and reinstalling the matching version (transferred via RDP, since the lab network has no internet egress).
4. **Configured File Integrity Monitoring (FIM)** on both endpoints with a dedicated real-time monitored directory (`C:\FIM_Test` on Windows, `/fim_test` on Linux).
5. **Generated and verified alerts** for file **added**, **modified**, and **deleted** events on both machines, confirmed in the Wazuh dashboard's FIM view and the Discover/Events log.

## Contents

- `Wazuh_SOC_Documentation.docx` — full write-up with step-by-step details, configuration snippets, and all screenshots referenced below.
- `*.png` — supporting screenshots: Manager status, agent registration, the Windows version-mismatch fix, FIM configuration, and verified FIM alerts (added/modified/deleted) for both endpoints.

## Key Result
Both agents (`blueteam-linux-sentinel` and `win-server-30`) are registered, running Wazuh v4.14.7, and actively reporting File Integrity Monitoring events to the Manager — confirming a working, end-to-end SOC monitoring pipeline.
