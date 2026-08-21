# \# Home SOC Lab: Threat Detection \& Investigation with Wazuh

# 

# \## Overview

# 

# Built a hands-on Security Operations Center (SOC) lab to develop practical skills in security monitoring, centralized log collection, threat detection, alert triage, and incident investigation.

# 

# The lab uses a virtualized environment consisting of Kali Linux, Windows Enterprise, and Ubuntu Server running Wazuh. Controlled attack simulations were performed against the Windows endpoint, with security telemetry collected and analyzed through Wazuh.

# 

# \---

# 

# \## Objectives

# 

# \* Build a functional home SOC environment using free and open-source tools.

# \* Deploy and configure Wazuh for centralized security monitoring.

# \* Monitor a Windows endpoint using the Wazuh Agent and Sysmon.

# \* Generate security events through controlled attack simulations.

# \* Detect and investigate suspicious authentication and system activity.

# \* Analyze security logs and correlate events.

# \* Map observed activity to the MITRE ATT\&CK framework.

# \* Develop and test custom detection logic.

# \* Document the complete SOC workflow and investigation findings.

# 

# \---

# 

# \## Lab Architecture

# 

# The lab consists of three primary virtual machines:

# 

# | System             | Role       | Purpose                               |

# | ------------------ | ---------- | ------------------------------------- |

# | Kali Linux         | Attacker   | Controlled attack simulation          |

# | Windows Enterprise | Endpoint   | Monitored security target             |

# | Ubuntu Server      | SOC Server | Wazuh Manager and security monitoring |

# 

# \### Security Monitoring Flow

# 

# ```text

# Kali Linux

# &#x20;   │

# &#x20;   │ Controlled Attack Simulation

# &#x20;   ▼

# Windows Enterprise

# &#x20;   │

# &#x20;   ├── Windows Event Logs

# &#x20;   ├── Sysmon Telemetry

# &#x20;   └── Wazuh Agent

# &#x20;           │

# &#x20;           ▼

# &#x20;     Ubuntu Server

# &#x20;           │

# &#x20;           ▼

# &#x20;     Wazuh Manager

# &#x20;           │

# &#x20;           ▼

# &#x20;     Wazuh Dashboard

# &#x20;           │

# &#x20;           ▼

# &#x20;      SOC Investigation

# ```

# 

# > Architecture diagram: `architecture/soc-architecture.png`

# 

# \---

# 

# \## Technologies \& Tools

# 

# \* \*\*Wazuh\*\* — SIEM/XDR and centralized security monitoring

# \* \*\*Sysmon\*\* — Windows system and process telemetry

# \* \*\*Windows Enterprise\*\* — monitored endpoint

# \* \*\*Ubuntu Server\*\* — Wazuh server

# \* \*\*Kali Linux\*\* — attack simulation

# \* \*\*VirtualBox\*\* — virtualization platform

# \* \*\*Hydra\*\* — controlled authentication attack simulation

# \* \*\*MITRE ATT\&CK\*\* — adversary behavior and technique mapping

# 

# \---

# 

# \## SOC Workflow

# 

# The project follows a simplified SOC investigation lifecycle:

# 

# ```text

# Attack Simulation

# &#x20;      ↓

# Log Generation

# &#x20;      ↓

# Log Collection

# &#x20;      ↓

# Alert Detection

# &#x20;      ↓

# Alert Triage

# &#x20;      ↓

# Event Investigation

# &#x20;      ↓

# MITRE ATT\&CK Mapping

# &#x20;      ↓

# Incident Assessment

# &#x20;      ↓

# Detection / Mitigation

# &#x20;      ↓

# Documentation

# ```

# 

# \---

# 

# \## Attack Simulations

# 

# Controlled security testing was performed against the Windows endpoint from Kali Linux.

# 

# \### RDP Brute-Force Simulation

# 

# A controlled RDP authentication attack was simulated against the Windows endpoint to generate repeated failed authentication events.

# 

# The resulting Windows security events were collected by the Wazuh Agent and analyzed through the Wazuh platform.

# 

# Detailed methodology:

# 

# `attacks/rdp-bruteforce.md`

# 

# \---

# 

# \## Detection \& Investigation

# 

# Security events generated during the simulations were investigated using Wazuh.

# 

# The investigation process included:

# 

# \* Identifying the source and destination systems.

# \* Reviewing authentication events.

# \* Examining timestamps and event frequency.

# \* Identifying affected accounts.

# \* Correlating related security events.

# \* Determining whether activity represented malicious behavior.

# \* Mapping relevant activity to MITRE ATT\&CK.

# \* Documenting investigation findings and recommended response actions.

# 

# Detailed investigations:

# 

# `investigations/`

# 

# \---

# 

# \## Detection Engineering

# 

# Custom detection logic was developed to improve identification of suspicious activity within the lab environment.

# 

# Detection rules and configuration:

# 

# `detection-rules/`

# 

# \---

# 

# \## Evidence

# 

# Screenshots and supporting evidence from the lab are stored in:

# 

# `screenshots/`

# 

# Evidence includes:

# 

# \* Wazuh dashboard

# \* Active Windows agent

# \* Security alerts

# \* Attack activity

# \* Investigation results

# 

# \---

# 

# \## Incident Reports

# 

# Investigation findings and incident documentation are stored in:

# 

# `reports/`

# 

# Each report documents the observed activity, investigation process, findings, and recommended response.

# 

# \---

# 

# \## Key Skills Demonstrated

# 

# \* SIEM deployment and configuration

# \* Endpoint monitoring

# \* Windows security event analysis

# \* Sysmon telemetry analysis

# \* Log collection and correlation

# \* Alert triage

# \* Threat detection

# \* Incident investigation

# \* MITRE ATT\&CK mapping

# \* Basic detection engineering

# \* Linux administration

# \* Windows administration

# \* Network troubleshooting

# \* Security documentation

# 

# \---

# 

# \## Project Outcome

# 

# This project provided hands-on experience with the core SOC workflow:

# 

# \*\*Detect → Triage → Investigate → Correlate → Map → Respond → Document\*\*

# 

# The lab was built entirely using free tools and virtual machines, providing a controlled environment for practicing defensive cybersecurity techniques.

# 

# \---

# 

# \## Future Improvements

# 

# \* Add additional Windows endpoints.

# \* Integrate Linux endpoint monitoring.

# \* Develop additional custom Wazuh detection rules.

# \* Simulate additional attack techniques.

# \* Implement automated response actions.

# \* Expand MITRE ATT\&CK coverage.

# \* Develop more detailed incident-response playbooks.

# 

# \---

# 

# \## Disclaimer

# 

# All attack simulations and security testing performed in this project were conducted against systems owned and controlled within an isolated personal laboratory environment for educational and defensive-security purposes.



