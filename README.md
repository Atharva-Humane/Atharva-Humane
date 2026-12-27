# Hello, I'm Atharva Humane

<a href="http://www.linkedin.com/in/atharva-humane-6715232b3"><img src="https://img.shields.io/badge/-LinkedIn-0072b1?&style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="http://verify.comptia.org"><img src="https://img.shields.io/badge/-CompTIA%20Security+-C8202F?&style=for-the-badge&logo=comptia&logoColor=white" /></a>

<a href="https://www.credly.com/badges/7fd1c289-b117-4cee-87aa-aee8b2e4de50/public_url">
  <img src="./comptia-security-ce-certification.png"
       alt="CompTIA Security+ Certified"
       width="150">
</a>


I am a Computer Engineering graduate and **CompTIA Security+ certified** (SY0-701) with hands-on experience in building cybersecurity labs focused on attack simulation and detection. I have worked with Active Directory environments, SIEM tools, endpoint telemetry, PCAP-based malware analysis and SOC alert investigations to understand how real-world threats are generated, detected, and investigated.

## Objective

I am seeking an entry-level role in cybersecurity, particularly in a Security Operations Center (SOC), where I can apply my skills in log analysis, threat detection, and incident investigation while continuing to develop practical defensive security expertise.

## Skills

| Skill |
|------|
| SIEM Implementation & Log Analysis |
| Alert Triage & Incident Investigation |
| Endpoint Monitoring (Sysmon) |
| Active Directory Environment Setup |
| MITRE ATT&CK Simulation & Mapping |
| RDP Attack Simulation & Analysis |
| PCAP Analysis & C2 Traffic Detection |
| Phishing Email Header Analysis (SPF/DKIM) |
| LOLBin & Persistence Detection |
| Threat Intelligence Enrichment (VirusTotal, AbuseIPDB) |
| IOC Extraction & Incident Reporting |
| Threat Detection & Investigation |

## Tools

### Network
<div>
    <img src="https://img.shields.io/badge/-Wireshark-1679A7?&style=for-the-badge&logo=Wireshark&logoColor=white" />
</div>

### Endpoint
<div>
    <img src="https://img.shields.io/badge/-Sysmon-000000?&style=for-the-badge&logo=Windows&logoColor=white" />
</div>

### SIEM
<div>
    <img src="https://img.shields.io/badge/-Splunk-000000?&style=for-the-badge&logo=Splunk&logoColor=white" />
</div>

### Attack Simulation
<div>
    <img src="https://img.shields.io/badge/-Atomic%20Red%20Team-8B0000?&style=for-the-badge&logo=github&logoColor=white" />
</div>

### SOC Practice
<div>
    <img src="https://img.shields.io/badge/SOC%20Practice-LetsDefend-1f6feb?style=for-the-badge" />
</div>

## Certifications

- **CompTIA Security+ (SY0-701)**: November 2026

## Virtual Experience Programs

- **Deloitte Cybersecurity Job Simulation**: analysed web activity logs to trace anomalous access in a simulated breach
- **Mastercard Security Awareness Job Simulation**: identified simulated phishing threats and designed targeted training programmes
- **TCS Identity & Access Management Job Simulation**: delivered IAM design and solution architecture documentation

## Projects

### <a href="https://github.com/Atharva-Humane/active-directory-soc-lab">Active-directory-soc-lab</a>

Built a home lab to simulate attacks and detect them using a SIEM.

* Active Directory environment with Windows Server 2022
* Endpoint telemetry using Sysmon
* Log analysis and detection in Splunk
* Attack simulation using Atomic Red Team (T1136.001, T1059.001) and RDP brute force with Hydra
* Detections built on Windows Event IDs 4625 (failed logons) and 4720 (account creation)

### NetSupport Manager RAT PCAP Analysis & Incident Report

Investigated RAT command-and-control activity in two real-world PCAPs.

* Identified infected hosts using DHCP, NBNS, and Kerberos traffic
* Traced C2 beaconing to `45.131.214.85` and `194.180.191.64` via `/fakeurl.htm` at 60-second intervals
* Extracted IOC sets and mapped activity to MITRE ATT&CK (T1219, T1071.001)
* Produced a formal incident report with timeline and remediation steps

### <a href="https://github.com/Atharva-Humane/letsdefend-soc-investigations">LetsDefend SOC Investigations</a>

Three alert investigations from LetsDefend's simulated SOC environment, each documented with a timeline, IOCs, MITRE ATT&CK mapping and remediation.

**SOC163: Certutil.exe LOLBin abuse (post-exploitation)**
* Traced `explorer.exe → cmd.exe → certutil.exe` and identified interactive attacker activity
* Found local discovery, tool download via `certutil -urlcache`, internal subnet scanning, credential searching and a PowerShell execution policy bypass
* Mapped 14 ATT&CK techniques, correlated firewall logs with endpoint commands and contained the host

**SOC176: RDP brute force and privilege escalation**
* Confirmed a successful logon (Event ID 4624) after repeated failed RDP attempts from an external IP
* Found a rogue local admin account created with `net.exe` for persistence and confirmed no lateral movement
* Reconciled conflicting VirusTotal and AbuseIPDB results using host evidence

**Spoofed phishing email to scheduled task persistence**
* Verified spoofing through failed SPF and DKIM checks in the email headers
* Traced the payload from `explorer.exe` to `schtasks.exe` and identified the persistence task
* Mapped to ATT&CK (T1566.002, T1204.002, T1053.005) and documented clock differences between log sources
