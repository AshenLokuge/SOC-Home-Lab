# SOC Home Lab

**Security operations | Wazuh SIEM | Detection engineering | Incident response**

A hands-on, resource-conscious security operations lab built on a single Windows laptop using an Ubuntu Server virtual machine and a Wazuh Manager-only deployment. The project demonstrates endpoint telemetry collection, alert triage, custom detection validation, authentication investigations, digital evidence handling and local recovery testing.

Developed during November-December 2026 as an authorized personal learning environment for SOC analyst and cybersecurity internship preparation. It is not a production SOC or a record of a confirmed cyberattack.

[Final project report](Reports/SOC-Home-Lab-Final-Project-Report.docx) | [Technical setup](Documentation/SOC-Technical-Setup-Documentation.docx) | [Detection engineering](Detection-Rules/README.md) | [Case studies](#investigation-case-studies)

## Project outcomes

| Area | Documented result |
| --- | --- |
| Endpoint monitoring | One active Windows Wazuh agent; Security and Sysmon event collection configured |
| Custom detection | Rule 100100, level 3; 4/4 offline tests passed and 2/2 intended positive live events alerted |
| Investigation portfolio | Five case studies (one retrospective with partial evidence) |
| Windows Security log | Maximum capacity increased from 20 MiB to 256 MiB (12.8x); circular overwrite remains |
| Local recovery | 30 Ubuntu and 34 Windows recovered-file manifest comparisons recorded as matching |
| Evidence and baselines | 21 reviewed portfolio screenshots and seven VirtualBox snapshots |

These are historical lab results, not production accuracy or performance metrics. The underlying tests and evidence hash checks were not repeated during portfolio preparation.

## Architecture

<p align="center">
  <img src="Architecture/SOC-Home-Lab-Architecture.png" alt="SOC Home Lab manager-only architecture showing Windows telemetry, host-only transport, Ubuntu Wazuh Manager, local analysis and private evidence storage" width="480">
</p>

[Full-resolution PNG](Architecture/SOC-Home-Lab-Architecture.png) | [Scalable SVG](Architecture/SOC-Home-Lab-Architecture.svg)

Windows Security and Sysmon events flow through Wazuh agent 001 to the Ubuntu manager over a private host-only network. The manager decodes events, evaluates rules and stores qualifying alerts locally in `alerts.json`. Analysis is performed using PowerShell and the Ubuntu CLI; selected raw evidence is retained privately.

- TCP 1514: secure agent event transport; TCP 1515: agent enrollment.
- UFW restricts inbound access. TCP 55000 was not reachable from the tested Windows host; this is not an internet exposure assessment.
- A separate NAT adapter provides outbound connectivity for the guest; it is not depicted in the primary monitoring diagram.
- No Wazuh Dashboard, Indexer or Filebeat deployment is in scope. Full-event archive logging is disabled in the final baseline.

## Lab environment

| Component | Observed configuration |
| --- | --- |
| Host | Windows 11 Home Single Language, 64-bit; Intel Core i5-1035G1; 12 GB nominal RAM |
| Hypervisor | Oracle VirtualBox 7.2.14 |
| Guest | Ubuntu Server 24.04.5 LTS; 3 GB configured RAM; 2 vCPUs; 80 GiB virtual disk |
| SIEM | Wazuh Manager v4.14.11 and Windows Wazuh agent v4.14.11 (observed lab versions) |
| Telemetry | Microsoft Sysmon and Windows Security event logs |
| Analysis | PowerShell, Linux CLI, jq, Wazuh Logtest, SHA256 |
| Network and security | NAT, host-only network, UFW, Windows auditing |

See [technical setup documentation](Documentation/SOC-Technical-Setup-Documentation.docx) for configuration and verification details. The manager-only design is intentional to fit the available hardware.

## Detection engineering

SOC-004 demonstrates a controlled custom JSON detection using Wazuh rule **100100**. It matches the synthetic training marker `SOC_TRAINING` in the `lab_marker` field and produces a level 3 alert. This is a training rule, not a real-world threat signature, and no MITRE ATT&CK mapping is assigned to it.

| Offline Logtest input | Expected and observed outcome |
| --- | --- |
| `{"lab_marker":"SOC_TRAINING"}` | Rule 100100 matches |
| `{"lab_marker":"NORMAL"}` | No rule 100100 match |
| `{"lab_marker":"SOC_TRAINING_TEST"}` | No rule 100100 match |
| `{"message":"SOC_TRAINING"}` | No rule 100100 match |

**Offline validation:** 4/4 passed (one positive and three negative). **Live validation:** both intended positive events generated custom alerts. Two negative live samples had no observed custom alert, but their ingestion was not independently verified. Live tests were manager-local, not Windows endpoint tests.

| Detection asset | Purpose |
| --- | --- |
| [Rule README](Detection-Rules/README.md) | Design, historical results and safe offline reproduction guidance |
| [Custom XML rule](Detection-Rules/local_rules.xml) | Portfolio excerpt, not a full manager configuration |
| [JSONL test events](Detection-Rules/test-events.jsonl) | Eight reconstructed synthetic inputs |
| [CSV test results](Detection-Rules/Detection-Rule-Test-Results.csv) | Eight historical test outcomes with qualifications |
| [Technical detection report](Detection-Rules/SOC-Detection-Engineering.docx) | Configuration, testing and evidence documentation |

Do not replace an existing Wazuh rule configuration with the portfolio excerpt. Review rule-ID conflicts and validate any changes in an authorized test environment.

## Investigation case studies

| Case | Focus | Documented result |
| --- | --- | --- |
| [SOC-002](Case-Studies/SOC-002-Portfolio-Case-Study.docx) | Sysmon monitoring | Retrospective case; historical process/network/DNS observations and later telemetry checks; original case evidence not located |
| [SOC-003](Case-Studies/SOC-003-Portfolio-Case-Study.docx) | Authentication investigation | Initial sample of 103 successful and 11 failed logons; Wazuh rule 60122 correlation; likely benign, root cause unconfirmed |
| [SOC-004](Case-Studies/SOC-004-Portfolio-Case-Study.docx) | Detection engineering | Custom rule development, controlled tests and evidence integrity |
| [SOC-005](Case-Studies/SOC-005-Portfolio-Case-Study.docx) | Incident response | Authentication triage, timeline, correlation and response decisions; low severity, no confirmed compromise |
| [SOC-006](Case-Studies/SOC-006-Portfolio-Case-Study.docx) | Troubleshooting and maintenance | Audit policy improvements, controlled account-event validation, backup and file-level recovery |

SOC-001 is intentionally excluded because the original case artifacts were not located in the searched locations. Case IDs have been retained for traceability.

The investigations use Windows event IDs, Wazuh rules, record identifiers, timestamps and context to assess alerts. Automated MITRE ATT&CK labels are treated as analytical leads, not proof of adversary behavior. The authentication investigations did not establish brute force, unauthorized account use or confirmed compromise.

## Selected evidence

The linked images are reviewed portfolio copies, not complete forensic exports.

| Evidence | Screenshot |
| --- | --- |
| Wazuh manager and endpoint health | [Manager active](Screenshots/02-Wazuh-Manager-Active.png) / [Windows agent active](Screenshots/03-Windows-Agent-Active.png) |
| Sysmon and authentication alert review | [Sysmon events](Screenshots/04-Sysmon-Events.png) / [Authentication detection](Screenshots/05-Authentication-Detection.png) |
| Custom detection testing | [Rule configuration](Screenshots/06-Custom-Detection-Rule.png) / [Positive test](Screenshots/07-Positive-Rule-Test.png) / [Negative tests](Screenshots/08-Negative-Rule-Test.png) |
| Investigation and final validation | [Incident timeline](Screenshots/09-Incident-Investigation.png) / [Final Windows events](Screenshots/12-Final-Detection-Test.png) / [Wazuh alerts](Screenshots/12a-Final-Wazuh-Alerts.png) |
| Backup and recovery | [Windows backup](Screenshots/10-Backup-Verification.png) / [Ubuntu backup](Screenshots/10a-Ubuntu-Backup-Verification.png) / [Ubuntu recovery](Screenshots/11-Recovery-Validation.png) / [Windows recovery](Screenshots/11a-Windows-Recovery-Validation.png) |
| Virtual machine baselines | [Final snapshot](Screenshots/13-Final-Snapshot.png) |

[Browse all 21 screenshots](Screenshots/) or consult the [evidence register](Documentation/SOC-Evidence-Register-v2.0.docx) for the screenshot inventory. The public correlation screenshots are deliberately redacted; the underlying raw records remain private.

## Incident response and evidence handling

The lab applies a practical workflow: alert identification, triage, source-event correlation, severity assessment, proportionate response, evidence preservation and follow-up documentation. Windows EVTX exports, UTC timelines, Wazuh JSON/JSONL, configuration excerpts and SHA256 manifests were retained separately from the portfolio.

Hash verification supports consistency with recorded manifests, not forensic provenance or completeness. Local backups were tested at file level; full VM and live-service recovery were not demonstrated. VirtualBox snapshots provide local rollback points, not independent backups.

Public copies exclude raw security logs, original unredacted screenshots, private backups, agent authentication keys and other credentials. An allowlist-based `.gitignore` reduces accidental tracking of new files; it does not prevent sensitive content from being placed inside an approved filename or forcibly staged.

## Repository structure

```text
SOC-Home-Lab/
|-- Architecture/       # PNG and SVG architecture diagrams
|-- Case-Studies/       # Five Word case studies
|-- Detection-Rules/    # Rule, test inputs, results and documentation
|-- Documentation/      # Technical setup and evidence register
|-- Reports/            # Final project report
|-- Screenshots/        # 21 reviewed evidence images
|-- .gitignore          # Explicit file allowlist
`-- README.md           # Project overview
```

## Skills demonstrated

- SOC monitoring, alert triage and Windows event analysis
- Wazuh deployment, agent enrollment and detection rule validation
- Sysmon telemetry, Windows audit policy and event-to-alert correlation
- Linux administration, virtualization and firewall verification
- Incident response documentation, evidence integrity and local recovery checks
- Technical reporting, privacy-aware publication and Git repository preparation

## Limitations and future improvements

| Known limitation | Next improvement |
| --- | --- |
| One monitored endpoint; no indexed search or dashboard | Expand coverage when hardware permits |
| Full-event archive logging disabled; negative live ingestion unverified | Validate receipt of negative controls in an authorized lab |
| Historical log compression and malformed JSON issues; indexer warnings | Investigate rotation, corruption and recurring warnings |
| Exact authentication root causes unconfirmed; SOC-001/SOC-002 evidence gaps | Preserve records earlier and improve correlation documentation |
| Credential Validation auditing enabled; event 4776 generation not demonstrated | Perform a controlled audit validation |
| RAV antivirus removal unresolved | Use vendor-supported remediation while retaining active protection |
| Circular log overwrite, local-only backups and no full VM recovery test | Implement independent encrypted backups and a controlled restore exercise |

The project demonstrates a functioning, constrained SOC monitoring workflow. It does not claim enterprise readiness, complete attack coverage or production detection accuracy.

## Documentation and further reading

- [Final project report](Reports/SOC-Home-Lab-Final-Project-Report.docx)
- [Technical setup documentation](Documentation/SOC-Technical-Setup-Documentation.docx)
- [Evidence register v2.0](Documentation/SOC-Evidence-Register-v2.0.docx)
- [Detection rule documentation](Detection-Rules/README.md)

Technical reference resources for further study: [Wazuh documentation](https://documentation.wazuh.com/), [Microsoft Sysmon](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon), [MITRE ATT&CK](https://attack.mitre.org/), and [NIST SP 800-61 Rev. 3](https://csrc.nist.gov/pubs/sp/800/61/r3/final). These are reference resources, not claims of compliance or independent validation.

---

**Purpose:** Authorized cybersecurity education and SOC analyst internship portfolio.
