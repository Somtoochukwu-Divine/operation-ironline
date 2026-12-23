# Operation IronLine

Incident triage and threat defense report for a **simulated** ransomware incident at a fictional Nigerian steel manufacturer, KanoSteel & Precision Manufacturing Ltd. (KSPM). This is the final capstone of the **GiSOC Bootcamp (TGB3.0)**, completed by Team Four. Nothing in this repository describes a real organisation or a real breach.

## The scenario in short

1. A supplier-style phishing email reaches a procurement employee. It passes SPF, DKIM and DMARC and links to a page on a trusted cloud service.
2. A Word document starts WannaCry on one office PC. On the same PC, a sensitive vendor file is opened, moved through outside services and securely deleted.
3. In 2 minutes 17 seconds WannaCry spreads over SMB to the ERP server (encrypted, backups deleted) and the IT/OT plant gateway, which then calls out through Tor.
4. In parallel, a trojanised Android app (Pegasus) targets plant supervisors' passwords and SMS codes.
5. The plant controllers were not reached: Modbus polling stayed read-only. The estimated downtime cost is 18 million naira per hour.

## What is in this repository

| Folder | Contents |
|---|---|
| `report/` | The 23-page final report (PDF): executive summary, phishing triage, attack timeline, malware profiles, threat intelligence and ATT&CK mapping, governance and remediation, IoC appendix |
| `iocs/` | Defanged indicators of compromise (hashes, IPs, domains, URLs, registry keys, files) with verdicts, as CSV |
| `methods/` | The exact Splunk searches, Wireshark filters and Volatility 3 commands used |
| `attack-mapping/` | MITRE ATT&CK mapping (Enterprise, Mobile and ICS) as CSV |
| `detections/` | Example Sigma rules for the behaviours seen in the case |

## Skills and tools shown

Phishing and email header analysis, log, packet and memory forensics (Splunk, Wireshark, Volatility 3), malware analysis (FLARE VM, REMnux, PEStudio, Regshot, MobSF), threat intelligence (VirusTotal, AbuseIPDB, AlienVault OTX), MITRE ATT&CK mapping, risk scoring with CVSS v3.1, and control mapping to ISO 27001:2022 and NIST CSF 2.0.

## Headline results

- 15 weaknesses scored: 3 critical, 10 high, 2 medium; worst-case exposure 2.63 billion naira.
- A phased fix plan: 24 hours (containment), 30 days (hardening), 90 days (IT/OT segmentation and governance).

## Team

Team Four, GiSOC Bootcamp (TGB3.0): Favour Iloanya (Team Lead), Somtoochukwu Divine Innocent (Assistant Team Lead), Ameera Mwale and Sasilka Garnvwa.

## Safety and licence

- No malware samples, packet captures or memory images are included.
- Indicators are defanged. See `methods/splunk_wireshark_volatility.md` for how to refang them.
- Code and rules: MIT licence (`LICENSE`). Documents: CC BY 4.0.
