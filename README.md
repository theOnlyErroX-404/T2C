# Threat to Control

Reads a threat report, finds the **MITRE ATT&CK techniques** in it, and connects them to **NIST 800-53 controls** in an Excel risk register.

> "The ransomware encrypted files on the server and deleted the volume shadow copies."

| Technique | Level | Other possible techniques | Key controls |
|---|---|---|---|
| T1490 Inhibit System Recovery | `check first` | T1486 Data Encrypted for Impact, T1485 Data Destruction | CP-10 System Recovery and Reconstitution, CP-09 System Backup, SI-07 Software, Firmware, and Information Integrity, AC-02 Account Management, CM-07 Least Functionality |

It helps an analyst to start faster. It does not replace one: a person must check every row.

## A real example

[`risk_register_safepay.xlsx`](example/risk_register_safepay.xlsx) is what the tool made from the FBI and CISA advisory about the
[SafePay ransomware](https://www.ic3.gov/CSA/2026/261020.pdf). Download it to open it in Excel. This is a part of it:

![Seven rows of the risk register: technique, level, the sentence from the report, key controls, and empty columns for the company to fill in](images/risk_register.png)

- 26 of the 34 rows are techniques that the authors wrote themselves. The other 8 are the tool's own suggestions, for example **AnyDesk and
  TeamViewer** as T1219 Remote Access Tools.
- The last five columns are empty on purpose. They depend on the company, not on the report.
- The model saw this advisory during training, so this shows what the output looks like, not how good the model is. For that, see below.

## How it works

1. **A filter** asks: does this sentence describe an attack?
2. **Four models together** ask: which technique is it? Three are fine-tuned [SecureBERT 2.0](https://huggingface.co/cisco-ai/SecureBERT2.0-base) models, and one is a simple model that only looks at words.
3. **Official lists** give the controls, so the model cannot invent one. A key control must fit MITRE's own mitigations for the technique, and also be in the official ATT&CK to NIST 800-53 mapping.

The model knows all 706 techniques of ATT&CK 20.2. It learned from 12,192 labeled sentences from real reports.

## The risk register

| Level | Meaning |
|---|---|
| `in the report` | The authors wrote this technique number themselves |
| `strong` | The model is sure, and it has seen enough real examples of this technique |
| `check first` | Read the sentence yourself before you use the row |

Sentences that look like an attack but are not used in the register get their own sheet. The parts of the report that the tool left out are named
in the last sheet.

## How good is it?

Tested once on 1,280 sentences from 77 reports that the model had never seen, including the FBI and CISA advisories of 2026.
The numbers show how often the right technique is in the top 3.

![Bar chart of the closed test: Threat to Control is better than the simple model on all five sources, 76.5% against 70.5% on average](images/closed_test.png)

| Source | Simple model | Threat to Control |
|---|---|---|
| FBI and CISA advisories 2026 | 54.6% | **65.3%** |
| AnnoCTR | 68.1% | **74.6%** |
| CTI-HAL | 74.3% | **76.0%** |
| CTI-Rationale | 68.9% | **75.6%** |
| TRAM | 86.6% | **90.9%** |
| **Average** | 70.5% | **76.5%** |

On whole reports, 64.3% of the shown rows name the right technique or one of the same family. It finds 47.9% of the techniques in a report,
and 76.2% if you count the "other possible" ones.

After the test, the final model was trained again with the same recipe on all the data, including the test reports, plus 1,572 new sentences
from company reports. So the final model itself cannot be measured, and these numbers are the best estimate for it.

The new sentences had to pass a rule that was written first: help the weak techniques by at least 1 point, and not lower the average. On the
validation reports, with the simple model, weak techniques went from 46.4% to 48.2%, and the average from 70.9% to 71.0%, so they passed.

**It was a close call.** When we repeated the project from zero, notebook 1b found the same sentences again. The weak techniques gained 1.4
points, but the average lost 0.2 (70.9% to 70.7%), and the same rule said no. So the gain for weak techniques is small, and the average does not
really change. We kept the model that was already trained with these sentences. If notebook 1b tells you `LEAVE OUT`, that is
normal: the last training also works without these sentences.

### On two brand new reports

Two reports published after we collected the data. The tool hid the list of techniques that the authors wrote, and the final model had to
find them alone. Two reports are too few for a score, but they show how the tool behaves on something new.

| Report | Found | Found or suggested as possible | Rows with the right technique | Right or same family |
|---|---|---|---|---|
| [BGD e-GOV CIRT](https://cirt.gov.bd/media?id=.pdf%2FADV-2026-12-23_160802-0.pdf), 23 December 2026 | 13 of 25 | 20 of 25 | 13 of 21 | 18 of 21 |
| [Acronis](https://staticfiles.acronis.com/downloads/f4ac6eeae76bb39628ca00a8a0aa0c42), 10 December 2026 | 17 of 30 | 24 of 30 | 17 of 21 | 18 of 21 |

"Right" means that the authors of the report listed the same technique. All 9 rows with the level `strong` were right.

These are real rows from the two registers, good and bad. The first column is in our own words, because the text belongs to the publishers.

| What the report describes | The tool's answer | Level | Key controls | Right? |
|---|---|---|---|---|
| Malware that a scheduled task brings back every few minutes | T1053.005 Scheduled Task | `strong` | RA-05, AC-02, AC-06, CM-06 | Yes |
| A page added to the website, so the attackers can return after patching | T1505.003 Web Shell | `strong` | AC-02 | Yes |
| New admin users on the server | T1136.001 Local Account | `check first` | IA-02, AC-02, AC-06 | Yes |
| Microsoft Defender told to ignore a folder | T1685 Disable or Modify Tools | `check first` | RA-05, SI-07, CA-07, AC-02, CM-07 | Yes |
| A second server, used when the first one does not answer | T1008 Fallback Channels | `check first` | SI-04 | Yes |
| A Windows download service used to fetch more files | T1197 BITS Jobs | `check first` | SC-07, AC-04, AC-02, CM-06 | Yes |
| Advice to change passwords after the attack | T1078 Valid Accounts | `check first` | SA-08, SA-11, IA-05, IA-02, AC-02 | **No**, this is advice, not an attack |
| Web requests to the attackers' server | T1095 Non-Application Layer Protocol | `check first` | SC-07, AC-04, CA-07, SI-04 | **No**, it is T1071.001 Web Protocols |

T1008 and T1197 are rare: the model had only 17 and 5 real examples of them.

To try this on your own report, set `HIDE_NUMBERS = True` in the tool.

## Use it

It runs on Kaggle with the free GPU.

| Step | Notebook | Result | Time |
|---|---|---|---|
| 1 | [`t2c_1_dataset.ipynb`](notebooks/t2c_1_dataset.ipynb) | The dataset, built from public sources | 15 minutes |
| 2 | [`t2c_1b_more_reports.ipynb`](notebooks/t2c_1b_more_reports.ipynb) | More examples from company reports | 45 minutes |
| 3 | [`t2c_2b_last_training.ipynb`](notebooks/t2c_2b_last_training.ipynb) | The final model | 4 hours, GPU |
| 4 | [`t2c_3_tool.ipynb`](notebooks/t2c_3_tool.ipynb) | `risk_register.xlsx` for your report | 2 minutes |

Attach the output of each step to the next one with **Add Input**. In step 4, put a link, a PDF name or a text in `REPORT`.
Websites change and new advisories come out, so a new run can get slightly different data and test scores than ours.

[`t2c_2_model.ipynb`](notebooks/t2c_2_model.ipynb) is the test behind the numbers above. You do not need it to use the tool.

For step 1, you can also accept the terms of [CTI-Rationale](https://huggingface.co/datasets/EbruResul/CTI-Rationale) and attach
`cti_rationale_gold_v2.jsonl`. The results above used it.

## Data

| Source | Licence |
|---|---|
| [TRAM](https://github.com/center-for-threat-informed-defense/tram) | Apache 2.0 |
| [AnnoCTR](https://github.com/boschresearch/anno-ctr-lrec-coling-2024) | CC BY-SA 4.0 |
| [CTI-HAL](https://github.com/dessertlab/CTI-HAL) | CC BY 4.0 |
| [CTI-Rationale](https://huggingface.co/datasets/EbruResul/CTI-Rationale) | Labels CC BY 4.0, text belongs to the publishers |
| [FBI and CISA advisories](https://www.ic3.gov/CSA) | US government publications |
| Reports of ESET, Zscaler, Trend Micro and other companies | Text belongs to the companies |
| [MITRE ATT&CK](https://github.com/mitre-attack/attack-stix-data) 20.2 | [ATT&CK terms of use](https://attack.mitre.org/resources/legal-and-branding/terms-of-use/) |
| [ATT&CK to NIST 800-53 mapping](https://github.com/center-for-threat-informed-defense/mappings-explorer) | Apache 2.0 |

ATT&CK is © The MITRE Corporation. It is reproduced and distributed with the permission of The MITRE Corporation.

The dataset is **not** in this repository, because it contains sentences from company reports. Steps 1 and 2 build it for you.
The trained model is not shared either, so you need step 3 before you can use the tool.

## Limits

- Rare techniques are found much less often than common ones. On the 2026 advisories, only 21.7% of the techniques were found (59.4% with the possible ones).
- Authors do not list every technique in their report, so some rows counted as wrong are really in the text.
- One sentence is read at a time, so a technique explained over several sentences can be missed.
- It sometimes reads advice for defenders as if it were an attack. Check the sentence, not only the technique.
- It reads English only, and no scanned PDFs.
- The official control mapping was made for ATT&CK 16.1. 240 techniques have no official mapping.
- The table that links MITRE's mitigations to NIST controls is our own work, and no expert reviewed it.

## Next steps

- More real examples of rare techniques. Only 89 of the 706 techniques have 30 or more.
- Read a few sentences together instead of one.
- A review of the mitigation to control table by a GRC expert.

## Licence

The code is under the [MIT licence](LICENSE). The data sources keep their own licences, listed in the table above.
