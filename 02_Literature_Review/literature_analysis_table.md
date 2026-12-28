# Literature Review Analysis Table

This table matches Table 2.1 in Chapter 2.

## Theme 1: AI data leakage

| Study | Method | Data | Main findings | Limitation |
|---|---|---|---|---|
| Jones et al. (2025) | Literature-based taxonomy grouped by confidentiality, integrity and availability | Prior studies, cybersecurity reports and industry analyses; no experiment | Prompt attacks can expose sensitive information, change outputs and disrupt service. Suggested controls include access control, output audits and prompt monitoring | Taxonomy not tested in a deployed system |
| Oh et al. (2025) | Conceptual framework (CIA+) adding transparency, accountability, robustness and ethics | Existing research; no dataset | CIA+ gives a broader way to secure AI across its lifecycle | No prototype or measured evaluation |
| Puthal et al. (2025) | Survey article (narrative discussion); no formal review method stated | Published literature; selection not stated | Shadow AI risks include sensitive data exposure, data leakage, compliance breaches and a larger attack surface | No experiment or tested framework; authors call for tools to identify and manage shadow AI |
| Mireshghallah et al. (2024) | Automatic PII detection, GPT-4 labelling of tasks and topics, and manual checks | WildChat (one million user-GPT conversations); 5,000-conversation sample labelled, plus smaller WildChat and ShareGPT samples | PII appeared in 48% of translation queries and 16% of code-editing queries. PII detection alone missed many sensitive topics | English only; general users, not company staff; user behaviour changes over time |

## Theme 2: Staff behaviour and shadow AI use

| Study | Method | Data | Main findings | Limitation |
|---|---|---|---|---|
| Silic et al. (2025) | Mixed methods | Survey of 140 professionals and interviews with 10 executives | Shadow AI is a sociotechnical governance failure. It brings risks to data privacy, bias, hallucination and governance drift, with responsibility gaps in areas such as HR and legal | Relatively small sample; not focused on SMEs in Malaysia |
| Waters-Lynch et al. (2025) | Conceptual paper with testable propositions | Existing theory; no dataset identified in the abstract | Hidden AI use can be useful innovation, so organisations need governance that encourages staff to reveal it | Propositions still need testing |
| Ahn et al. (2026) | Scoping review (Arksey and O’Malley; PRISMA-ScR) | 39 sources from five databases plus grey literature | Employees often expose sensitive data during routine work. Current controls do not fit generative AI well. Six incident types were proposed, including data leakage | Relies on self-reported behaviour; SMEs may under-report; screening was not independent |
| Palanisamy et al. (2024) | Survey analysed with PLS-SEM | 346 employees in three Malaysian critical infrastructure agencies | Perceived mandatoriness, self-efficacy and psychological ownership predicted compliance. Security culture had no significant direct effect | Three public agencies only; not private SMEs |
| Wong et al. (2022) | Survey (PLS-SEM) with follow-up interviews | Malaysian SMEs | Cybersecurity awareness and policy awareness are important to compliance attitudes | Measures attitudes, not actual behaviour; cross-sectional |
| Balagopal and Mathew (2024) | Systematic literature review | Studies published from 2012 to 2023 | Found 47 factors for compliance, 41 for violations and 14 shared by both | Factors not tested together in one population; more work needed on remote and hybrid work |

## Theme 3: Risk frameworks and SMEs

| Study | Method | Data | Main findings | Limitation |
|---|---|---|---|---|
| Rana et al. (2024) | FAIR-modified attack trees using impact, likelihood, depth, countermeasures and asset value | Example network with assumed values; no real dataset | Produces a risk score and loss estimate for each asset and for the whole network | Uses illustrative values; reputation is left for future work |
| Cheimonidis and Rantos (2023) | Systematic literature review | 50 models from Scopus (271 records found; searched 21 May 2023) | 24 of 50 models used AI or machine learning and 42 used quantitative analysis | One database only; most models made little use of threat intelligence or historical data |
| El-Hajj and Mirza (2024) | Threat-based framework plus a web tool with a Random Forest URL classifier | 120,000 URLs from a Kaggle dataset; one expert consultation; usability test with 10 participants | The tool reported 98% accuracy. Some users found the technical language difficult | Covers malware, web attacks and phishing only; no SME pilot carried out |
| Abd Goni and Harun (2026) | Systematic literature review and conceptual framework | 30 articles published from 2022 to 2026 | Proposes a framework combining agility, SME suitability and security analytics | Conceptual; not yet piloted in Malaysian SMEs |
| Mohd Rasdi and Umar Baki (2025) | Qualitative multiple case study with semi-structured interviews | Six participants from six SMEs in different sectors (Malaysian SME setting) | Data privacy and protection is a major concern, and firms must comply with laws such as the Personal Data Protection Act | Only six SMEs, so results cannot be generalised |
