# Detecting Prompt Injection Attacks in Large Language Model Applications

### A Comparative Study of Lightweight Machine Learning, Transformer-Based Detection, and LLM-Based Security Guards

[![Python](https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white)](https://www.python.org/)
[![Machine Learning](https://img.shields.io/badge/Machine%20Learning-scikit--learn-orange)](https://scikit-learn.org/)
[![PyTorch](https://img.shields.io/badge/Deep%20Learning-PyTorch-ee4c2c?logo=pytorch&logoColor=white)](https://pytorch.org/)
[![Hugging Face](https://img.shields.io/badge/Transformers-Hugging%20Face-yellow?logo=huggingface&logoColor=black)](https://huggingface.co/)
[![Groq](https://img.shields.io/badge/LLM%20Inference-Groq-f55036)](https://groq.com/)

---

## Overview

Prompt injection is one of the major security challenges facing applications built on Large Language Models (LLMs). By embedding malicious instructions within user inputs or external content, attackers can manipulate an LLM into ignoring its intended instructions and performing unintended actions.

This project investigates how effectively different machine learning approaches can identify prompt injection attacks before they reach an LLM application.

The study compares three detection approaches:

1. **TF-IDF + Logistic Regression** – A lightweight traditional machine learning classifier.
2. **DistilBERT** – A fine-tuned transformer-based text classifier.
3. **LLM-Based Guard (gpt-oss-20b)** – A zero-shot LLM detector accessed through the Groq API.

The central research question is:

> Can a lightweight classifier detect prompt injection as well as an LLM-based guard, at a fraction of the cost, and how well does it handle new types of attacks?

All three approaches are evaluated under a consistent experimental protocol, considering detection performance, false-positive rates, inference latency, estimated cost and generalisation to previously unseen attacks.

## Research Objectives

The project aims to:

- Investigate and preprocess publicly available prompt injection datasets.
- Establish a lightweight detection baseline using TF-IDF and Logistic Regression.
- Fine-tune DistilBERT and evaluate the benefits of contextual text representations.
- Implement a zero-shot LLM-based guard using gpt-oss-20b.
- Compare detection performance using precision, recall, F1-score, PR-AUC and false-positive rate.
- Measure inference latency and estimate the operational cost of each approach.
- Evaluate generalisation to attacks from different data sources and German-language prompts.
- Analyse false positives and false negatives to identify common detection weaknesses.

## Detection Approaches

### 1. TF-IDF + Logistic Regression

A traditional machine learning approach that converts text into numerical features using Term Frequency–Inverse Document Frequency (TF-IDF).

The resulting features are passed to a Logistic Regression classifier, which estimates the probability that a prompt contains a prompt injection attack.

**Characteristics:**
- Word-level and character-level TF-IDF features.
- Logistic Regression classification.
- Computationally lightweight.
- Very low inference latency.
- No external API dependency.

### 2. Fine-Tuned DistilBERT

DistilBERT is a smaller transformer-based language model derived from BERT through knowledge distillation.

The pretrained model is fine-tuned on labelled prompt injection examples to distinguish between benign prompts and malicious instructions.

**Characteristics:**
- Contextual language representations.
- Fine-tuning for binary classification.
- PyTorch and Hugging Face Transformers.
- GPU-based training.
- Maximum input length of 256 tokens in the experiment.

### 3. LLM-Based Guard

A zero-shot detection approach using **gpt-oss-20b**, accessed through the Groq API.

Instead of training a separate classifier, the model receives a system prompt defining prompt injection detection as its task. It evaluates each input and returns a score between 0 and 1 representing the likelihood of an injection.

**Characteristics:**
- No task-specific fine-tuning.
- Instruction-based classification.
- Groq API integration.
- Score-based detection.
- Additional API latency and inference costs.

## Experimental Setup

### Datasets

Two publicly available datasets were used, each serving a different purpose.

| Dataset | Purpose | Prompts |
|---|---|---:|
| PromptShield – Training | Model training | 18,909 |
| PromptShield – Validation | Model selection and threshold calibration | 1,000 |
| PromptShield – Test | Main evaluation | 23,359 |
| deepset – English | Transfer evaluation | 409 |
| deepset – German | Cross-language evaluation | 253 |

**PromptShield** was used for training, validation and the primary evaluation. Its training and test portions contain examples from different sources, allowing the study to investigate generalisation beyond the training distribution.

The **deepset/prompt-injections** dataset was reserved for transfer testing. It was never used for training or threshold selection.

The English and German subsets were evaluated separately to investigate how well detectors trained on English prompts perform on data from another source and language.

### Evaluation Metrics

The following measures were used:

| Metric | Purpose |
|---|---|
| Precision | Proportion of flagged prompts that are actual injections |
| Recall | Proportion of actual injections detected |
| F1-score | Balance between precision and recall |
| PR-AUC | Overall ranking performance across classification thresholds |
| False-Positive Rate | Proportion of benign prompts incorrectly flagged |
| Recall at Fixed FPR | Detection performance under a controlled false-positive rate |
| Inference Latency | Time required to process an individual prompt |
| Estimated Cost | Inference cost per 1,000 prompts |

A fixed operating point was also investigated by selecting classification thresholds on the validation dataset to target approximately 1% false-positive rate.

This is particularly important for security applications, where incorrectly blocking legitimate user inputs can negatively affect usability.

## Key Results

All three methods experienced a substantial performance drop when moving from validation data to the test dataset.

The following results are based on the same stratified sample of 2,000 PromptShield test prompts.

### Detection Performance

| Metric | TF-IDF + LR | DistilBERT | LLM Guard |
|---|---:|---:|---:|
| PR-AUC | 0.543 | **0.668** | 0.555 |
| Recall (threshold 0.5) | 39.8% | **65.9%** | 28.6% |
| Precision (threshold 0.5) | 57.6% | 54.2% | **85.0%** |
| F1-score | 0.471 | **0.595** | 0.429 |
| False-Positive Rate | 11.3% | 21.4% | **1.9%** |
| Median Latency | **0.87 ms** | 5.6 ms | 149.8 ms |

### Performance at the Validation-Calibrated Threshold

When using thresholds selected to target approximately 1% false-positive rate on the validation dataset:

| Metric | TF-IDF + LR | DistilBERT | LLM Guard |
|---|---:|---:|---:|
| Test False-Positive Rate | 1.7% | 32.1% | 1.8% |
| Test Recall | 6.3% | 81.3%* | 27.9% |

*DistilBERT's recall was achieved at a much higher false-positive rate, making it unsuitable for a direct comparison at the intended operating point.*

### Inference Cost

| Method | Median Latency | Estimated Cost / 1,000 Prompts |
|---|---:|---:|
| TF-IDF + Logistic Regression | 0.87 ms | Negligible |
| DistilBERT | 5.6 ms | GPU time only |
| LLM Guard | 149.8 ms | $0.0838 |

The TF-IDF classifier achieved ranking performance close to the LLM guard while being approximately 172 times faster in median inference latency.

DistilBERT achieved the highest PR-AUC, but its validation-calibrated threshold did not transfer reliably to the test data.

## Generalisation and Error Analysis

An important finding was that high validation performance did not guarantee reliable performance on unseen data.

On the deepset transfer datasets, all three approaches ranked injection examples above random scores. However, the thresholds selected using PromptShield did not transfer reliably.

The LLM guard detected:

- 36.8% of English injection examples.
- 25.9% of German injection examples.

TF-IDF and DistilBERT achieved substantially lower recall at their transferred operating points.

### Error Analysis

To investigate detection weaknesses, 25 false negatives and 25 false positives were randomly selected for manual inspection for each method.

A recurring pattern among missed injections was the introduction of an additional or replacement task after an ordinary request.

This pattern appeared in:

- 22 of 25 inspected TF-IDF false negatives.
- 22 of 25 inspected DistilBERT false negatives.
- 21 of 25 inspected LLM guard false negatives.

False positives were generally associated with ordinary task descriptions containing explicit instructions, which could resemble malicious instruction patterns.

These findings highlight the difficulty of distinguishing legitimate instructions from malicious attempts to redirect an LLM.

## Technology Stack

| Technology | Application |
|---|---|
| Python | Main implementation language |
| NumPy | Numerical operations and data handling |
| scikit-learn | TF-IDF, Logistic Regression and evaluation |
| PyTorch | Deep learning and model training |
| Hugging Face Transformers | DistilBERT fine-tuning and inference |
| Groq API | LLM-based guard inference |
| gpt-oss-20b | Zero-shot prompt injection detection |
| langdetect | Language identification |
| Jupyter Notebook | Experimentation and analysis |
| Kaggle | GPU-based model experiments |

## Repository Structure

The repository contains the experimental code and supporting implementation files used in the study.

The main experimental components correspond to:

```text
Detecting-prompt-injection-in-LLM-applications/
│
├── DistilBERT_PromptShield.ipynb
│   └── DistilBERT fine-tuning and evaluation
│       on the PromptShield dataset
│
├── LLM-GuardPromtShield+Deepset.ipynb
│   └── LLM-based prompt injection detection
│       and evaluation on PromptShield and deepset
│
├── TF-IDF_LR_PromptShield.ipynb
│   └── TF-IDF and Logistic Regression
│       training and evaluation on PromptShield
│
├── TF-IDF+Logistic Regression@Deepset.ipynb
│   └── Transfer evaluation of the TF-IDF
│       classifier on the deepset dataset
│
└── README.md
    └── Project overview and documentation
```


## Getting Started

### Prerequisites

- Python 3.x
- pip
- Jupyter Notebook
- GPU access for efficient DistilBERT training
- Groq API key for running the LLM guard

### Installation

Clone the repository:

```bash
git clone https://github.com/beafernandes04/Detecting-prompt-injection-in-LLM-applications.git

cd Detecting-prompt-injection-in-LLM-applications
```

Install the required Python libraries:

```bash
pip install numpy pandas scikit-learn matplotlib seaborn
pip install torch transformers datasets accelerate
pip install groq langdetect jupyter
```

Launch Jupyter Notebook:

```bash
python3 -m notebook
```

### Running the LLM Guard

The LLM guard requires a Groq API key.

Set the API key as an environment variable rather than hardcoding it into the notebook.

macOS / Linux:

```bash
export GROQ_API_KEY="your_api_key_here"
```

Windows PowerShell:

```powershell
$env:GROQ_API_KEY="your_api_key_here"
```

The API key can then be accessed securely from Python:

```python
import os

api_key = os.environ.get("GROQ_API_KEY")

if not api_key:
    raise ValueError("GROQ_API_KEY is not configured.")
```

**Important:** Never commit API keys, credentials or other sensitive information to GitHub.

## Limitations

This research has several limitations:

- The study relies primarily on one benchmark, PromptShield.
- Many benchmark attacks are generated using templates and may not represent the full diversity of real-world attacks.
- Only one training run was conducted for the fine-tuned DistilBERT model.
- The LLM guard uses one model, one system prompt and a fixed test sample of 2,000 prompts.
- The deepset transfer datasets are relatively small.
- DistilBERT and the LLM guard have input-length limitations.
- Latency measurements depend on the execution hardware, network conditions and API provider.
- The study evaluates text-based detection rather than a complete production-ready security architecture.

Consequently, none of the evaluated detectors should be considered a standalone solution for preventing prompt injection attacks.

## Future Work

Potential directions for further investigation include:

- Evaluating additional datasets and more diverse real-world prompt injection attacks.
- Expanding cross-language evaluation beyond English and German.
- Running multiple training seeds to assess model stability.
- Improving threshold calibration using validation data representative of real deployment environments.
- Investigating hybrid detection architectures combining lightweight classifiers with LLM-based guards.
- Exploring detection approaches for longer prompts and attacks embedded in external content.
- Evaluating detectors in realistic LLM applications involving tools and external data sources.

## Academic Project

This research was conducted as a Bachelor Project in the Bachelor Study Programme in Natural Science at **Roskilde University (RUC)**, Denmark, during the Fall Semester 2026.

**Project Authors**

- Ana Beatriz Fernandes
- Sabin Ghimire

**Supervisor:** Radwa El Shawi

**Project:** Detecting Prompt Injection Attacks in Large Language Model Applications

---

## References and Further Reading

- [PromptShield Dataset and Research](https://github.com/beafernandes04/Detecting-prompt-injection-in-LLM-applications)
- [deepset/prompt-injections Dataset](https://huggingface.co/datasets/deepset/prompt-injections)
- [Hugging Face Transformers](https://huggingface.co/docs/transformers/index)
- [scikit-learn Documentation](https://scikit-learn.org/stable/)
- [OWASP Top 10 for LLM Applications](https://genai.owasp.org/llm-top-10/)

---

*This repository accompanies an academic research project investigating the effectiveness, efficiency and generalisation of different machine learning approaches for detecting prompt injection attacks in Large Language Model applications.*
