# SOC-Incident-Casebook


# 🛡️ Enterprise SOC Casebook & Incident Triage Log
**Nawaf “ZeroTrace” Hamdhi**  
*SOC Analyst | Threat Detection & Incident Response*  
📧 [nawafalhamthi10@gmail.com](mailto:nawafalhamthi10@gmail.com) | 🌐 [LinkedIn](https://www.linkedin.com/in/nawaf-hamdhi) | 💻 GitHub: `R00t-Reaper`

---

## 📈 Operational Performance Dashboard

This repository contains the real-time incident responses and alert triage metrics compiled during my deployment across **23 active enterprise threat simulations** via Let'sDefend[span_4](start_span)[span_4](end_span). Every investigation was conducted under strict Service Level Agreements (SLAs), verifying tactical agility and precise remediation tracking[span_5](start_span)[span_5](end_span).

| Operational Metric | Key Performance Indicator (KPI) | Target Status |
| :--- | :--- | :--- |
| **Total Alerts Triaged** | 23 Live Incidents[span_6](start_span)[span_6](end_span) | ✅ Completed |
| **Average Response SLA** | 10.7 Minutes[span_7](start_span)[span_7](end_span) | ⚡ Exceeded (Goal: ≤ 60m)[span_8](start_span)[span_8](end_span) |
| **Fastest Mitigation Time**| 1.0 Minute[span_9](start_span)[span_9](end_span) | 🚀 Record Resolution[span_10](start_span)[span_10](end_span) |
| **True-Positive Rate** | > 90% Accuracy[span_11](start_span)[span_11](end_span) | 🎯 High Precision |
| **Operational Readiness**| Tier 2 Validated[span_12](start_span)[span_12](end_span) | ⚙️ Scale-Ready |

> 🧠 **The ZeroTrace Philosophy:** *Strategic Precision × Tactical Speed. Every detection deserves reasoning; every response, proof. Discipline keeps the data clear—aggression ends the threat.*[span_13](start_span)[span_13](end_span)

---

## 🛠️ Security Tool Stack

The investigations within this casebook were executed utilizing the following enterprise-grade telemetry, defensive tooling, and infrastructure ecosystems[span_14](start_span)[span_14](end_span):

*   **SIEM / EDR Optimization:** Splunk, Wazuh, ELK Stack[span_15](start_span)[span_15](end_span)
*   **Network Forensics & IDS:** Security Onion, Suricata, Wireshark Network Traffic Analysis[span_16](start_span)[span_16](end_span)
*   **Host Telemetry & Audit Logs:** Microsoft Sysmon[span_17](start_span)[span_17](end_span)
*   **Threat Intelligence & Sandboxing:** VirusTotal API, Any.Run, Hybrid Analysis[span_18](start_span)[span_18](end_span)
*   **Automation & Scripting:** Bash, Python[span_19](start_span)[span_19](end_span)
*   **Virtual Environments:** VirtualBox Lab Architecture[span_20](start_span)[span_20](end_span)

---

## 🗂️ The Alert Casebook (23 Anonymized Triage Reports)

The table below catalogs every handled alert, mapping individual threats to the **MITRE ATT&CK® Framework** to track systematic mitigation[span_21](start_span)[span_21](end_span).

| ID | Alert Title | Core Threat Category | Diagnostic Summary | Action & Mitigation Taken | SLA | Target Status | MITRE Mapping |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| **01** | Web Attack Attempt (LFI) | Web Exploit | `/etc/passwd` access attempt via malicious GET query[span_22](start_span)[span_22](end_span) | Validated True Positive; enforced firewall IP block; hardened WAF inspection rule[span_23](start_span)[span_23](end_span) | 4 min[span_24](start_span)[span_24](end_span) | **Resolved**[span_25](start_span)[span_25](end_span) | T1190 (Exploit Public-Facing App)[span_26](start_span)[span_26](end_span) |
| **02** | Phishing URL Detected | Phishing | Email containing a weaponized redirect link[span_27](start_span)[span_27](end_span) | Executed email header verification; blacklisted destination URL; dispatched user warning[span_28](start_span)[span_28](end_span) | 5 min[span_29](start_span)[span_29](end_span) | **Contained**[span_30](start_span)[span_30](end_span) | T1566 (Phishing)[span_31](start_span)[span_31](end_span) |
| **03** | Malicious Script Download | Malware Execution | PowerShell spawning unauthorized remote resource download[span_32](start_span)[span_32](end_span) | Checked file signature hash (VT 25/70 Malicious); isolated endpoint via agent[span_33](start_span)[span_33](end_span) | 7 min[span_34](start_span)[span_34](end_span) | **True Positive**[span_35](start_span)[span_35](end_span) | T1059 (Command & Script Interpreter)[span_36](start_span)[span_36](end_span) |
| **04** | Brute-Force Authentication | Credential Attack | 30 failed login events correlated to a single external IP address[span_37](start_span)[span_37](end_span) | Confirmed active brute force; dynamically blocked IP; initiated mandatory password reset[span_38](start_span)[span_38](end_span) | 6 min[span_39](start_span)[span_39](end_span) | **Resolved**[span_40](start_span)[span_40](end_span) | T1110 (Brute Force)[span_41](start_span)[span_41](end_span) |
| **05** | Suspicious XLS Attachment | Malware Execution | Embedded Macro executing base64 encoded PowerShell string[span_42](start_span)[span_42](end_span) | Detonated in sandbox environment; quarantined files across mail server[span_43](start_span)[span_43](end_span) | 8 min[span_44](start_span)[span_44](end_span) | **True Positive**[span_45](start_span)[span_45](end_span) | T1204 (User Execution)[span_46](start_span)[span_46](end_span) |
| **06** | Phishing Credential Harvest | Phishing | Counterfeit Office 365 credential harvesting portal[span_47](start_span)[span_47](end_span) | Purged malicious emails from inboxes; implemented global domain edge block[span_48](start_span)[span_48](end_span) | 3 min[span_49](start_span)[span_49](end_span) | **Contained**[span_50](start_span)[span_50](end_span) | T1566 (Phishing)[span_51](start_span)[span_51](end_span) |
| **07** | C2 Beacon Traffic | Network Anomaly | Periodic outbound HTTPS beacons communicating with a rare domain[span_52](start_span)[span_52](end_span) | Analyzed proxy flow telemetry; sinkholed rogue domain via DNS resolver[span_53](start_span)[span_53](end_span) | 9 min[span_54](start_span)[span_54](end_span) | **True Positive**[span_55](start_span)[span_55](end_span) | T1071 (Application Layer Protocol)[span_56](start_span)[span_56](end_span) |
| **08** | Suspicious ZIP File Upload | Malware Delivery | Encoded payloads transmitted via outbound HTTP POST request[span_57](start_span)[span_57](end_span) | Intercepted/inspected zipped archive content; checked and validated malicious hashes via VT[span_58](start_span)[span_58](end_span) | 11 min[span_59](start_span)[span_59](end_span) | **True Positive**[span_60](start_span)[span_60](end_span) | T1105 (Ingress Tool Transfer)[span_61](start_span)[span_61](end_span) |
| **09** | DNS Tunneling Attempt | Data Exfiltration | Abnormal sub-domain character length patterns indicative of encapsulation[span_62](start_span)[span_62](end_span) | Suspended malicious DNS resolver path; escalated incident with a high-priority IR ticket[span_63](start_span)[span_63](end_span) | 10 min[span_64](start_span)[span_64](end_span) | **Escalated**[span_65](start_span)[span_65](end_span) | T1071.004 (Protocol: DNS Tunneling)[span_66](start_span)[span_66](end_span) |
| **10** | WMI Remote Execution | Lateral Movement | WMI lateral execution spotted originating from administrator host workstation[span_67](start_span)[span_67](end_span) | Correlated audit logs; verified anomalous process behavior; terminated session[span_68](start_span)[span_68](end_span) | 12 min[span_69](start_span)[span_69](end_span) | **True Positive**[span_70](start_span)[span_70](end_span) | T1047 (Windows Management Instr.)[span_71](start_span)[span_71](end_span) |
| **11** | RDP Brute-Force | Credential Attack | 100+ failed remote login attempts detected over a short timeline[span_72](start_span)[span_72](end_span) | Run GeoIP origin check; updated edge firewall tables to deny rogue source network[span_73](start_span)[span_73](end_span) | 14 min[span_74](start_span)[span_74](end_span) | **Resolved**[span_75](start_span)[span_75](end_span) | T1110 (Brute Force)[span_76](start_span)[span_76](end_span) |
| **12** | Suspicious Batch Script | Malware Persistence | `.bat` shell script generating a persistent Windows Registry Run Key[span_77](start_span)[span_77](end_span) | Eradicated registry persistence path; initiated exhaustive endpoint malware scan[span_78](start_span)[span_78](end_span) | 5 min[span_79](start_span)[span_79](end_span) | **True Positive**[span_80](start_span)[span_80](end_span) | T1060 (Registry Run Keys / Startup)[span_81](start_span)[span_81](end_span) |
| **13** | HTTP Exploit Probe | Reconnaissance | Multiple rapid HTTP 404 response codes targeted at known CMS plugins[span_82](start_span)[span_82](end_span) | Aggregated scanning source IPs; updated automated perimeter rate-limiting rules[span_83](start_span)[span_83](end_span) | 6 min[span_84](start_span)[span_84](end_span) | **Resolved**[span_85](start_span)[span_85](end_span) | T1595 (Active Scanning)[span_86](start_span)[span_86](end_span) |
| **14** | Suspicious Software Download | Corporate Policy | Local user downloading unauthorized cracking software from a suspect domain[span_87](start_span)[span_87](end_span) | Conducted user awareness training; appended host domain to web proxy restriction list[span_88](start_span)[span_88](end_span) | 1 min[span_89](start_span)[span_89](end_span) | **Resolved**[span_90](start_span)[span_90](end_span) | N/A (Policy Enforcement)[span_91](start_span)[span_91](end_span) |
| **15** | Malicious DOC File | Malware Execution | Embedded macro script trying to reach out directly to an external IP `68.*.*.*`[span_92](start_span)[span_92](end_span) | Confirmed malicious behavior via sandbox detonation; deleted payload from endpoint[span_93](start_span)[span_93](end_span) | 9 min[span_94](start_span)[span_94](end_span) | **True Positive**[span_95](start_span)[span_95](end_span) | T1204.002 (User Execution: File)[span_96](start_span)[span_96](end_span) |
| **16** | Email Attachment JS Payload | Phishing Threat | Inbound `.js` file attachment triggering an immediate EDR heuristic alert[span_97](start_span)[span_97](end_span) | Extracted script; cross-referenced code hash with VT threat intelligence feeds[span_98](start_span)[span_98](end_span) | 7 min[span_99](start_span)[span_99](end_span) | **Contained**[span_100](start_span)[span_100](end_span) | T1566.001 (Spearphishing Attachment)[span_101](start_span)[span_101](end_span) |
| **17** | PowerShell Encoded Command | Threat Execution | Obfuscated Base64 string executing within a native PowerShell console[span_102](start_span)[span_102](end_span) | Decoded string using CyberChef; identified remote file pull; triggered containment[span_103](start_span)[span_103](end_span) | 4 min[span_104](start_span)[span_104](end_span) | **True Positive**[span_105](start_span)[span_105](end_span) | T1059.001 (PowerShell Execution)[span_106](start_span)[span_106](end_span) |
| **18** | Outbound Data Transfer Spike | Data Exfiltration | Significant data transmission anomaly to an unverified external destination[span_107](start_span)[span_107](end_span) | Inspected proxy transactions; verified account compromises; escalated to tier 3 team[span_108](start_span)[span_108](end_span) | 13 min[span_109](start_span)[span_109](end_span) | **Escalated**[span_110](start_span)[span_110](end_span) | T1041 (Exfiltration Over C2)[span_111](start_span)[span_111](end_span) |
| **19** | Suspicious Registry Edit | Malware Persistence | Unauthorized addition of a Windows Run Key routing to an untrusted `.exe`[span_112](start_span)[span_112](end_span) | Reversed modification; deleted executable; verified system state registry hygiene[span_113](start_span)[span_113](end_span) | 6 min[span_114](start_span)[span_114](end_span) | **Resolved**[span_115](start_span)[span_115](end_span) | T1060 (Registry Run Keys / Startup)[span_116](start_span)[span_116](end_span) |
| **20** | Anomalous Service Creation | Malware Persistence | New administrative system service registered during non-operational off-hours[span_117](start_span)[span_117](end_span) | Evaluated binary signature logs; quarantined payload; revoked service permissions[span_118](start_span)[span_118](end_span) | 8 min[span_119](start_span)[span_119](end_span) | **True Positive**[span_120](start_span)[span_120](end_span) | T1543 (Create/Modify System Process)[span_121](start_span)[span_121](end_span) |
| **21** | Suspicious Archive in Folder | Malware Delivery | Incoming `.rar` archive containing heavily obfuscated JavaScript files[span_122](start_span)[span_122](end_span) | Extracted and de-obfuscated script context; pushed hash signatures to blocklist[span_123](start_span)[span_123](end_span) | 7 min[span_124](start_span)[span_124](end_span) | **Contained**[span_125](start_span)[span_125](end_span) | T1204 (User Execution)[span_126](start_span)[span_126](end_span) |
| **22** | Unauthorized Admin Login | Credential Misuse | Successful administrator session initiated from a foreign geographical IP space[span_127](start_span)[span_127](end_span) | Terminated session; forced immediate account password rotation; enforced MFA policies[span_128](start_span)[span_128](end_span) | 9 min[span_129](start_span)[span_129](end_span) | **Resolved**[span_130](start_span)[span_130](end_span) | T1078 (Valid Accounts)[span_131](start_span)[span_131](end_span) |
| **23** | SOC76 – Malware Execution | Malware Execution | EDR alert tracking an untrusted `.exe` attempting to spawn an active `cmd.exe` process[span_132](start_span)[span_132](end_span) | Quarantined host from local network segment; initiated full-disk storage scan[span_133](start_span)[span_133](end_span) | 5 min[span_134](start_span)[span_134](end_span) | **True Positive**[span_135](start_span)[span_135](end_span) | T1059 (Command & Script Interpreter)[span_136](start_span)[span_136](end_span) |

---

## 🛡️ Core Competencies Proven

*   **Incident Response Lifecycle:** Experienced in managing the entire triage loop under tight enterprise constraints—from initial alert detection to isolation, remediation, and root-cause analysis[span_137](start_span)[span_137](end_span).
*   **Deep Telemetry Analysis:** Skilled at interpreting network flows, firewall logs, HTTP headers, proxy streams, and DNS payload lengths[span_138](start_span)[span_138](end_span).
*   **Endpoint Triage:** Experienced in mapping out process execution trees, identifying persistent registry adjustments, and investigating malicious service installations[span_139](start_span)[span_139](end_span).
*   **Threat Intelligence Integration:** Experienced in automating and speeding up triage tasks by using OSINT feeds, sandboxes, and file hash cross-referencing[span_140](start_span)[span_140](end_span).

---

## 🏆 Certifications & Highlights

*   **Let'sDefend Certified SOC Analyst** (Completed complete curriculum and learning path over a compressed 14-day pipeline)[span_141](start_span)[span_141](end_span).
*   Maintained a sustained response SLA below 15 minutes across all alerts, with a peak resolution time of 1 minute[span_142](start_span)[span_142](end_span).
*   Designed and built a dedicated operational home laboratory environment to model active malware mechanics and enterprise logging configurations[span_143](start_span)[span_143](end_span).
