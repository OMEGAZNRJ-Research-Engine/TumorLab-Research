# External study 01 — Transferring AML drug-response scores from BeatAML2 to FIMM

**Ziad Fawaz · OMEGAZNRJ LLC · Research report v1.0 · 2026-12-01**  
**Original experiment:** D194 v0.4.6, 2026-11-28. Research use only.

## Abstract

The experiment asks whether molecular features associated with ex vivo acute myeloid leukemia (AML) drug sensitivity transfer between laboratory cohorts and whether intervals calibrated in the receiving domain attain their nominal empirical coverage. The evaluation used 8,930 matched DSS observations across 104 FIMM patients, with a patient-disjoint 46-patient calibration set (3,829 pairs) and 58-patient test set (5,101 pairs). The designated RNA-plus-WES damped research arm yielded 91.12% test coverage at a nominal 90% and MAE 4.6101 DSS units. A simpler WES-only comparator achieved 91.45% coverage and MAE 4.6178. These are empirical, pair-weighted coverage results, not validated patient-level confidence guarantees.

## Experimental setting and biological question

BeatAML2 integrates molecular profiles and ex vivo inhibitor-response AUC. The FIMM source includes RNA, exome measurements, and drug sensitivity scores (DSS) derived from dose-response assays; selective DSS (sDSS) is a distinct endpoint accounting for normal-cell sensitivity. Higher DSS indicates greater sensitivity, whereas lower viability AUC indicates greater sensitivity. Do not equate the two numerical scales or infer clinical benefit from an ex vivo assay.

The later replication uses 43,560 matched BeatAML2 pairs in its development/cross-validation record, and FIMM matched observed pairs for the external target assessment. RNA captures transcriptional state; WES captures genomic variation. The study compares RNA-only, WES-only, and combined predictors rather than assuming both molecular channels necessarily add independent information. D194 parent model weights were not modified in this receipt. The auxiliary scoring layers were developed on the source cohort. FIMM was previously examined in the research program; this is a later cross-cohort replication and target-domain calibration experiment, not a previously untouched prospective confirmatory cohort.

## Methods: evaluation and uncertainty

Uncalibrated ranking uses overall, within-drug and within-specimen Spearman correlations. A constant drug-only baseline cannot define a within-drug rank correlation. No missing outcome is assigned a synthetic value. Test and calibration patient IDs are disjoint in the reviewed evaluator.

The implemented calibration maps the source score x to the receiving DSS scale using an affine least-squares map fitted on the calibration pairs, yhat = a + b x. Absolute residuals from that same calibration set are sorted to estimate a nominal 90% half-width q using the higher empirical quantile at min(1, ceil((n_cal+1)*0.90)/n_cal). Intervals are yhat ± q. Importantly, fitting the affine map and the residual quantile on the same pairs is not the standard separate-fit split-conformal design. In addition, rows within patients are dependent. We therefore describe the method as a conformal-style empirical interval calibration; we do not assert finite-sample distribution-free or patient-simultaneous coverage. The historical receipt labels this check Gate 4 and defines a coverage band of 88–92%; passing that band is not proof of other gates or clinical validity.

## Results

| Arm | DSS MAE | Nominal 90% test coverage | DSS half-width |
|---|---:|---:|---:|
| WES-only comparator | 4.6178 | 91.45% | 9.9457 |
| RNA-plus-WES nonnegative | 4.6949 | 91.16% | 9.8274 |
| RNA-plus-WES damped | 4.6101 | 91.12% | 9.6597 |

The damped arm's empirical coverage by raw Mahalanobis-distance quartile was 87.61%, 91.04%, 92.37%, 93.22%. Its full interval width is 19.3194 DSS units (twice the recorded half-width). The lowest-distance quartile is below the nominal level; high pooled coverage does not guarantee conditional calibration.

| Uncalibrated DSS comparator (8,930 pairs) | Overall rho | Within-drug rho | Within-specimen rho |
|---|---:|---:|---:|
| Frozen RNA v0.2.0 | 0.32750 | 0.07684 | 0.33408 |
| WES-only | 0.46977 | 0.11045 | 0.48580 |
| RNA-plus-WES nonnegative | 0.44755 | 0.11531 | 0.45951 |
| RNA-plus-WES damped | 0.46455 | 0.11535 | 0.48407 |
| BeatAML2 global-best baseline | 0.46742 | undefined | 0.49404 |

On sDSS (8,907 pairs), WES-only overall/within-drug/within-specimen rho = 0.31493/0.11194/0.31702; damped RNA-plus-WES = 0.30549/0.10672/0.31563. In the recorded blast-residualized diagnostic, within-drug partial rho was 0.11459 for the damped arm versus 0.10426 for WES-only (bone marrow diagnostic stratum), and 0.10574 versus 0.09793 for the File 4 all-case definition. These are descriptive, not proof of causal independence from clinical confounders.

## Biological interpretation

The results support a testable hypothesis that mutation-associated states carry transferable drug-sensitivity information, and that RNA contributes modest complementary variation to some within-drug comparisons. They do not establish universal superiority of combined features: the simpler WES comparator and drug baseline match or outperform the combined arm on important metrics. Calibrated DSS intervals cover a substantial proportion of measured pairs, but interval width and ranking skill matter independently. No causal gene–drug mechanism, individualized treatment recommendation or clinical validation follows from this result.

## Source and availability

- Original receiving dataset: *Implementing a Functional Precision Medicine Tumor Board for Acute Myeloid Leukemia*, source data https://doi.org/10.5281/zenodo.7370747 (Files 3.1/3.2; original study https://pmc.ncbi.nlm.nih.gov/articles/PMC9762335/).
- Source cohort: *Integrative analysis of drug response and clinical outcome in acute myeloid leukemia*, https://doi.org/10.1016/j.ccell.2022.07.002.
- Original receipt schema: TumorLab.D194.v046.ArmJDampedVerificationReceipt.v0.1.0; Git blob SHA-1 188eaaf1495caad496e00d8c9d18652e417682e7; date 2026-11-28T19:26:19.462178+00:00.
- Supplement: [aggregate tables and metadata](results.zip). Original patient-level rows, molecular measurements, source archives, checkpoint weights and training scripts remain private or under source terms. No independent exact reproduction of the predictor is implied.
