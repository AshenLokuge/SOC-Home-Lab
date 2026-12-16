# Wazuh Custom Detection — Rule 100100

**SOC Home Lab | SOC-004 | Detection Engineering**

A controlled detection-engineering exercise demonstrating JSON event decoding, custom rule design, positive and negative testing, live alert validation and evidence preservation in a Wazuh Manager-only lab. This rule detects a synthetic training marker; it is not a production threat detection or a simulation of an actual attack.

## Environment

- Wazuh Manager / Logtest: v4.14.11 (observed during the lab)
- Ubuntu Server 24.04.5 LTS; VirtualBox; manager-only deployment
- Windows 11 endpoint, Wazuh agent 001; the custom live tests ran locally on the manager (agent 000), not on the Windows endpoint
- Manager alert logging threshold: level 3; JSON and text alert output enabled

## Files

| File | Purpose |
| --- | --- |
| [local_rules.xml](local_rules.xml) | Sanitized excerpt containing the custom rule only; not the complete manager rule file. |
| [test-events.jsonl](test-events.jsonl) | Eight reconstructed synthetic inputs: four offline and four live examples. |
| [Detection-Rule-Test-Results.csv](Detection-Rule-Test-Results.csv) | Historical expected and observed outcomes, with evidence limitations and JSONL line references. |
| [SOC-Detection-Engineering.docx](SOC-Detection-Engineering.docx) | Detailed detection design, testing and evidence documentation. |

## Detection logic

```xml
<group name="soc_lab,">
  <rule id="100100" level="3">
    <decoded_as>json</decoded_as>
    <field name="lab_marker">^SOC_TRAINING$</field>
    <description>SOC lab training marker</description>
  </rule>
</group>
```

The JSON decoder extracts `lab_marker`. The anchored pattern is intended to match the exact training value `SOC_TRAINING`, rather than a longer value or a marker in a different field. A matching event triggers rule 100100 at level 3. A nonmatch does not imply that no other Wazuh rule can generate an alert. There is no MITRE ATT&CK mapping for this synthetic marker.

Historical live data flow:

`/var/log/soc-lab-training.json` → Wazuh Logcollector → JSON decoder → Rule 100100 → `/var/ossec/logs/alerts/alerts.json`

## Historical validation results

Tests were recorded on 9 December 2026 UTC (10 December local time for late events). These results come from the original SOC-004 report and were not rerun while preparing the portfolio.

### Offline Logtest

| Test | Input | Expected and observed | Status |
| --- | --- | --- | --- |
| TC-001 | `lab_marker=SOC_TRAINING` | Rule 100100 matched | PASS |
| TC-002 | `lab_marker=NORMAL` | No match for rule 100100 | PASS |
| TC-003 | `lab_marker=SOC_TRAINING_TEST` | No match for rule 100100 | PASS |
| TC-004 | `message=SOC_TRAINING` | No match for rule 100100 | PASS |

**4/4 offline tests passed (1 positive, 3 negative).** This is a small controlled test result, not a production accuracy metric.

### Live manager-local tests

| Test suffix | Marker | Observed outcome |
| --- | --- | --- |
| LIVE-001 | `SOC_TRAINNING` | No custom alert observed; ingestion unverified |
| LIVE-002 | `SOC_TRAINING` | Rule 100100 alert, level 3 |
| LIVE-003 | `NORMAL` | No custom alert observed; ingestion unverified |
| LIVE-004 | `SOC_TRAINING` | Rule 100100 alert |

Live test identifiers use the prefix `SOC004-`. LIVE-001 preserves an original typing error as a nonmatching sample. Both intended positive live events generated custom alerts (2/2). Neither negative sample produced an observed custom alert, but archive logging was disabled and their ingestion was not independently confirmed. Therefore, a 100% live test pass rate is not claimed.

Representative alert: `SOC004-LIVE-002`, agent 000, rule 100100, level 3, at `2026-12-09T19:58:11.547Z`. The original investigation correlated the test identifier and source path with the alert.

## Optional offline reproduction in an authorized lab

This is reproduction guidance, not a claim of a new test run. Use an isolated Wazuh lab where the rule is already loaded, or have the lab administrator review and merge the excerpt into the existing rules configuration with backups and configuration validation. Do **not** overwrite the existing `local_rules.xml` with this portfolio excerpt. Confirm that rule ID 100100 is not already used for another rule.

On the Ubuntu manager, start the interactive test utility:

```bash
sudo /var/ossec/bin/wazuh-logtest
```

Enter the first four JSON objects from `test-events.jsonl`, one at a time:

```json
{"lab_marker":"SOC_TRAINING"}
{"lab_marker":"NORMAL"}
{"lab_marker":"SOC_TRAINING_TEST"}
{"message":"SOC_TRAINING"}
```

Check Phase 3 for rule ID 100100 on the positive input. For the other three inputs, confirm that rule 100100 does not match. Exit with Ctrl+D. Offline Logtest does not demonstrate live ingestion or live alert persistence. The remaining four JSONL records are historical live test examples, not evidence of a new event injection. No live injection is required for portfolio review.

## Evidence and related case study

- [Custom rule screenshot](../Screenshots/06-Custom-Detection-Rule.png)
- [Positive Logtest screenshot](../Screenshots/07-Positive-Rule-Test.png)
- [Negative Logtest screenshot](../Screenshots/08-Negative-Rule-Test.png)
- [SOC-004 portfolio case study](../Case-Studies/SOC-004-Portfolio-Case-Study.docx)

The original case documented successful SHA256 checks for four private evidence files: `source.jsonl`, `live-alerts.jsonl`, `local_rules.xml`, and `logcollector-config.txt`. Those checks were not repeated during portfolio preparation. Hash comparisons establish consistency with a saved manifest, not source authenticity or completeness. The reconstructed inputs and rule excerpt are not substitutes for the original hashed evidence.

## Limitations and lessons learned

- Synthetic samples validate a narrow rule condition; they do not establish real-world attack coverage or detection accuracy.
- Negative live event ingestion was not independently verified. Full event archiving was disabled.
- Historical indexer warnings and log compression issues remained documented limitations.
- Configuration validation and structured filtering matter: the original exercise corrected an XML closing-tag error, a misplaced log collection block and a mistyped marker, and excluded unrelated sudo alerts using structured fields.
- Keep raw logs, credentials, agent keys, private configuration backups and original screenshots outside the public repository. Review sanitized screenshot copies and document metadata before publication.

This folder demonstrates custom rule development, controlled validation and honest reporting of evidence gaps. It is intended for education and a cybersecurity internship portfolio.
