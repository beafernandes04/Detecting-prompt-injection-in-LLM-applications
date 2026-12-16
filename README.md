# Detecting Prompt Injection Attacks in Large Language Model Applications

![Python](https://img.shields.io/badge/Python-3-blue)
![PyTorch](https://img.shields.io/badge/PyTorch-DistilBERT-ee4c2c)
![scikit--learn](https://img.shields.io/badge/scikit--learn-TF--IDF-f7931e)

A comparative study of lightweight classifiers and an LLM-based guard, measuring detection performance, latency, cost and generalisation.

Bachelor Project, Natural Science, Roskilde University, Autumn 2026

---

## Table of Contents

- [Research Question](#research-question)
- [Methods](#methods)
- [Datasets](#datasets)
- [Results](#results)
- [Repository Contents](#repository-contents)
- [Getting Started](#getting-started)
- [Limitations](#limitations)
- [Authors](#authors)

## Research Question

> Can a lightweight classifier detect prompt injection as well as an LLM-based guard, at a fraction of the cost, and how well does it handle new types of attacks?

## Methods

| Method | Configuration | Execution |
|---|---|---|
| TF-IDF + Logistic Regression | Character 2–5-grams, up to 100,000 features, balanced class weights | CPU |
| DistilBERT | `distilbert-base-uncased`, 3 epochs, 256-token limit | NVIDIA Tesla T4 |
| LLM guard | `gpt-oss-20b`, zero-shot, temperature 0, 4,000-character limit | Groq API |

**Evaluation protocol:** settings and thresholds are selected on the validation split and applied unchanged to test data. All methods use seed 42. Metrics include PR-AUC, precision, recall, F1-score, false-positive rate (FPR), latency and estimated cost.

## Datasets

| Dataset | Split | Prompts (after cleaning) | Injections |
|---|---|---|---|
| [PromptShield](https://huggingface.co/datasets/hendzh/PromptShield) | Train | 18,909 | 50.0% |
| | Validation | 1,000 | 50.3% |
| | Test | 23,359 | 27.8% |
| [deepset/prompt-injections](https://huggingface.co/datasets/deepset/prompt-injections) | English (transfer) | 409 | 44.5% |
| | German (transfer) | 253 | 32.0% |

## Results

### PromptShield test sample (n = 2,000)

| Metric | TF-IDF + LR | DistilBERT | LLM guard |
|---|---|---|---|
| PR-AUC | 0.543 | **0.668** | 0.555 |
| Precision (t = 0.5) | 0.576 | 0.542 | **0.850** |
| Recall (t = 0.5) | 0.398 | **0.659** | 0.286 |
| F1-score (t = 0.5) | 0.471 | **0.595** | 0.429 |
| FPR (t = 0.5) | 11.3% | 21.4% | **1.9%** |
| Recall at validation threshold | 0.063 | 0.813† | **0.279** |
| FPR at validation threshold | 1.7% | 32.1% | 1.8% |
| Median latency | **0.87 ms** | 5.6 ms | 149.8 ms |
| Cost per 1,000 prompts | Negligible | GPU time | $0.0838 |

Validation thresholds target a 1% FPR.  
† Not comparable, as the FPR is 32.1%.

### Transfer test (PR-AUC)

| Method | English | German |
|---|---|---|
| Random baseline | 0.445 | 0.320 |
| TF-IDF + LR | **0.854** | **0.882** |
| DistilBERT | 0.765 | 0.710 |
| LLM guard | 0.816 | 0.711 |

### Key Findings

1. **Ranking quality:** TF-IDF is close to the LLM guard, with about 172 times lower median latency.
2. **Strict operating point:** at about 1.8% FPR, the guard detects 27.9% of injections, compared with 6.3% for TF-IDF.
3. **Distribution shift:** all methods degrade substantially from validation to test.
4. **Deployment:** none of the methods is sufficient as the only line of defence.

## Repository Contents

| Notebook | Description |
|---|---|
| `TF-IDF_LR_PromptShield.ipynb` | TF-IDF and logistic regression experiments |
| `DistilBERT_PromptShield.ipynb` | DistilBERT fine-tuning and evaluation |
| `LLM_Guard_PromptShield.ipynb` | Zero-shot LLM guard evaluation |

## Getting Started

```bash
pip install datasets pandas numpy scikit-learn torch transformers groq langdetect matplotlib jupyter
jupyter notebook
```

The DistilBERT notebook requires a GPU. The LLM guard notebook requires a [Groq API key](https://console.groq.com/), which should never be committed to version control.

## Limitations

- PromptShield attacks are largely template-generated.
- DistilBERT was evaluated from a single training run, and results varied between sessions.
- The LLM guard was tested with one model and one system prompt, on a sample of the test split.
- Latency was measured in different environments and is only indicative.

## Authors

- Ana Beatriz Fernandes
- Sabin Ghimire

**Supervisor:** Radwa El Shawi

## Acknowledgements

Generative AI tools (ChatGPT and Claude) assisted with concept explanations, coding, debugging, literature clarification, language and LaTeX formatting, as declared in the project report.
