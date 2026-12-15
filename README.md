# Recent Advances in Language Models for Software Defect Prediction: A Survey

**Ahmed Abdu and Redhwan Algabri** · January 2021 – September 2026 · **37 primary studies**

[Study index](#study-index) · [Selection workbook](SLR_Studies_Selections_process.xlsx) · [Excel catalogue](data/studies.xlsx) · [CSV](data/studies.csv) · [Review protocol](docs/protocol.md) · [Analysis notebook](notebooks/survey.ipynb)

The survey examines how language models predict defects in code and changes. It distinguishes within-project (WPDP), cross-project (CPDP) and just-in-time (JIT) prediction. The study index links each paper to its reference number in Table 2.

![Annual study counts by architecture group](figures/publications.png)

## Reading the evidence

| Question | Survey sections | What the evidence shows |
|---|---|---|
| Which models and adaptation strategies appear most often? | 3.1, 3.2, 3.6 | 22 studies use encoder-only models as their architecture group. Across all groups, 30 use full fine-tuning. |
| How are models evaluated? | 3.3–3.5 | 21 studies fall under WPDP, 13 under CPDP and 14 under JIT. These categories overlap. |
| When do language models help? | 3.7 | The input, baseline and evaluation split affect how much of a gain can be attributed to the model. 23 studies use hybrid designs. |
| What remains open? | 4–5 | Broader benchmarks, reproducible splits and evaluation under realistic inspection budgets are priorities. |

![Counts for scenarios and adaptation methods](figures/methods.png)

## Study index

Each title opens a Google Scholar title search. The [CSV](data/studies.csv) includes the full citations. The 2026 count covers the search period through September.

[2026 (7)](#2026)  · [2025 (13)](#2025)  · [2024 (10)](#2024)  · [2023 (4)](#2023)  · [2022 (2)](#2022)  · [2021 (1)](#2021)

### 2026

Ref. | Study | Architecture group | Scenario
---:|---|---|---
163 | [DP-GCN: Integrating GraphCodeBERT and GCN with contrastive learning for software defect prediction](https://scholar.google.com/scholar?q=%22DP-GCN%3A%20Integrating%20GraphCodeBERT%20and%20GCN%20with%20contrastive%20learning%20for%20software%20defect%20prediction%22) | Encoder-only | WPDP, CPDP
164 | [CoCo-GAN: CodeBERT-driven collaborative generative adversarial learning for software defect prediction](https://scholar.google.com/scholar?q=%22CoCo-GAN%3A%20CodeBERT-driven%20collaborative%20generative%20adversarial%20learning%20for%20software%20defect%20prediction%22) | Encoder-only | WPDP, CPDP
148 | [Project evolution-aware prompting of LLMs for just-in-time defect prediction in edge-cloud systems](https://scholar.google.com/scholar?q=%22Project%20evolution-aware%20prompting%20of%20LLMs%20for%20just-in-time%20defect%20prediction%20in%20edge-cloud%20systems%22) | Decoder-only | JIT
145 | [Pre-trained code language models for just-in-time software defect prediction: An empirical study](https://scholar.google.com/scholar?q=%22Pre-trained%20code%20language%20models%20for%20just-in-time%20software%20defect%20prediction%3A%20An%20empirical%20study%22) | Multi-model | CPDP, JIT
167 | [Do pre-trained code models add value beyond software metrics in class-level defect prediction? an empirical study of input coverage, long-code aggregation, and cross-version generalization](https://scholar.google.com/scholar?q=%22Do%20pre-trained%20code%20models%20add%20value%20beyond%20software%20metrics%20in%20class-level%20defect%20prediction%3F%20an%20empirical%20study%20of%20input%20coverage%2C%20long-code%20aggregation%2C%20and%20cross-version%20generalization%22) | Multi-model | WPDP
146 | [Towards integrating large model with small model for just-in-time defect prediction and localization](https://scholar.google.com/scholar?q=%22Towards%20integrating%20large%20model%20with%20small%20model%20for%20just-in-time%20defect%20prediction%20and%20localization%22) | Multi-model | JIT
168 | [Revisiting pre-trained models and feature fusion strategies for just-in-time defect prediction](https://scholar.google.com/scholar?q=%22Revisiting%20pre-trained%20models%20and%20feature%20fusion%20strategies%20for%20just-in-time%20defect%20prediction%22) | Multi-model | JIT

### 2025

Ref. | Study | Architecture group | Scenario
---:|---|---|---
159 | [A novel attention based deep learning model for software defect prediction with bidirectional word embedding system](https://scholar.google.com/scholar?q=%22A%20novel%20attention%20based%20deep%20learning%20model%20for%20software%20defect%20prediction%20with%20bidirectional%20word%20embedding%20system%22) | Encoder-only | WPDP, CPDP
160 | [GCB-AST: A software defect prediction method based on GraphCodeBERT feature extraction](https://scholar.google.com/scholar?q=%22GCB-AST%3A%20A%20software%20defect%20prediction%20method%20based%20on%20GraphCodeBERT%20feature%20extraction%22) | Encoder-only | WPDP
34 | [Leveraging an enhanced CodeBERT-based model for multiclass software defect prediction via defect classification](https://scholar.google.com/scholar?q=%22Leveraging%20an%20enhanced%20CodeBERT-based%20model%20for%20multiclass%20software%20defect%20prediction%20via%20defect%20classification%22) | Encoder-only | WPDP
85 | [Just-in-time software defect prediction via bi-modal change representation learning](https://scholar.google.com/scholar?q=%22Just-in-time%20software%20defect%20prediction%20via%20bi-modal%20change%20representation%20learning%22) | Encoder-only | JIT
86 | [JIT-CF: Integrating contrastive learning with feature fusion for enhanced just-in-time defect prediction](https://scholar.google.com/scholar?q=%22JIT-CF%3A%20Integrating%20contrastive%20learning%20with%20feature%20fusion%20for%20enhanced%20just-in-time%20defect%20prediction%22) | Encoder-only | JIT
161 | [CodeBERT-bigru for software defect prediction](https://scholar.google.com/scholar?q=%22CodeBERT-bigru%20for%20software%20defect%20prediction%22) | Encoder-only | WPDP
162 | [Refining software defect prediction through attentive neural models for code understanding](https://scholar.google.com/scholar?q=%22Refining%20software%20defect%20prediction%20through%20attentive%20neural%20models%20for%20code%20understanding%22) | Encoder-only | WPDP
70 | [A three-stage cross-project defect prediction framework based on feature representation and knowledge transfer](https://scholar.google.com/scholar?q=%22A%20three-stage%20cross-project%20defect%20prediction%20framework%20based%20on%20feature%20representation%20and%20knowledge%20transfer%22) | Encoder–decoder | CPDP
147 | [Empowering LLM-based software defect prediction with chain-of-thought and in-context learning](https://scholar.google.com/scholar?q=%22Empowering%20LLM-based%20software%20defect%20prediction%20with%20chain-of-thought%20and%20in-context%20learning%22) | Decoder-only | JIT
142 | [LLM4SDP: Large language models for software defect prediction](https://scholar.google.com/scholar?q=%22LLM4SDP%3A%20Large%20language%20models%20for%20software%20defect%20prediction%22) | Decoder-only | CPDP
143 | [Fine-tuned large language models in software defect prediction](https://scholar.google.com/scholar?q=%22Fine-tuned%20large%20language%20models%20in%20software%20defect%20prediction%22) | Decoder-only | WPDP
144 | [LLMs for defect prediction in evolving datasets: emerging results and future directions](https://scholar.google.com/scholar?q=%22LLMs%20for%20defect%20prediction%20in%20evolving%20datasets%3A%20emerging%20results%20and%20future%20directions%22) | Multi-model | WPDP
33 | [Code smell-guided prompting for LLM-based defect prediction in Ansible scripts](https://scholar.google.com/scholar?q=%22Code%20smell-guided%20prompting%20for%20LLM-based%20defect%20prediction%20in%20Ansible%20scripts%22) | Multi-model | WPDP

### 2024

Ref. | Study | Architecture group | Scenario
---:|---|---|---
153 | [Enriching the semantic representation of the source code with natural language-based features from comments for improving the performance of software defect prediction](https://scholar.google.com/scholar?q=%22Enriching%20the%20semantic%20representation%20of%20the%20source%20code%20with%20natural%20language-based%20features%20from%20comments%20for%20improving%20the%20performance%20of%20software%20defect%20prediction%22) | Encoder-only | WPDP
154 | [JIT-Smart: A multi-task learning framework for just-in-time defect prediction and localization](https://scholar.google.com/scholar?q=%22JIT-Smart%3A%20A%20multi-task%20learning%20framework%20for%20just-in-time%20defect%20prediction%20and%20localization%22) | Encoder-only | CPDP, JIT
155 | [bjcnet: A contrastive learning-based framework for software defect prediction](https://scholar.google.com/scholar?q=%22bjcnet%3A%20A%20contrastive%20learning-based%20framework%20for%20software%20defect%20prediction%22) | Encoder-only | WPDP
156 | [A code change-oriented approach to just-in-time defect prediction with multiple input semantic fusion](https://scholar.google.com/scholar?q=%22A%20code%20change-oriented%20approach%20to%20just-in-time%20defect%20prediction%20with%20multiple%20input%20semantic%20fusion%22) | Encoder-only | JIT
72 | [Cross-project defect prediction via semantic and syntactic encoding](https://scholar.google.com/scholar?q=%22Cross-project%20defect%20prediction%20via%20semantic%20and%20syntactic%20encoding%22) | Encoder-only | CPDP
157 | [DP-CCL: A supervised contrastive learning approach using CodeBERT model in software defect prediction](https://scholar.google.com/scholar?q=%22DP-CCL%3A%20A%20supervised%20contrastive%20learning%20approach%20using%20CodeBERT%20model%20in%20software%20defect%20prediction%22) | Encoder-only | WPDP
158 | [Software defect prediction via generative adversarial networks and pre-trained model](https://scholar.google.com/scholar?q=%22Software%20defect%20prediction%20via%20generative%20adversarial%20networks%20and%20pre-trained%20model%22) | Encoder-only | WPDP, CPDP
32 | [Parameter-efficient multi-classification software defect detection method based on pre-trained LLMs](https://scholar.google.com/scholar?q=%22Parameter-efficient%20multi-classification%20software%20defect%20detection%20method%20based%20on%20pre-trained%20LLMs%22) | Encoder–decoder | WPDP
165 | [Ada4DP: Adversarial enhanced dual-attentive aggregation learning for defect prediction](https://scholar.google.com/scholar?q=%22Ada4DP%3A%20Adversarial%20enhanced%20dual-attentive%20aggregation%20learning%20for%20defect%20prediction%22) | Encoder–decoder | WPDP, CPDP
166 | [Parameter-efficient fine-tuning of pre-trained code models for just-in-time defect prediction](https://scholar.google.com/scholar?q=%22Parameter-efficient%20fine-tuning%20of%20pre-trained%20code%20models%20for%20just-in-time%20defect%20prediction%22) | Multi-model | JIT

### 2023

Ref. | Study | Architecture group | Scenario
---:|---|---|---
150 | [A study on the relevance of semantic features extracted using BERT-based language models for enhancing the performance of software defect classifiers](https://scholar.google.com/scholar?q=%22A%20study%20on%20the%20relevance%20of%20semantic%20features%20extracted%20using%20BERT-based%20language%20models%20for%20enhancing%20the%20performance%20of%20software%20defect%20classifiers%22) | Encoder-only | WPDP
151 | [Pre-trained model-based software defect prediction for edge-cloud systems](https://scholar.google.com/scholar?q=%22Pre-trained%20model-based%20software%20defect%20prediction%20for%20edge-cloud%20systems%22) | Encoder-only | WPDP, CPDP, JIT
152 | [Just-in-time defect prediction enhanced by the joint method of line label fusion and file filtering](https://scholar.google.com/scholar?q=%22Just-in-time%20defect%20prediction%20enhanced%20by%20the%20joint%20method%20of%20line%20label%20fusion%20and%20file%20filtering%22) | Encoder-only | JIT
141 | [A study on the impact of pre-trained model on just-in-time defect prediction](https://scholar.google.com/scholar?q=%22A%20study%20on%20the%20impact%20of%20pre-trained%20model%20on%20just-in-time%20defect%20prediction%22) | Multi-model | JIT

### 2022

Ref. | Study | Architecture group | Scenario
---:|---|---|---
149 | [The best of both worlds: integrating semantic features with expert features for defect prediction and localization](https://scholar.google.com/scholar?q=%22The%20best%20of%20both%20worlds%3A%20integrating%20semantic%20features%20with%20expert%20features%20for%20defect%20prediction%20and%20localization%22) | Encoder-only | JIT
37 | [Software defect prediction employing BiLSTM and BERT-based semantic feature](https://scholar.google.com/scholar?q=%22Software%20defect%20prediction%20employing%20BiLSTM%20and%20BERT-based%20semantic%20feature%22) | Encoder-only | WPDP, CPDP

### 2021

Ref. | Study | Architecture group | Scenario
---:|---|---|---
36 | [An empirical study on software defect prediction using CodeBERT model](https://scholar.google.com/scholar?q=%22An%20empirical%20study%20on%20software%20defect%20prediction%20using%20CodeBERT%20model%22) | Encoder-only | WPDP, CPDP

## Reproduce the charts

Install the packages with `python -m pip install -r requirements.txt` from the repository root. Run `jupyter notebook notebooks/survey.ipynb` and execute all cells. The notebook reads the CSV, checks the survey totals and writes both PNG files to the figures directory. These charts summarize Table 2. They do not rerun the primary studies.

## Citation

Abdu, Ahmed, and Redhwan Algabri. *Recent Advances in Language Models for Software Defect Prediction: A Survey*. Manuscript.

For corrections, [open an issue](https://github.com/ahmedabd39/LMSDPSurvey/issues/new) with the reference number, field and supporting source. Keep post-cutoff studies separate from the 37-study corpus.
