# Relevant Datasets and Evaluation Metrics

## Datasets identified

| Dataset | Used by | Relevance | Our use |
|---|---|---|---|
| WildChat (user-GPT conversations) | Mireshghallah et al. (2024) | Shows what private data people type into chatbots | Reference only. Not uploaded, because it contains personal information |
| ShareGPT conversations | Mireshghallah et al. (2024) | Comparison sample of chatbot conversations | Reference only |
| Kaggle URL dataset | El-Hajj and Mirza (2024) | Used to test an SME security tool | Not used. Different purpose |
| Our sample prompts | This project | Safe prompts and prompts with fake private data | Planned test data in 05_Data_or_Sample_Input |

## Metrics identified

| Metric | Meaning in our project | Source |
|---|---|---|
| Precision | Of the prompts flagged, how many really contained private data | El-Hajj and Mirza (2024) |
| Recall | Of the prompts with private data, how many were caught | El-Hajj and Mirza (2024) |
| F1-score | One score that balances precision and recall | Course methodology handbook, Table 7 |
| False positive rate | Safe prompts that were wrongly flagged | Course methodology handbook, Table 7 |

Accuracy is not used alone. It can look high even when many leaks are missed, if most prompts are safe.
