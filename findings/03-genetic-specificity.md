# 03 — Matched shRNA consensus agreement, target specificity and amplitude compression

**Source:** LINCS GSE92742 Level 5 signatures, 978 L1000 landmark genes. Studies TL-GEN-004 (2026-11-21) and TL-GEN-007 (2026-11-26). Separate retrospective populations; do not pool their counts or effect estimates.

## Matched consensus versus individual shRNA (GEN-004)

One target–cell context is the comparison grain. Within each intervention mode, signature metrics were averaged before pairing. The measured-score archive contains 167,915 D193 rows; 29,135 matched contexts cover 3,636 targets and 17 cells. The matched context inputs include 31,890 consensus and 126,227 individual signatures.

| Historical target lineage | Contexts | Targets | Consensus mean profile Pearson | Individual mean profile Pearson | Mean paired difference | Mean paired MAE difference |
|---|---:|---:|---:|---:|---:|---:|
| All | 29,135 | 3,636 | 0.34937537608388985 | 0.21105277151248417 | 0.1383226045714057 | −0.23710697224069108 |
| D130 training | 26,157 | 3,268 | 0.3618510771309989 | 0.2170748393506212 | 0.14477623778037768 | −0.23912440508579338 |
| D130 validation | 2,978 | 368 | 0.23979615771947393 | 0.15815847049094275 | 0.08163768722853118 | −0.21938702901391427 |

89.74429380470225% of all paired contexts show positive Pearson differences; historical validation fraction = 0.7914707857622566. Target-cluster bootstrap (1,000 draws, 3,636 targets) target-macro difference = 0.13971596202040895, 95% CI [0.13751233617871333, 0.1417488234753588]. Historical validation target-macro difference = 0.08308603726342408, CI [0.07657151323828922, 0.08990723604949243]. Leave-one-cell-out context difference range [0.13467325870817684, 0.1416428672953994].

Consensus signatures are derived/aggregated measurements with different assay semantics; the result is stronger prediction–measurement agreement, not evidence that consensus knockdown is intrinsically more biologically effective. Historical target validation is not attested independent of all subsequent checkpoint training.

## Target identity falsification (GEN-007)

22,213 frozen shRNA vectors (17,559 individual, 4,654 consensus) covering 9,463 matched gene–cell–operator contexts across 676 targets. The 23,305 candidate count is not the scored count.

| Diagnostic | Value |
|---|---:|
| Context-weighted raw mean Pearson | 0.24813701030378021 |
| Train-only target-excluded same-cell template Pearson | 0.28756684546580785 |
| Raw minus template Pearson | −0.03942983516202764 |
| Mean template-subtracted differential Pearson | 0.02984011552697781 |
| Mean differential cosine | 0.029306979240719865 |
| MAE | 0.49601804935802907 |
| RMSE | 0.6478076459173656 |
| Median predicted/observed within-profile SD ratio | 0.26716040846375433 |

Within-cell and within-operator target permutation (31 strata, 9,462 contexts, 5,000 draws): correct target cosine 0.029280586098462125 versus shuffled null mean 0.021581001664496117, difference +0.007699584433966008, upper-tail p = 0.0001999600079984003. Target-macro differential Pearson = 0.04813396063158482, 95% target-cluster bootstrap CI [0.03917426398739033, 0.05714953794231724].

Historical D130 training-lineage differential Pearson = 0.03250363117963181 (8,521 contexts); validation-lineage differential Pearson = 0.005746891666824121 (942 contexts). No validation-only permutation inference was reported. GEN-007 did not attest source/checkpoint independence. The pooled null result cannot establish transfer to unseen targets.

## Conclusion

A statistically detectable, small target-specific response signal survives removal of generic cell effects. The raw profiles still underperform a simpler same-cell template and exhibit pronounced amplitude compression. Distinguishing global cell background, target-specific direction and response magnitude is scientifically necessary. This is a falsifiable model finding, not an independently established gene mechanism or clinical claim.

Data accession: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE92742. Evidence register identifies the archived reports.
