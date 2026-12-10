# Existing data differences

These notes record differences observed in the supplied materials. They are not resolved by changing filenames or reorganizing the directory. No new manual labeling or project selection is performed in this release.

## Project ranking

The archived ranking uses equal-weight code-size, age, and stars percentiles. This differs from the manuscript's age, commit-count, and contributor-count description. This reorganization does not rerun selection or silently change the population; the methods discrepancy still requires author reconciliation.

## Reviewed-table versions

The older 876-row reviewed table differs from the final keyword-matched subset by three removed and three added records. The 895-row table determines membership in this release.

## Grouping and analysis scope

The archived occurrence mapping contains 660 normalized-text groups. The primary classified table contains 640 groups covering 874 occurrences; another 20 groups cover 21 occurrences with supplementary tentative type labels. The original location-to-type figure uses 874 occurrences while location-to-reason uses 895. The released inclusion flags retain those existing scopes.

## Encoding

The older 895-row export uses GB18030. The published CSV files use UTF-8. Five comments with damaged special characters or changed whitespace/newlines were restored from matching UTF-8 candidate records; original comment IDs verify those restorations. Their IDs are listed in `taxonomy.json`.

## Original inputs

The full comment extraction, complete workflow corpus, and original 380-comment sample are intentionally not included. The existing `code/` files and citation metadata are unchanged by this directory reorganization; the old verifier targets the previous filenames.
