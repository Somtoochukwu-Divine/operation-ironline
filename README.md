# Operation IronLine

**A simulated incident-response and threat-defence investigation of a ransomware-led cyber incident across enterprise IT and an industrial environment.**

This project examines a simulated cyber incident at KanoSteel & Precision Manufacturing Ltd. (KSPM), a fictional Nigerian steel manufacturer. It brings together phishing triage, SIEM investigation, network and memory forensics, malware analysis, threat intelligence, MITRE ATT&CK mapping, detection engineering, and security-risk assessment.

> **Project disclaimer:** KSPM is fictional. This repository documents a simulated case study and does not describe a real organisation or confirmed real-world breach.

## Incident scenario and narrative timeline

The following sequence is the scenario's reconstructed narrative. The investigation draws on multiple artefact sets—including email evidence, SIEM exports, packet-capture analysis, endpoint and memory artefacts, and Android application analysis. These sources do not all represent one continuous telemetry stream. The timeline is retained to explain the scenario and connect the investigation's separate evidence strands; individual findings should be read with their stated evidence sources and confidence.

1. A supplier-style phishing email reaches a procurement employee. The message passes SPF, DKIM and DMARC checks, but those authentication results do not establish that its content or links are safe. It contains links hosted on a trusted cloud service.
2. A Word document starts WannaCry on an office workstation. Separately, artefacts recovered from that workstation indicate that a sensitive vendor file was opened, archived, involved in FTP activity, and targeted by secure deletion.
3. The scenario then follows WannaCry activity across SMB to the ERP server and the IT/OT plant gateway. The ERP server is affected by encryption and shadow-copy deletion, while the gateway is associated with an outbound Tor connection. The reported **2-minute-17-second interval** refers to the interval between the WannaCry kill-switch DNS query and the Tor relay connection; it is not presented as the total duration of the ransomware spread.
4. In a parallel mobile investigation strand, a trojanised Android application named **Media Sync** is assessed as Pegasus/Chrysaor-related spyware based on its observed characteristics and requested permissions. The investigation considers its potential to target plant supervisors' credentials and SMS data; the attribution should not be read as independent confirmation that the application is Pegasus.
5. The available evidence shows Modbus polling remaining read-only and does not show PLC command manipulation. This is a statement about what was observed in the analysed evidence, not proof that every controller was unreachable. The scenario estimates downtime exposure at **₦18 million per hour**.

## Investigation scope

The project examines several complementary evidence sources:

| Investigation area | Evidence and focus |
|---|---|
| Phishing and email analysis | Email headers, sender-domain inconsistencies, authentication results, embedded links, tracking resources and reputation checks |
| SIEM investigation | Analysis of a 200-event export and filtering to a 25-event investigative view |
| Network forensics | Packet-level SMB activity, exploit-related traffic and network communications |
| Memory forensics | Process activity, command-line artefacts, network connections, registry/UserAssist data and recovered strings |
| Malware and mobile analysis | WannaCry-related artefacts and analysis of the Media Sync Android application |
| Threat intelligence | IOC enrichment and reputation checks using external intelligence sources |
| Detection and attack mapping | Sigma rules and mappings to MITRE ATT&CK Enterprise, Mobile and ICS |
| Risk and remediation | Security weaknesses, risk prioritisation, control mapping and phased remediation planning |

The timeline is a narrative framework for the simulated incident. Findings in the repository should be interpreted according to the evidence source and method recorded for each one; temporal proximity or inclusion in the same scenario does not, by itself, prove a common cause or actor.

## Repository structure

```text
operation-ironline/
├── README.md
├── LICENSE
├── LICENSE-DOCUMENTATION
├── report/
│   └── Operation_IronLine_Report.pdf
├── iocs/
│   └── ironline_iocs_defanged.csv
├── methods/
│   └── splunk_wireshark_volatility.md
├── attack-mapping/
│   └── attack_mapping.csv
└── detections/
    └── ironline_sigma_rules.yml
```

### What each folder contains

- **`report/`** — The investigation report, containing the incident narrative, findings, analysis, risk assessment and remediation recommendations.
- **`iocs/`** — A CSV collection of defanged indicators, including hashes, IP addresses, domains, URLs, registry artefacts, file paths and other case-related indicators. The context and verdict columns help distinguish malicious, suspicious, benign, unknown and host/reference artefacts.
- **`methods/`** — Splunk searches, Wireshark display filters and Volatility 3 commands documented for the case, together with safe handling guidance for defanged indicators.
- **`attack-mapping/`** — A CSV mapping observed or assessed behaviours to MITRE ATT&CK Enterprise, Mobile and ICS techniques, with an evidence/context column.
- **`detections/`** — Example Sigma rules for selected Windows process and service behaviours associated with the simulated incident. The rules are marked experimental and should be validated and tuned in the target environment before operational use.

## Key outcomes

- The SIEM export contained **200 events**; the documented noise-filtering workflow reduced the investigative view to **25 events**.
- The assessment identified **15 security weaknesses**: 3 critical, 10 high and 2 medium.
- The report estimates a **worst-case financial exposure of ₦2.63 billion**.
- The proposed remediation is phased: immediate containment actions within 24 hours, hardening within 30 days, and longer-term IT/OT segmentation and governance improvements within 90 days.

These are results and estimates from the simulated case study, not measured losses from a real organisation.

## Tools and technical areas

| Area | Tools / frameworks |
|---|---|
| SIEM and log investigation | Splunk |
| Network analysis | Wireshark |
| Memory forensics | Volatility 3 |
| Malware and endpoint analysis | FLARE-VM, REMnux, PEStudio, Regshot |
| Android application analysis | MobSF |
| Threat intelligence | VirusTotal, AbuseIPDB, AlienVault OTX |
| Attack behaviour mapping | MITRE ATT&CK Enterprise, Mobile and ICS |
| Risk and security controls | CVSS v3.1, ISO/IEC 27001:2022, NIST Cybersecurity Framework 2.0 |
| Detection engineering | Sigma |

## Project contributors

- Favour Iloanya — Team Lead
- Somtoochukwu Divine Innocent — Assistant Team Lead
- Ameera Mwale
- Sasilka Garnvwa

## Safe handling

- Malware samples, packet captures and memory images are not included in this repository.
- Indicators are defanged to reduce the risk of accidental access. See `methods/splunk_wireshark_volatility.md` for the documented refanging guidance. Do not open listed URLs in a browser.
- The Sigma rules are examples for investigation and testing; validate them against the log schema and environment where they will be deployed.

## Licensing

The repository uses two licences, with their scopes separated by file type:

- **MIT License — technical artefacts:** `detections/ironline_sigma_rules.yml`, `attack-mapping/attack_mapping.csv`, and `iocs/ironline_iocs_defanged.csv`. See [LICENSE](LICENSE).
- **CC BY 4.0 — project documentation:** this README, `methods/splunk_wireshark_volatility.md`, and `report/Operation_IronLine_Report.pdf`. You may share and adapt these materials, including commercially, provided you give appropriate attribution and indicate changes. See [LICENSE-DOCUMENTATION](LICENSE-DOCUMENTATION) and the [CC BY 4.0 legal code](https://creativecommons.org/licenses/by/4.0/).

These licences apply only to the listed project materials. Third-party materials and any content identified as belonging to another rights holder remain subject to their respective terms.
