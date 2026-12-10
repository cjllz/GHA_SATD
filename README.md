# Understanding Self-Admitted Technical Debt in GitHub Actions Workflows: An Empirical Study

This repository accompanies our empirical study of self-admitted technical debt (SATD) in GitHub Actions workflows. It contains data and scripts for investigating how frequently developers document technical debt, what types of debt they acknowledge, and where and why this debt occurs in workflow files.

**Authors:** Zhiwei Fei, Jiongle Chen, Jiajun Cao, Jidong Ge, and Liguo Huang.

## Overview

GitHub Actions workflows automate building, testing, deployment, and other development activities. Like source code, these workflows can contain temporary workarounds, incomplete implementations, and deferred improvements. When developers explicitly acknowledge such compromises in comments, they document SATD.

We studied workflow comments from 300 mature and actively maintained open-source repositories. We manually examined comments retrieved using 73 SATD keywords and a random sample of comments without these keywords. The resulting dataset contains 895 confirmed SATD occurrences. After removing duplicate comment texts, we analyzed 640 distinct comments to develop a taxonomy of 11 types and 47 subtypes.

## Research Questions

| Research question | Focus |
| --- | --- |
| **RQ1. How prevalent is SATD in GitHub Actions workflows?** | Estimate the proportion of comments containing SATD and examine its distribution across repositories and workflows. |
| **RQ2. What types of SATD occur in GitHub Actions workflows?** | Classify SATD into types and subtypes, including subtypes introduced or refined for GitHub Actions workflows. |
| **RQ3. What are the characteristics of SATD in GitHub Actions workflows?** | Identify SATD locations and documented reasons, and examine relationships among types, locations, and reasons. |

## Dataset

The study uses the [GitHub Actions workflow histories dataset](https://zenodo.org/records/20340547) by Cardoen et al., version **2026-05-22**, with an observation cutoff of **2026-03-26**.

### Study Summary

| Item | Count |
| --- | ---: |
| Selected repositories | 300 |
| Workflow files from which comments were extracted | 5,314 |
| Extracted comments | 34,049 |
| Comments matching at least one SATD keyword | 1,046 |
| Confirmed SATD comments among keyword matches | 876 |
| Comments without SATD keywords | 33,003 |
| Manually inspected sample without keywords | 380 |
| Confirmed SATD comments in that sample | 19 |
| Total confirmed SATD occurrences | 895 |
| Distinct SATD comment texts | 640 |
| Repositories with confirmed SATD | 269 |
| Workflows with confirmed SATD | 566 |

### Dataset Construction

1. Select 300 mature and actively maintained repositories from the source dataset.
2. Retrieve the latest non-deleted workflows and extract comments from YAML configuration and embedded scripts. Exclude files that cannot be reliably processed.
3. Retrieve candidate comments using 73 SATD keywords. Two annotators independently inspect the 1,046 candidates and resolve disagreements with a third annotator, confirming 876 SATD comments.
4. Inspect a random sample of 380 comments without keywords using the same procedure, confirming another 19 SATD comments.

### Units of Analysis

The study distinguishes **comment occurrences** from **distinct comment texts**:

| Analysis | Data used |
| --- | --- |
| RQ1: SATD counts across repositories and workflows | All 895 confirmed occurrences |
| RQ2: SATD types and subtypes | 640 distinct comment texts |
| RQ3: Overall distribution of reasons | 640 distinct comment texts |
| RQ3: Locations and relationships among types, locations, and reasons | All 895 confirmed occurrences |

Identical comments may appear at different locations within or across workflows. These occurrences are retained in the location and relationship analyses.

The estimated **7.4% prevalence** is calculated as `(876 + 33,003 × 19/380) / 34,049`. It includes an estimate of SATD among comments without keywords; it is not the proportion obtained by dividing the 895 confirmed occurrences by all extracted comments.

## Main Findings

- **Prevalence:** An estimated 7.4% of workflow comments contain SATD. Most repositories and workflows with confirmed SATD contain only a few occurrences.
- **Types:** We identified 11 types and 47 subtypes. Infrastructure Debt, Test Debt, and Build Debt account for 85.31% of distinct SATD comments. Fifteen subtypes were introduced or refined for GitHub Actions workflows.
- **Characteristics:** Commands, Action reuse, and Matrix strategy account for 69.16% of confirmed SATD occurrences. Both debt types and documented reasons vary across workflow locations.

## Repository Contents

| Path | Description |
| --- | --- |
| [`dataset/`](dataset/) | Released data and supporting workflow metadata. |
| [`dataset/satd_comments.csv`](dataset/satd_comments.csv) | The 1,046 keyword-matched candidate comments. |
| [`dataset/satd_comments_reviewed.csv`](dataset/satd_comments_reviewed.csv) | The 876 confirmed SATD comments from the keyword-matched group. |
| [`dataset/projects.csv`](dataset/projects.csv) | Metadata for the 300 selected repositories. |
| [`dataset/README.md`](dataset/README.md) | Dataset field descriptions. |
| [`code/`](code/) | Scripts for project selection, comment extraction, latest-version selection, and sampling. |
| [`code/keywords.txt`](code/keywords.txt) | The 73 SATD retrieval keywords. |
| [`code/README.md`](code/README.md) | Input requirements and commands for the data preparation scripts. |
| [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md) | Attribution and reuse information for source data and adapted materials. |

### Release Status

The statistics above describe the complete study. The current public data release contains the keyword-matched candidates and their 876 confirmed SATD comments. The additional 19 SATD comments, the combined 895-occurrence dataset, the 640-comment classification, and the final RQ analysis outputs remain to be added. The existing validation script checks the keyword-matched release; it does not reproduce the complete paper results.

## Getting Started

The data preparation scripts use **Python 3.12**. Clone the repository and install the dependencies:

```bash
git clone https://github.com/cjllz/GHA_SATD.git
cd GHA_SATD
python -m pip install -r code/requirements.txt
```

The released CSV files can be inspected without downloading the full source workflow archive. Use a CSV reader that supports UTF-8 with BOM, such as Python's `utf-8-sig` encoding. Some columns contain JSON arrays; see the dataset documentation for their interpretation.

For data preparation, obtain the source dataset linked above and follow the input layout and commands in [`code/README.md`](code/README.md). Available command-line options can be inspected with:

```bash
python code/01_select_projects.py --help
python code/02_extract_candidates.py --help
python code/03_select_latest.py --help
python code/04_sample_nonhit.py --help
```

## Citation

Publication details will be added when available. For now, the study can be referenced as a manuscript:

```bibtex
@unpublished{fei_gha_satd,
  title  = {Understanding Self-Admitted Technical Debt in {GitHub Actions}
            Workflows: An Empirical Study},
  author = {Fei, Zhiwei and Chen, Jiongle and Cao, Jiajun and
            Ge, Jidong and Huang, Liguo},
  note   = {Manuscript. Replication materials available on GitHub},
  url    = {https://github.com/cjllz/GHA_SATD}
}
```

## Acknowledgments

We thank the authors of the GitHub Actions workflow histories dataset and the maintainers of the studied repositories. The SATD keyword list originates from the research artifact for [Characterizing and Mitigating Self-Admitted Technical Debt in Build Systems](https://github.com/NAIST-SE/SATDinBuildSystems). Source attribution and reuse information are documented in [`THIRD_PARTY_NOTICES.md`](THIRD_PARTY_NOTICES.md).

## Contact

For questions about the study or data, please [open an issue](https://github.com/cjllz/GHA_SATD/issues) or contact Zhiwei Fei at [zhiweifei@smail.nju.edu.cn](mailto:zhiweifei@smail.nju.edu.cn) or Jiongle Chen at [jionglechen@smail.nju.edu.cn](mailto:jionglechen@smail.nju.edu.cn).
