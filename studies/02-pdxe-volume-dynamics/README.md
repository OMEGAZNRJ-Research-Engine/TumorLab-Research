# External-source study 02 — Grouped validation of multi-omic PDX tumor-volume dynamics

**Ziad Fawaz · OMEGAZNRJ LLC · Research report v1.0 · 2026-12-01**  
**Original experiment:** D194 v0.3.2, 2026-11-28. Research use only.

## Abstract

We examine whether a research trajectory predictor can forecast changes in relative tumor volume (RTV) and rank tested intervention arms in a public patient-derived xenograft (PDX) cohort. The dataset contains 277 PDX models, 62 treatments, 4,704 curves and 60,426 step transitions. In five-fold model-disjoint cross-validation, nominal 90% empirical coverage was 90.176% across steps and 88.548% when model clusters were weighted equally. The model's top-ranked arm beat the within-model random-arm mean in 78.57% of 252 evaluable unseen-model cases on final RTV, but was worse on average than the global-best comparator. This is a retrospective external-source grouped validation study with fold-specific fitting, not untouched external validation of an unchanged pretrained BioAlchemist checkpoint.

## Experimental setting and biological question

PDX experiments implant human tumor-derived material into animal hosts and track the volume of tumors exposed to treatments over time. This experimental system supplies repeated tumor-burden observations that static cell-line AUC or transcriptomic reconstruction cannot provide. The study uses the supplementary PDXE/PCT workbook associated with Gao et al., *High-throughput screening using patient-derived tumor xenografts to predict clinical trial drug response*, Nature Medicine 21, 1318–1325 (2015), https://doi.org/10.1038/nm.3954.

Original workbook sheets include RNAseq_fpkm, copy number, pdxe_mut_and_cn2, PCT raw data, and PCT curve metrics. Source workbook SHA-256 c4b9a6903a4d1f76e3ddca4199039776d56bb99970aa5b7abe4f3abd732a0c6d (recorded by the v0.3.1 preparation receipt). The actual v0.3.2 cohort size is taken from the completed v0.3.2 receipt, not the larger omics inventory. The question is whether molecular context and treatment identity are informative about growth and suppression in unseen experimental models. PDXs are preclinical models, not longitudinal clinical treatment outcomes.

## Evaluation and uncertainty

Five grouped outer folds hold out PDX model IDs. Within each fold, separate calibration models are taken from the remaining models and the rest used to fit a three-member ensemble; the reviewed evaluator uses fit-only molecular preprocessing. The cold-drug analysis separately holds out treatment identities; it is not a simultaneous double-cold test.

The predicted step endpoint is change in log relative tumor volume. For a measured interval dt in days, the nonconformity score is |observed − predicted| / sqrt(max(dt,1)). Calibration cluster c with n_c observations gets total mass 1/M across M calibration clusters (per-row weight 1/(M*n_c)); the weighted empirical quantile is evaluated at min(1,ceil((M+1)*0.90)/M). A step interval rescales the half-width by sqrt(max(dt,1)). In the cold-drug analysis clusters are drug names. These are conformal-style group-weighted empirical diagnostics; no simultaneous entire-curve or finite-sample conditional coverage guarantee is asserted. The source evaluator contains an empty-calibration fallback of 0.5; the receipt does not expose fold-by-fold counts to establish whether that branch was ever exercised. This is an implementation limitation to check before independent reproduction, not an assertion that it occurred.

## Results

| Model-disjoint OOF measure | Value |
|---|---:|
| Step count | 60,426 |
| Step MAE, Δlog RTV | 0.15565 |
| Zero-change baseline MAE | 0.16514 |
| Step Spearman | 0.17841 |
| Within-lineage step Spearman | 0.18956 |
| Nominal 90% step coverage | 90.176% |
| Equal-model average coverage | 88.548% |
| Mean scaled half-width | 0.17849 |
| Curve-level log-final RTV MAE / rho | 0.62903 / 0.38639 |
| Curve-level log-AUC-per-day MAE / rho | 0.37998 / 0.40661 |
| Mean within-model regimen rho | 0.36118 |

Cold-drug five-fold results (58,161 steps): MAE 0.15414 versus zero baseline 0.16454; step rho 0.21071; curve-composite rho 0.4334; nominal 90% empirical coverage 99.998%. The last number is substantial overcoverage, not superior calibration; interval efficiency requires scrutiny.

| Retrospective observed outcome (252 eligible PDX models) | Top-ranked arm | Random-arm mean | Global-best | Observed oracle |
|---|---:|---:|---:|---:|
| Final RTV | 2.19244 | 3.20485 | 1.89488 | 0.65244 |
| AUC RTV per day | 1.37189 | 1.81116 | 1.23242 | 0.71729 |

Mean matched untreated final RTV = 5.30079 (availability may differ by model). Final-RTV top-ranked arm beat random-arm mean in 78.57%, beat or tied global-best in 59.52%; paired bootstrap top-ranked minus random mean = −1.0124, 95% CI [−1.19363,−0.82154]. Top-ranked minus global-best = +0.29756, CI [+0.08594,+0.50941], worse on average. The oracle uses observed outcomes and is not an executable prediction baseline. The random comparison uses the mean of available measured arms for each held-out model. AUC-per-day top-ranked beats random rate 80.16%, versus global-best beats/ties 58.33%.

## Biological interpretation

The time-resolved burden observations provide a direct bridge between intervention context and measured growth dynamics. Molecularly informed ranking is better than the random-arm mean in this cohort, yet cannot be claimed superior to a strong global treatment comparator. One-step interval coverage is not evidence of calibrated multi-step trajectories. The study demonstrates how physical preclinical growth data can inform the control-theoretic research program without treating a static molecular response as tumor volume.

## Source and availability

- Gao et al. (2015), https://doi.org/10.1038/nm.3954; supplementary workbook 41591_2015_BFnm3954_MOESM10_ESM.xlsx.
- Original receipt schema TumorLab.D194.v032.PdxeRobust5FoldCvReceipt.v0.1.0; Git blob SHA-1 261e6a2af4c9a428e57a18d99d7387360cb7103d; date 2026-11-28T05:01:24.514695+00:00.
- Supplement: [aggregate tables and metadata](results.zip). The source workbook, original model-level rows, neural implementation, fold weights and checkpoint artifacts are not distributed. The aggregate archive is not a substitute for an authorized independent rerun.
