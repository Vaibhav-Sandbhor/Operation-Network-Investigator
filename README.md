

\# Operation Network Investigator



!\[Domain](https://img.shields.io/badge/Domain-Cybersecurity-blue)

!\[Focus](https://img.shields.io/badge/Focus-Network%20Forensics-red)

!\[Tool](https://img.shields.io/badge/Tool-Wireshark-1679A7)

!\[Role](https://img.shields.io/badge/Role-SOC%20Analyst-orange)

!\[Status](https://img.shields.io/badge/Status-In%20Progress-yellow)



\## Overview



Operation Network Investigator is a hands-on cybersecurity portfolio project focused on network forensics, threat hunting, malware traffic analysis, and Security Operations Center (SOC) investigations.



The project simulates real-world security investigations using publicly available packet captures (PCAPs), with an emphasis on evidence-driven analysis, reproducible findings, and professional incident reporting.



\## Objectives



\- Analyze network traffic using Wireshark.

\- Investigate suspicious network communications.

\- Identify potentially compromised endpoints.

\- Detect anomalous DNS, TCP, HTTP, and TLS activity.

\- Extract and document Indicators of Compromise (IOCs).

\- Reconstruct network incident timelines.

\- Maintain evidence integrity using SHA-256 hashing.

\- Develop professional incident investigation reports.



\## Technical Skills



| Domain | Skills |

|---|---|

| Network Security | TCP/IP, DNS, HTTP, HTTPS, TLS, ARP, ICMP |

| Network Forensics | PCAP analysis, session reconstruction |

| Threat Hunting | Suspicious traffic identification |

| SOC Operations | Alert triage, investigation, escalation |

| Threat Intelligence | IOC extraction and classification |

| Evidence Handling | SHA-256 hashing, evidence documentation |

| Wireshark | Advanced display filters, protocol analysis |

| Version Control | Git, GitHub |

| Documentation | Markdown, CSV, incident reporting |



\## Tools and Environment



\- Wireshark

\- Windows 11

\- PowerShell

\- Git and GitHub

\- Markdown

\- Public cybersecurity training datasets



\## Investigation Methodology



1\. Evidence acquisition

2\. Evidence integrity verification

3\. Traffic profiling

4\. Endpoint identification

5\. Protocol analysis

6\. Suspicious activity investigation

7\. IOC extraction

8\. Incident timeline reconstruction

9\. Incident classification

10\. Reporting and remediation recommendations



Detailed methodology:



\[Investigation Workflow](methodology/investigation-workflow.md)



\## Investigation Cases



| Case ID | Investigation | Status | Report |

|---|---|---|---|

| NI-001 | Suspected malware-related network activity | In Progress | \[Case Details](cases/NI-001/README.md) |



Additional investigation cases will be added as the project progresses.



\## Repository Structure



```text

Operation-Network-Investigator/

├── README.md

├── .gitignore

├── methodology/

│   └── investigation-workflow.md

├── resources/

│   └── wireshark-filter-cheatsheet.md

├── cases/

│   └── NI-001/

│       ├── README.md

│       ├── evidence/

│       ├── screenshots/

│       ├── analysis/

│       ├── filters.md

│       ├── iocs.csv

│       ├── timeline.csv

│       └── incident-report.md

└── templates/

&#x20;   ├── evidence-record.md

&#x20;   └── incident-report.md

```



\## Learning Resources



\- \[Wireshark Display Filter Cheat Sheet](resources/wireshark-filter-cheatsheet.md)

\- \[Wireshark Official Documentation](https://www.wireshark.org/docs/)

\- \[Wireshark Display Filter Reference](https://www.wireshark.org/docs/dfref/)

\- \[Malware Traffic Analysis](https://www.malware-traffic-analysis.net/)

\- \[MITRE ATT\&CK](https://attack.mitre.org/)



\## Evidence Handling and Safety



Raw packet captures, potentially malicious files, and compressed evidence archives are excluded from this repository.



Only sanitized screenshots, investigation documentation, defanged indicators, evidence hashes, and analytical findings are published.



Original evidence sources are referenced within individual case directories.



\## Ethical Disclaimer



This repository is intended exclusively for cybersecurity education, defensive security research, and professional skill development.



All investigations are conducted using publicly available training datasets or authorized laboratory environments.



No unauthorized systems are targeted.



\## Author



\*\*Vaibhav Sandbhor\*\*



Cybersecurity | SOC Operations | Blue Team | Network Forensics



\[GitHub Profile](https://github.com/Vaibhav-Sandbhor)



