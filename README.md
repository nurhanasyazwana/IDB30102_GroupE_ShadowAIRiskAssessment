# A Shadow AI Risk Assessment Framework to Prevent Data Leakage in Malaysian SMEs

IDB30102 Research Methodology, Assignment 2, October 2026
Universiti Kuala Lumpur, Malaysian Institute of Information Technology (UniKL MIIT)

## Group

- **Group:** E
- **Assigned research area:** Information Security
- **Members:**
  - Nur Hana Syazwana binti Abdullah
  - Yusra Amirah binti Mohd Arifin
  - Alyssa Sofea binti Raymond
  - Muhamad Shafiq Izzudin bin Misran

## Research Problem

Shadow AI means staff using AI tools, such as chatbots, without company approval.

1. Staff may enter sensitive data into unapproved AI tools, so the company loses control of that data.
2. Malaysian SMEs lack a simple and tested way to assess this risk.

## Research Aim

To develop and evaluate a simple shadow AI risk assessment framework that helps Malaysian SMEs reduce data leakage.

## Research Objectives

| No. | Objective |
|---|---|
| RO1 | To analyse existing studies on AI data leakage, staff behaviour and risk assessment, and identify shadow AI risk factors for Malaysian SMEs |
| RO2 | To develop a shadow AI risk assessment framework, supported by a prototype that checks prompts for private data |
| RO3 | To evaluate the framework by its coverage of relevant ISO/IEC 27001:2022 controls, and the prototype against a keyword filter |

## Proposed Solution

- **Framework:** helps an SME score shadow AI risk by likelihood and impact, then choose suitable controls.
- **Prototype checker:** a small Python program that warns the user when a prompt contains private data.

## Methodology

- **Research methodology:** Threat Modelling and Risk Assessment
- **Development model:** Prototyping, for the Python checker only

## Proposed Evaluation Plan

| Part | Baseline | Test data | Measures |
|---|---|---|---|
| Framework | ISO/IEC 27001:2022 controls | Framework controls | Control coverage |
| Prototype | Simple keyword filter | Sample prompts, some safe and some with fake private data | Precision, recall, F1-score, false positive rate |

## Proposed System Architecture

User prompt → private data check → risk score → allow or warn → suggested control

The full diagram and flowchart will be in `03_Architecture_and_Flowchart/`.

## Repository Contents

| Folder | Content | Objective | Status |
|---|---|---|---|
| [01_Research_Papers](01_Research_Papers/) | Details and links for 15 papers | RO1 | Added |
| [02_Literature_Review](02_Literature_Review/) | Analysis tables, research gap, datasets and metrics | RO1 | Added |
| `03_Architecture_and_Flowchart` | Architecture diagram and flowchart | RO2 | Planned |
| `04_Source_Code` | Python prompt checker | RO2 | Planned |
| `05_Data_or_Sample_Input` | Sample prompts with fake data | RO3 | Planned |
| `06_Results_or_Expected_Output` | Expected output and evaluation results | RO3 | Planned |
| `07_References` | Full APA reference list and resources | All | Planned |

## Tools Expected to Be Used

- Python 3 for the prompt checker
- draw.io for diagrams
- GitHub for version control

## How to Run the Code

Instructions will be added with the source code.

## Data Notice

No real personal or company data is used. All private data in the sample prompts is fake.
