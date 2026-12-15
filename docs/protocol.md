# Review protocol and data guide

[Study index](../README.md#study-index) · [Selection workbook](../SLR_Studies_Selections_process.xlsx)

## Search

Section 1.2 reports a January 2021–September 2026 search across IEEE Xplore, ACM Digital Library, ScienceDirect, SpringerLink, Web of Science and Scopus. The authors adapted this query to each interface and searched titles, abstracts and keywords where supported. ScienceDirect results from shorter queries were merged and deduplicated.

```text
("software defect prediction" OR "defect prediction" OR "just-in-time defect prediction" OR "SDP")
AND
("language model" OR "language models" OR "pre-trained language model" OR "PLM" OR "large language model" OR "LLM" OR "LM-based")
```

## Selection

| Stage | Entered | Removed | Retained |
|---|---:|---:|---:|
| DOI and normalized-title deduplication | 1,193 | 182 | 1,011 |
| Title, abstract and keyword screening | 1,011 | 842 | 169 |
| Full-text eligibility | 169 | 107 | 62 |
| Quality assessment | 62 | 25 | 37 |

Included studies were peer-reviewed journal, conference or workshop papers in the search window. They evaluated a pretrained Transformer language model as a core component of software defect prediction and reported quantitative results.

Exclusions covered other primary tasks, approaches without a pretrained LM, secondary studies, unavailable or non-English full texts, and redundant versions. Only the most complete version was retained. Joint prediction and localization qualified when defect prediction remained the primary task.

## Quality checklist

Scores were yes (1), partly (0.5) or no (0). Items 1–4 each required a full point.

1. Is defect prediction the main task and is the scenario explicit?
2. Are the model and adaptation method specified?
3. Are the dataset, programming language and prediction level identified?
4. Is at least one standard quantitative prediction metric reported?
5. Are at least two complementary metrics reported? 34 of 37.
6. Is an established public benchmark used? 29 of 37.

## Reading the catalogue

The Excel and CSV files contain selected Table 2 fields joined to the manuscript bibliography by reference number. Titles link to searches. Citations follow the supplied revision and have not been independently verified against publishers. The catalogue excludes model lists, dataset names and metric lists. Consult Table 2 for those fields.

- **Group** assigns one category per study. Multi-model comparisons count once even if they evaluate multiple architectures.
- **WPDP, CPDP, JIT** identify within-project, cross-project and just-in-time prediction. References 32–34 retain the survey's descriptive WPDP classification. A same-project split is unconfirmed for these studies.
- **Full_tuning, PEFT_LoRA, Prompting, Frozen** indicate full fine-tuning, parameter-efficient adaptation, zero- or few-shot prompting and frozen feature extraction.
- **Hybrid** and **Multilingual** correspond to HM and ML. **Level** records the prediction unit.
- Binary fields encode a check mark as 1 and a cross as 0. A study may contribute to multiple scenarios and strategies. Counts describe study coverage, not comparative accuracy.
