# Understanding Self-Admitted Technical Debt in GitHub Actions Workflows: An Empirical Study

This repository accompanies our empirical study of self-admitted technical debt (SATD) in GitHub Actions workflows. It contains data and scripts for investigating how frequently developers document technical debt, what types of debt they acknowledge, and where and why this debt occurs in workflow files.

**Authors:** Zhiwei Fei, Jiongle Chen, Jiajun Cao, Jidong Ge, and Liguo Huang.

## Overview

GitHub Actions workflows automate building, testing, deployment, and other development activities. Like source code, these workflows can contain temporary workarounds, incomplete implementations, and deferred improvements. When developers explicitly acknowledge such compromises in comments, they document SATD.

We studied workflow comments from 300 mature and actively maintained open-source repositories. We manually examined comments retrieved using 73 SATD keywords and a random sample of comments without these keywords. The resulting dataset contains 895 confirmed SATD occurrences. The primary classification comprises 640 text groups and a taxonomy of 11 types and 47 subtypes. The saved grouping and analysis inclusion decisions are documented in the dataset README.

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
| Normalized-text groups in the archived mapping | 660 |
| Text groups in the primary classification | 640 |
| Repositories with confirmed SATD | 269 |
| Workflows with confirmed SATD | 566 |

### Dataset Construction

1. **Repository Selection:** Select 300 mature and actively maintained repositories from the source dataset.
2. **Workflow Collection and Comment Extraction:** Retrieve the latest non-deleted workflows and extract comments from YAML configuration and embedded scripts, excluding files that cannot be reliably processed.
3. **SATD Identification:** Retrieve 1,046 candidate comments using 73 SATD keywords.
4. **Manual Classification:** As described in the paper, two annotators inspect the candidates and a random sample of 380 comments without keywords, resolving disagreements with a third annotator. The reported results contain 876 keyword-matched SATD comments and 19 additional non-keyword comments.

### Units of Analysis

| Analysis | Data used |
| --- | --- |
| RQ1: SATD counts across repositories and workflows | All 895 confirmed occurrences. |
| RQ2: Primary SATD types and subtypes | 640 classified text groups, representing 874 occurrences. |
| RQ3: Overall distribution of reasons | The same 640 classified groups. |
| RQ3: Locations and location-to-reason relationships | All 895 occurrences. |
| Original location-to-type figure | 874 occurrences belonging to the primary classified groups. |

The archived mapping contains 660 text groups; 20 groups comprising 21 occurrences are outside the primary 640-group classification and retain supplementary tentative type labels. Both the mapping and the inclusion flags are available in the released tables. Analyses that use all 895 type labels should explicitly account for these tentative assignments.

The estimated **7.4% prevalence** is calculated as `(876 + 33,003 × 19/380) / 34,049`. It is a sampling-based study estimate, not `895 / 34,049`. The original sampling records are outside this analysis-data release.

## Main Findings

- **Prevalence:** An estimated 7.4% of workflow comments contain SATD. Most repositories and workflows with confirmed SATD contain only a few occurrences.
- **Types:** We identified 11 types and 47 subtypes. Infrastructure Debt, Test Debt, and Build Debt account for 85.31% of distinct SATD comments. Fifteen subtypes were introduced or refined for GitHub Actions workflows.
- **Characteristics:** Commands, Action reuse, and Matrix strategy account for 69.16% of confirmed SATD occurrences. Both debt types and documented reasons vary across workflow locations.

## Repository Contents

| Path | Description |
| --- | --- |
| [dataset/projects.csv](dataset/projects.csv) | The 300 archived repositories and selection metrics. |
| [dataset/satd_occurrences.csv](dataset/satd_occurrences.csv) | All 895 SATD occurrences, source identities, labels, and group mappings. |
| [dataset/satd_unique.csv](dataset/satd_unique.csv) | The 640 primary classified groups and their type, subtype, and reason labels. |
| [dataset/workflow_metadata.csv](dataset/workflow_metadata.csv) | 575 supporting metadata records for 566 workflows containing released SATD. |
| [dataset/taxonomy.json](dataset/taxonomy.json) | Label definitions, aliases, annotation provenance, and text-restoration details. |
| [dataset/README.md](dataset/README.md) | Field definitions, counting units, and inclusion decisions. |
| [dataset/checksums.json](dataset/checksums.json) | SHA-256 digests and table schemas. |
| [dataset/NOTES.md](dataset/NOTES.md) | Existing data-version and analysis-scope differences, recorded separately. |
| [code/README.md](code/README.md) | Archived data preparation scripts and their input requirements. |
| [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) | Source attribution and reuse information. |

## Getting Started

Clone the repository:

```bash
git clone https://github.com/cjllz/GHA_SATD.git
cd GHA_SATD
```

The analysis data are in `dataset/`. All CSV files use UTF-8; some columns contain JSON arrays. See [dataset/README.md](dataset/README.md) for fields, table relationships, and counting units, and [dataset/NOTES.md](dataset/NOTES.md) for existing data differences.

The original extraction, full workflow corpus, and 380-comment sample are outside this release. Earlier dataset versions remain available in Git history. The preparation code is unchanged by this reorganization; its original verifier targets earlier filenames.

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
