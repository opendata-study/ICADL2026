# Supplementary figures and source data for "The Relative Importance of Data Availability Statements Among Predictors of Citation Impact"

This repository contains the supplementary figures and aggregated source data for the paper:

> Tsunoda, H., Sun, Y., Nishizawa, M., Liu, X., Amano, K., & Kawamura, S. (2026). *The Relative Importance of Data Availability Statements Among Predictors of Citation Impact.* ICADL 2026.

The study analyzes 444,006 articles (2010–2023) from ten high-volume open-access PubMed Central (PMC) journals. Each article's Data Availability Statement (DAS) was classified into seven categories, and three-year citation counts from OpenAlex were modeled with negative binomial regression to compare DAS categories with other citation predictors.

The release has two parts:

- `figures/`: three supplementary figures that could not be included in the paper.
- `results/`: eight aggregated CSV files. They contain the source data of the four main-text figures and the three supplementary figures, together with the reference levels of the regression models.

## DAS categories

| Code | Description |
|---|---|
| N | No Data Generated/Not Applicable |
| A | Author Upon Request Only |
| C | Controlled-Access Repository |
| P | Public Within Article/Supplement Only |
| F | Fully Public Repository Deposition |
| M | Mixed Public Repository + Author Request |
| R | Reuse of Public Third-Party Data Only |

In the regression models, N is the reference category.

## Journal abbreviations

PLOSOne (*PLOS ONE*), SciRep (*Scientific Reports*), NatCommun (*Nature Communications*), IntJMolSci (*International Journal of Molecular Sciences*), IntJEnvResPH (*International Journal of Environmental Research and Public Health*), Sensors, Materials, Molecules, Heliyon, JClinMed (*Journal of Clinical Medicine*).

## Contents

### `figures/` (supplementary figures)

| File | Content | Source data |
|---|---|---|
| `journal_year_openalex_area.png` | Percentage of all PMC articles (denominator, regardless of whether they contain a DAS) in each journal and publication year that had an extracted DAS and were matched to OpenAlex by DOI (2010–2023), with the number of matched articles. Journal-years with fewer than 100 PMC articles are shown hatched. | `results/journal_year_openalex_summary.csv` |
| `fig_das_all_variables_full_supplementary.png` | Rate ratios and 95% confidence intervals for 71 of the 72 coefficients of the multivariable negative binomial model, with the number of articles at each level. | `results/das_all_variables_comparison_full_supplementary.csv` |
| `citation_accumulation_by_journal.png` | Median citations per article in each of the publication year (Y1) and the following two calendar years (Y2, Y3), by journal and DAS category. DAS categories with fewer than 30 articles in a journal are shown hatched. | `results/citation_accumulation_by_journal_summary.csv` |

### `results/` (aggregated CSV files)

All CSV files are UTF-8 with a byte order mark (BOM). In Python, read them with `encoding="utf-8-sig"`.

| File | Used for | Description |
|---|---|---|
| `fig_journal_year_predicted_human_label_summary.csv` | Main-text Figure 1 | Number and percentage of articles in each DAS category, by journal and year (`year`, `journal`, `total_paper_count`, `{N,A,C,P,F,M,R}_count`, `{N,A,C,P,F,M,R}_pct`). Counts sum to 444,006. |
| `das_7class_citation_boxplot_summary.csv` | Main-text Figure 2 | Summary statistics of the three-year citation count by journal and DAS category: `n_articles`, mean, median, quartiles, whiskers, minimum, maximum, number of outliers. |
| `das_all_variables_comparison.csv` | Main-text Figure 3, Table 3 | Rate ratios of the six DAS categories and the 17 other covariates shown in Figure 3 (`Coefficient_Beta`, `Standard_Error`, `P_value`, `Rate_Ratio_Exp_Beta`, `CI_Lower_95`, `CI_Upper_95`). |
| `das_regression_results_by_journal.csv` | Main-text Figure 4, Section 3.4, Appendix C | Journal-specific negative binomial results for each DAS category (reference: N), including `Converged` and `Optimization_Method`. |
| `journal_year_openalex_summary.csv` | Supplementary figure | PMC article counts and OpenAlex matches by journal and year (`PMCID_Count`, `Matched_OpenAlex_Count`, `Unmatched_Count`, `Match_Rate_Percent`). |
| `das_all_variables_comparison_full_supplementary.csv` | Supplementary figure | All 72 coefficients of the multivariable model, with `N_articles_in_level` and `In_Fig3` (whether the variable appears in main-text Figure 3). |
| `citation_accumulation_by_journal_summary.csv` | Supplementary figure | Mean, median, and quartiles of annual citations (Y1, Y2, Y3) and of their sum, by journal and DAS category; `Fewer_than_30_articles` flags small cells. |
| `model_reference_levels.csv` | Section 2.4 | Reference level, number of levels, and number of dummy variables for each categorical covariate (journal, year, article type, first-author country, research concept). |

## Notes on the data

- **Sample.** The analytical sample is 444,006 articles. The regression models use 444,005 of them, because one article lacked a document type.
- **Citation measure.** The three-year citation count is the sum of citations in the publication year and the following two calendar years (Y1 + Y2 + Y3), from OpenAlex annual citation counts. Annual counts are available only from 2012 onward, so the missing years of the 16 articles published in 2010–2011 are counted as zero.
- **OpenAlex matching file.** `journal_year_openalex_summary.csv` covers all 1,123,893 PMC records (2010–2025), whether or not they contain a DAS. The 701,059 OpenAlex matches are articles whose DAS had been extracted and whose DOI was found in OpenAlex, so `Match_Rate_Percent` is the share of all PMC articles that fall in this group, not an OpenAlex coverage rate; it is low in journal-years before a journal introduced DAS reporting. This includes articles without a Web of Science-based DAS classification and articles from 2024–2025, so it exceeds the 444,006 analyzed articles. The figure shows 2010–2023 only.
- **Rate ratios.** Each rate ratio is relative to its own reference level (see `model_reference_levels.csv`) or per additional unit (number of authors, institutions, references). Comparisons across covariates describe the size of conditional associations only and do not measure importance.
- **Reference levels.** DAS = N; journal = Heliyon; publication year = 2010 (n = 5); article type = article; first-author country = AU (Australia); research concept = Artificial intelligence.
- **One coefficient without a finite interval.** In `das_all_variables_comparison_full_supplementary.csv`, the coefficient for article type "report" (n = 1) has a non-finite confidence interval. It appears only in the CSV, not in the supplementary figure.
- **Journal-specific models.** The optimizer issued convergence warnings for all ten journal-specific models, and `Converged` is `False` for IntJEnvResPH and Heliyon. For these two journals, no standard errors are available (empty `Standard_Error`, `P_value`, and CI columns), so only point estimates exist. Journal-specific estimates are exploratory.
- **Column naming.** Column names differ slightly between files (for example `year`/`journal`, `pmc_year`/`pmc_journal`, `Journal`).
- **Associational findings.** All findings in the paper are associational and model-relative, not causal.

## What is not included

Article-level data are not released, because they derive from third-party records (PMC, Web of Science, OpenAlex) whose copyright or terms of use may restrict redistribution. The values of the paper's other tables and the analysis code are also not released.

## Related work

The seven-category DAS framework and the LLM-ensemble classifier are described in a companion study (Tsunoda et al., ASIS&T 2026). Longitudinal DAS adoption on the same corpus is analyzed in Tsunoda et al., "Research Data-Sharing Practices Through the Lens of Data Availability Statements" (JCDL 2026).

## License

This dataset is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

## Contact

Hiroyuki Tsunoda, The University of Tokyo (hiroyuki-tsunoda@g.ecc.u-tokyo.ac.jp)
