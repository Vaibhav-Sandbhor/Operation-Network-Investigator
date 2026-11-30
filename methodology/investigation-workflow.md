

\# Network Forensics and SOC Investigation Methodology



\## 1. Purpose



This document establishes a structured and repeatable methodology for investigating suspicious network activity using Wireshark and publicly available packet captures.



The methodology emphasizes evidence integrity, analytical accuracy, reproducibility, threat identification, and professional incident reporting.



\## 2. Investigation Principles



\- Preserve original evidence.

\- Maintain evidence integrity.

\- Follow a structured investigation process.

\- Separate observations from interpretations.

\- Avoid unsupported assumptions.

\- Document filters and supporting packet numbers.

\- Consider alternative explanations.

\- Assign confidence levels to findings.

\- Protect sensitive and potentially malicious information.



\## 3. Evidence Acquisition



\### Objective



Obtain network evidence from an authorized and documented source.



\### Procedure



\- Assign a unique case identifier.

\- Record the original evidence source.

\- Record the acquisition date.

\- Document the original filename and file size.

\- Store raw evidence outside the public repository.

\- Preserve the original packet capture.



\### Deliverables



\- Evidence source documentation

\- Case identification

\- Original evidence metadata



\## 4. Evidence Integrity Verification



\### Objective



Establish a cryptographic fingerprint of the original evidence.



\### Procedure



\- Calculate the SHA-256 hash of the original PCAP.

\- Record the hash in the evidence directory.

\- Perform analysis using a working copy where appropriate.

\- Recalculate the hash when integrity verification is required.



\### Deliverables



\- SHA-256 evidence hash

\- Evidence integrity record



\## 5. Traffic Profiling



\### Objective



Establish an initial understanding of the captured network activity.



\### Procedure



\- Review capture file properties.

\- Identify capture start and end timestamps.

\- Determine capture duration and packet count.

\- Examine protocol distribution.

\- Identify prominent network endpoints.

\- Review network conversations.

\- Identify unusual traffic volumes and communication patterns.



\### Wireshark Features



\- Capture File Properties

\- Protocol Hierarchy

\- Endpoints

\- Conversations

\- I/O Graphs



\### Deliverables



\- Traffic profiling documentation

\- Protocol distribution summary

\- Supporting screenshots



\## 6. Host Identification



\### Objective



Identify relevant internal and external systems involved in the investigation.



\### Procedure



\- Establish the known network boundaries.

\- Identify relevant internal IP addresses.

\- Examine MAC addresses and available hostnames.

\- Identify potentially affected endpoints.

\- Correlate available host identification evidence.

\- Document attribution limitations.



\### Deliverables



\- Host identification report

\- Relevant endpoint information

\- Supporting packet references



\## 7. Protocol and Threat Analysis



\### Objective



Investigate suspicious communications and identify potential malicious behavior.



\### Procedure



\- Examine relevant network protocols.

\- Investigate unusual connection patterns.

\- Analyze suspicious DNS activity.

\- Review relevant TCP conversations.

\- Examine available application-layer information.

\- Correlate related network events.

\- Evaluate potential command-and-control activity.

\- Investigate possible data transfer anomalies.

\- Consider legitimate explanations for suspicious behavior.



\### Wireshark Features



\- Display Filters

\- Packet Details

\- Follow Stream

\- Find Packet

\- Expert Information

\- Conversations

\- I/O Graphs



\### Deliverables



\- Threat analysis documentation

\- Investigation filters

\- Supporting packet references

\- Evidence screenshots



\## 8. Indicator of Compromise Extraction



\### Objective



Identify and document observable indicators associated with suspicious activity.



\### Potential Indicator Types



\- External IP addresses

\- Domain names

\- URLs

\- File hashes, when available

\- Suspicious network communication patterns



\### Documentation Requirements



| Field | Description |

|---|---|

| Indicator | Observed value |

| Type | IP, domain, URL, hash, or other |

| Evidence | Supporting packet or frame number |

| Context | Reason for identifying the indicator |

| Confidence | Low, Medium, or High |



Indicators must be supported by evidence and defanged where appropriate before publication.



An observed connection alone does not establish that an endpoint is malicious.



\### Deliverables



\- Deduplicated IOC inventory

\- Evidence references

\- Confidence assessment



\## 9. Incident Timeline Reconstruction



\### Objective



Establish a chronological sequence of relevant network events.



\### Procedure



\- Normalize timestamps to UTC.

\- Identify the earliest relevant suspicious event.

\- Record significant communication events.

\- Correlate related activity across protocols.

\- Identify the last observed suspicious event.

\- Document gaps and uncertainties.



\### Timeline Format



| Timestamp (UTC) | Frame | Event | Interpretation |

|---|---|---|---|



\### Deliverables



\- Chronological incident timeline

\- Supporting packet references

\- Investigation limitations



\## 10. MITRE ATT\&CK Mapping



\### Objective



Associate observed behavior with relevant adversary tactics and techniques when sufficient evidence exists.



\### Procedure



\- Identify the observed behavior.

\- Review relevant MITRE ATT\&CK techniques.

\- Map only behaviors supported by evidence.

\- Document the rationale and confidence.

\- Avoid assigning techniques solely from assumptions.



Reference: https://attack.mitre.org/



\## 11. Incident Classification



\### Objective



Determine the nature and potential severity of the investigated activity.



\### Severity Levels



| Severity | Description |

|---|---|

| Informational | No demonstrated security impact |

| Low | Limited suspicious activity or potential risk |

| Medium | Credible suspicious activity requiring investigation |

| High | Strong evidence of compromise or significant potential impact |

| Critical | Evidence of severe or widespread security impact |



Severity must consider the available evidence, affected assets, potential impact, and organizational context.



\### Confidence Levels



| Confidence | Description |

|---|---|

| Low | Limited or ambiguous supporting evidence |

| Medium | Credible evidence with unresolved uncertainty |

| High | Strong and corroborated supporting evidence |



Severity and analytical confidence must be assessed separately.



\## 12. Incident Reporting



\### Objective



Communicate investigation findings in a clear and professional format.



\### Report Structure



\- Executive summary

\- Investigation scope

\- Evidence information

\- Investigation methodology

\- Traffic analysis

\- Affected systems

\- Key findings

\- Indicators of compromise

\- Incident timeline

\- MITRE ATT\&CK mapping, where supported

\- Severity and confidence assessment

\- Containment recommendations

\- Further investigation recommendations

\- Recovery recommendations

\- Investigation limitations

\- Conclusion



\## 13. Evidence Handling and Safety



\- Do not execute suspicious files.

\- Do not visit suspicious URLs.

\- Do not connect to suspected malicious infrastructure.

\- Do not upload raw packet captures to public repositories.

\- Do not publish credentials or sensitive information.

\- Defang potentially malicious indicators.

\- Sanitize screenshots before publication.

\- Preserve original evidence and supporting references.



\## 14. Quality Assurance



Before closing an investigation, verify that:



\- \[ ] Evidence source is documented.

\- \[ ] SHA-256 hash is recorded.

\- \[ ] Capture metadata is documented.

\- \[ ] Relevant endpoints are identified.

\- \[ ] Findings have supporting evidence.

\- \[ ] Investigation filters are documented.

\- \[ ] Indicators are deduplicated and defanged.

\- \[ ] Timeline events are chronologically ordered.

\- \[ ] Severity and confidence are justified.

\- \[ ] Unsupported assumptions are identified.

\- \[ ] Investigation limitations are documented.

\- \[ ] Published documentation contains no sensitive raw evidence.



\## 15. Investigation Limitations



Packet captures provide visibility into observed network communications but may not establish:



\- Successful malware execution

\- Complete endpoint activity

\- Persistence mechanisms

\- Privilege escalation

\- Full attacker objectives

\- Activity outside the capture period

\- The contents of encrypted communications



Additional endpoint telemetry, system logs, and threat intelligence may be required to confirm these findings.



\## Conclusion



Every investigation must prioritize evidence integrity, analytical accuracy, reproducibility, and responsible security reporting.



The objective is not merely to identify suspicious traffic, but to produce defensible and evidence-supported conclusions.



