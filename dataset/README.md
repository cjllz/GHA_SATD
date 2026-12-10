# Analysis dataset

This directory contains the analysis tables and existing annotations for **Understanding Self-Admitted Technical Debt in GitHub Actions Workflows: An Empirical Study**.

## Files

| File | Contents | Purpose |
| --- | --- | --- |
| [projects.csv](projects.csv) | 300 repositories | Archived project list and selection metrics. |
| [satd_occurrences.csv](satd_occurrences.csv) | 895 occurrences | Repository/workflow distributions, locations, and occurrence-level relationships. |
| [satd_unique.csv](satd_unique.csv) | 640 classified groups | Primary type/subtype and reason distributions. |
| [workflow_metadata.csv](workflow_metadata.csv) | 575 metadata records for 566 workflows | Workflow identities and source paths supporting the SATD occurrences. |
| [taxonomy.json](taxonomy.json) | 11 types, 47 subtypes, 10 locations, and 11 reasons plus Undetermined | Definitions, aliases, annotation sources, and migration provenance. |
| [checksums.json](checksums.json) | SHA-256 digests | Integrity checks for all other files in this directory. |
| [NOTES.md](NOTES.md) | Data notes | Existing version differences and analysis-scope notes. |

All CSV files use **UTF-8**, a header row, and standard CSV quoting. JSON arrays inside cells must be decoded separately. Physical line counts are not record counts because comments may contain newlines.

The full 34,049-comment extraction, the complete 5,314-workflow corpus, and the 380-comment sample are outside the scope of this analysis-data release. The 7.4% prevalence estimate is reported from the study's sampling results; positive SATD tables alone cannot independently validate that estimate or the original manual-review agreement.

## Counting and classification scope

The 895 occurrences cover **269 repositories** and **566 workflows**: 876 matched a retrieval keyword and 19 came from the inspected non-keyword sample.

The saved mapping contains **660 normalized-text groups**. The primary classification includes **640 groups**, representing **874 occurrences**. The remaining **20 groups**, representing **21 occurrences**, have supplementary tentative type assignments. They remain in the occurrence table but have no row in the primary 640-group table.

The 640-row table is therefore the existing classified subset of the 660 groups, not the result of simply applying exact-text deduplication to 895 rows. This release preserves the saved grouping and inclusion decisions; it performs no new semantic annotation.

| Analysis | Counting unit and inclusion |
| --- | --- |
| Repository and workflow SATD distributions | All 895 occurrences. |
| Primary type and subtype distributions | One row per classified group (640). |
| Overall reason distribution | One row per classified group (640). |
| Location distribution | All 895 occurrences. |
| Original location-to-type figure | 874 occurrences with `in_original_location_type_plot=true`. |
| Location-to-reason relationships | All 895 occurrences. |
| Exploration using all occurrence-level type labels | All 895 occurrences, retaining the tentative status of 21 type assignments. |

The original 874/895 figure scopes are preserved as flags. Including all 895 type labels is a different counting choice and should be stated explicitly when presenting results.

## Occurrence fields

| Field | Meaning |
| --- | --- |
| `occurrence_id` | Primary key: SHA-256 of repository, workflow UID, and source comment ID. |
| `source_row` | Logical 1-based data-row position in the archived 895-row table. |
| `satd_comment_id` | Original content-version comment ID; can repeat across repositories. |
| `dedup_group_id` | Original group identifier, covering all 660 groups. |
| `unique_satd_id` | Foreign key to the 640-group table; empty for 21 supplementary occurrences. |
| `repository` | Repository in `owner/name` form. |
| `workflow_uid` | Workflow lifecycle ID from the source dataset. Count workflows by `(repository, workflow_uid)`. |
| `file_path` | Source path when unambiguous; otherwise empty. |
| `file_paths` | JSON array of all supporting paths. |
| `workflow_match_status` | `one_path` or `multiple_paths_same_workflow`. |
| `file_hash` | Workflow content SHA-256. |
| `comment_text` | Extracted comment, including markers and embedded newlines. |
| `normalized_text` | Archived normalized comment body; explicit group IDs remain authoritative for grouping. |
| `matched_keywords` | JSON array of retrieval keywords. |
| `retrieval_group` | `keyword_hit` or `nonhit_sample`. |
| `line_start`, `line_end` | Inclusive, 1-based source line numbers. |
| `satd_location` | Associated YAML path. |
| `location` | Annotated workflow location category. |
| `type`, `subtype`, `reason` | Existing occurrence-level labels. |
| `type_annotation_status` | `existing_640_classification` or `supplementary_tentative`. |
| `in_unique_analysis` | Whether the occurrence belongs to the primary 640-group classification. |
| `in_original_location_type_plot` | Inclusion flag for the archived location-to-type figure. |

Join to workflow metadata on `(repository, workflow_uid, file_hash)`. This may be a one-to-many join; do not inflate occurrence counts by counting joined metadata rows. There are three occurrences with multiple paths but a uniquely identified lifecycle. The metadata contains 568 repository/path pairs and 566 repository/workflow-UID pairs; these units should not be interchanged.

## Unique-comment fields

| Field | Meaning |
| --- | --- |
| `unique_satd_id` | Primary classification group's identifier. |
| `representative_occurrence_id` | Foreign key to the representative occurrence. |
| `representative_satd_comment_id` | Original ID of the representative comment. |
| `comment_text`, `normalized_text` | Representative text. |
| `type`, `subtype`, `reason` | Primary labels for the 640-group analysis. |
| `occurrence_count` | Number of mapped occurrence records; sums to 874 across this table. |
| `repository_count`, `repositories` | Number and JSON array of repositories containing the group. |
| `occurrence_ids` | JSON array preserving the full occurrence-to-group mapping. |

The historical label `Staged Rollout` is displayed as **Planned Work Sequencing**, matching manuscript terminology without changing membership or counts. `Undetermined` denotes insufficient evidence rather than a substantive reason.

## Projects and workflow metadata

`projects.csv` preserves the archived 300 projects and their metrics: name, language, code size, age, stars, contributors, commits, workflow activity, candidate count, and ranking fields. `satd_candidate_count` counts keyword candidates, not confirmed SATD.

The archived ranking fields and project population are preserved without rerunning selection. Existing methods differences are listed separately in [NOTES.md](NOTES.md).

`workflow_metadata.csv` includes only records supporting released SATD occurrences. Its 575 records are not the complete workflow corpus. Fields: `workflow_record_id`, `repository`, `workflow_uid`, `commit_hash`, `file_path`, `file_hash`, `committed_date`, `previous_file_path`, `previous_file_hash`, `git_change_type`. Dates retain their original Unix timestamps.

## Provenance and text restoration

Occurrence membership is preserved from the repository's 895-row `gaw_satd_comments.csv` at commit [3ffa4e66](https://github.com/cjllz/GHA_SATD/commit/3ffa4e66e57b3bdf62d4c1033f5b053191fd5126). Labels, grouping, and inclusion flags were imported from saved study artifacts. Source filenames, SHA-256 digests, and definition sources appear in `taxonomy.json`. This migration does not establish independent review of the imported labels; the original supplementary tentative status is retained.

Five comments had damaged characters or changed whitespace/newlines in the GB18030 export. Their text was restored from the UTF-8 candidate table by matching source comment ID, repository, and content hash. Every released comment's text and line range reproduce its original SHA-256 comment ID. The five restored IDs are recorded in `taxonomy.json`.

Former candidate, reviewed, and workflow files remain retrievable from the pinned Git history. They are no longer presented as competing final datasets.

## File integrity

SHA-256 digests, byte sizes, CSV row counts, and field names are listed in `checksums.json`. This reorganization leaves the scripts in `code/` unchanged; the older verifier still refers to the earlier dataset filenames and should not be used to validate this directory.
