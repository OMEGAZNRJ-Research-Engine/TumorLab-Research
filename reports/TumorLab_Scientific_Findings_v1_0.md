# TumorLab — Scientific findings and biological relationships

**Ziad Fawaz · OMEGAZNRJ LLC · v1.0 · 2026-12-01**

## Executive summary

This report consolidates twelve research findings from the TumorLab program, organized by experimental setting, observed relationship, biological interpretation and evidentiary boundaries. It preserves the seven existing scientific notes without numeric reduction, adds five later or previously separate findings, and links two detailed external-source study reports and compressed aggregate tables. The research distinguishes measured laboratory biology from learned model behavior. None of these studies establishes a clinically validated treatment-selection tool. Original training scripts, model weights, source receipts and patient-level evidence remain governed separately.

## Reading guide

Sections 01–07 are the previously published note texts (preserved as written). Sections 08–12 extend the findings with later AML transfer, PDX dynamics, CRISPRi transfer, TP53 stratification and source-qualification relationships. Original study identifiers and metrics are retained. This is a living research report, not a peer-reviewed manuscript.

# 01 — Generalization and temporal-state prediction

**Evidence:** D193-v0.5.1 release; cumulative research review dated 2026-11-15. Internal evaluation, not independent clinical validation.

## Results

| Evaluation regime | MAE |
|---|---:|
| Cold-cell | 0.059945 |
| Cold-drug | 0.098521 |
| Double-cold | 0.102901 |

Earlier D179 historical cold-cell evaluation reported Pearson r = 0.8167. These model versions and metrics should not be conflated. Cold-cell excludes the evaluated cell entity, cold-drug excludes the evaluated chemical entity, and double-cold excludes both according to the original split contract. The drug-response evaluation concerns harmonized in-vitro AUC, not patient response probabilities. The greater error in chemical novelty regimes indicates that prediction of unfamiliar interventions is a more difficult problem in these evaluations; it is not a controlled causal comparison of novelty alone.

GLASS internal longitudinal evaluation (n = 107) reported normalized-state MAE = 0.071930 versus persistence MAE = 0.178267. This supports forecasting on that measured state representation, not physical tumor volume, survival or treatment benefit.

## Negative result worth retaining

The earlier D182-v1.2.0 adaptive-skill experiment reduced weighted selection-cohort MAE from 0.082448 to 0.082136, yet increased error against its frozen teacher on separate entity-disjoint cold-cell, cold-drug and double-cold evaluations. Nominal 90% intervals covered 80.79% and 80.05% in the two drug-novelty regimes. Internal selection improvement therefore did not guarantee external generalization or nominal uncertainty coverage.

## Implications

Maintain entity-disjoint evaluation and separate selection from assessment. Use persistence and empirical drug-level comparators. Report native error metrics, uncertainty coverage and task definitions rather than interpreting 1−MAE as clinical accuracy.

Sources: IMPROVE CSA v2 (https://doi.org/10.5281/zenodo.15258883), GLASS longitudinal glioma data; D193 cumulative evidence review and D182 academic research record. See the evidence register. This note is an aggregate disclosure, not a distribution of model code or a reproduction of its private training pipeline.


---

# 02 — Molecular modalities and cell–drug interaction prediction

**Study:** TL-ABL-001 and TL-ABL-002, sealed November 2026; frozen D193-v0.5.1, 2,000 paired seven-modality cases, 16,000 evaluations per study. Findings from Pass #2.1 evidence record dated 2026-11-22.

## Why interaction contrasts matter

For two biological contexts A and B and two interventions X and Y, define the measured difference-in-differences
```
I = (y[A,X] - y[A,Y]) - (y[B,X] - y[B,Y])
```
and calculate the equivalent predicted contrast. Correlation of predicted and observed contrasts evaluates context-dependent response relationships beyond additive context and intervention effects. Rectangles share observations; they are not independent experiments.

## Observations

The full seven-modality baseline had MAE 0.08887, Pearson r = 0.6520, interaction correlation r_2x2 = 0.1264 (3,030 quads; 95.4% CCLE/gCSI), and fixed-width nominal 90% coverage 90.05%. Coverage by split: cold-cell 86.30%, cold-drug 92.42%, double-cold 91.56%. Signed residual drift: +0.0254 overall; +0.0110 cold-cell, +0.0251 cold-drug, +0.0414 double-cold.

| Comparison | Recorded finding |
|---|---|
| Removing RPPA | MAE degrades in 14/15 source/split domains; pooled interaction correlation change −0.0658 |
| Removing miRNA and discrete copy number together | Pooled r_2x2 0.1264 → 0.1807 (+0.0543; reported +43%); double-cold 0.0781 → 0.1509 |
| Mutation-count ablation | Cold-cell interaction correlation change −0.0913 versus cold-drug +0.1092 |
| Paired replay | Max absolute output difference between matched ABL-001/002 evaluations = 0.0 |

The evidence record also distinguishes RPPA+RNA contributions to main-effect performance from RPPA+methylation contributions to interaction performance. Earlier split-aware complete 2×2 diagnostics in CCLE found cold-cell r = 0.378 (+3.88% versus zero-interaction baseline), cold-drug r = 0.225 (−0.51%) and double-cold r = 0.018 (−7.41%). These are from a separate diagnostic, not the ABL pooled cohort.

## Scientific interpretation

Adding modalities is not automatically beneficial to every predictive objective. Removing selected modalities improved interaction correlation on this retrospective cohort, while other channels were important to retaining performance. This is evidence of model/representation behavior, not proof that miRNA or copy-number biology is intrinsically irrelevant, or that a modality ablation demonstrates a causal biological mechanism. No prospective pruning claim is made.

Source: IMPROVE CSA v2 (https://doi.org/10.5281/zenodo.15258883); archived TL-ABL-001/002 evidence; Pass #2.1 baseline and failure-mode sections. Full private architecture and row-level evaluation outputs are not disclosed.


---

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


---

# 04 — Context-dependent temporal changes after ZMIZ1 knockdown

**Source:** GSE133381, MCF7 and T47D, estrogen condition, siZMIZ1 versus control; D193 cumulative evidence review 2026-11-15. Two selected cell lines, one selected replicate per condition/time. Eight same-time RNA reconstructions across 3 h and 6 h, not predictions of a future timepoint.

| Context | Measured gene-level knockdown/control contrast RMS (3 h → 6 h) | Model output contrast RMS (3 h → 6 h) |
|---|---|---|
| MCF7 | 0.166978 → 0.270312 (+61.9%) | 0.001298 → 0.002011 (+54.9%) |
| T47D | 0.177752 → 0.150709 (−15.2%) | 0.001391 → 0.001280 (−8.0%) |

Measured original-gene log1p(CPM) contrast and model output contrast are in different coordinate spaces. Only the within-representation change direction is compared; their absolute RMS values are not equivalent biological effect sizes. The observed 3 h→6 h contrast temporal cosine was 0.235 for MCF7 and 0.206 for T47D in the measured sketch; corresponding model values were 0.223 and 0.085.

## Direct same-coordinate comparison at 3 h

| Context | Measured sketch RMS | Predicted RMS | Retained contrast magnitude | Signed contrast cosine |
|---|---:|---:|---:|---:|
| MCF7 | 0.033402 | 0.001298 | 3.89% | −0.0075 |
| T47D | 0.031885 | 0.001391 | 4.36% | +0.0822 |

The review reported that the direct same-coordinate 6 h comparison was unavailable in its committed artifacts; do not infer a 6 h alignment score. The original 6 h observations were previously examined.

## Meaning

The measured perturbation contrast strengthens over time in one cellular background and weakens in the other. The model preserves that direction in these two retrospective examples, yet severely attenuates measured intervention contrast at 3 h and has near-zero signed directional agreement. The observation is a useful candidate for larger independent cell-context/time experiments, not a generalized law about ZMIZ1 or a validated dynamic tumor model.

Source accession: https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE133381.


---

# 05 — Drug identity versus specimen-specific response in BeatAML

**Studies:** EXT006 frozen baseline, latent recovery v0.1.0 and residual evaluation v0.2.1 (2026-11-25). Ex vivo measured drug response, not patient clinical response.

## Original external benchmark

47,141 measured pairs from 479 patients, 520 specimens, 141 scored inhibitors and 244 dose strata. Comparison uses range-normalized ex vivo viability AUC (lower means greater sensitivity); cross-protocol absolute calibration was not established. Predictions were frozen before measured-response evaluation.

| Spearman statistic | Full prediction | Additive comparator | Drug term | Interaction only |
|---|---:|---:|---:|---:|
| Pooled | 0.176779 | 0.233453 | 0.237559 | −0.010893 |
| Macro within drug | −0.034556 | −0.022726 | undefined | −0.025824 |
| Macro within dose stratum | −0.026038 | −0.016285 | undefined | −0.014430 |
| Macro within specimen | 0.185112 | 0.248952 | 0.248952 | −0.019090 |

A patient-excluded measured drug/dose mean attained pooled Spearman 0.626725 (47,068 common pairs; other patients' measured outcomes, not an independent prediction-only model or within-stratum comparator). Paired patient bootstrap mean full-minus-additive within-specimen rho = −0.062557, 95% CI [−0.06930239443144183, −0.056076713355624454], 478 patients. Among 20,000 sampled measured rectangles and 6,861 measured preference reversals, full contrast Spearman = −0.018507, sign accuracy = 0.493625, reversal accuracy = 0.037458. These contrast samples are dependent.

## Recovery of small specimen-related response information

Subsequent evaluations used Waves 1+2 for fitting (283 patients, 27,229 rows), Waves 3+4 for evaluation (169 patients, 178 specimens, 16,360 measured pairs; 15,527 common calibrated-support pairs). The latter cohort was previously examined. The original model remained frozen. The following are selected research outcomes, not a disclosure of the proprietary readout implementation.

| Evaluation | Incremental R² beyond common original drug/dose and specimen baseline | Rectangle Spearman |
|---|---:|---:|
| Original supervised frozen-representation readout | +0.002600281041411634 | +0.05721804206081656 |
| Fit-selected subsequent residual readout | +0.002874143063680057 | +0.05741202470353006 |

First readout: patient-bootstrap 95% CI [0.00008629159797833576, 0.005289383261397203], patient-block permutation p = 0.000999000999000999 (1,000 draws). Increment beyond drug/dose alone = +0.0032446433047524925, CI [−0.0006365392948177949, 0.006979975054481574], includes zero.

Subsequent readout: paired increment versus first readout +0.0002738620222684952, CI [−0.0007922049110447649, +0.0013834306217011148], not paired superiority. Patient-block null p = 0.0001999600079984003 (5,000 draws). Macro within-drug Spearman 0.017024532319936208, p = 0.47430513897220555. Nominal 90% cross-conformal diagnostic coverage = 0.855219939460295 on common-support pairs; failed specified 0.88–0.92 diagnostic window. No finite-sample split-conformal guarantee.

## Drug-level association findings

For the subsequent fit-selected readout, separate interaction Spearman association tests against patient-block shuffled nulls (117 drugs with at least 20 observations, BH correction):

| Drug | Interaction rho | BH q |
|---|---:|---:|
| Elesclomol | +0.33628761382503697 | 0.015596880623875225 |
| Selumetinib | +0.2852049166947618 | 0.015596880623875225 |
| Trametinib | +0.24213406292749656 | 0.046790641871625675 |
| Venetoclax | +0.2607141844912251 | 0.015596880623875225 |
| Panobinostat | +0.25203560863615304 | 0.07486502699460108 |
| AGI-6780 | +0.28318268820387926 | 0.07798440311937613 |

The first readout had five interaction q<0.05 associations (Elesclomol, Selumetinib, Trametinib, Venetoclax and Panobinostat). The subsequent readout had four. These are association tests against a shuffled null, not paired superiority tests. Selumetinib and Trametinib concordance motivates a shared MEK/MAPK response hypothesis; it does not demonstrate pathway causality. Negative common-support per-drug ΔR² includes Lovastatin −0.0259, Ruxolitinib −0.0203 and Erlotinib −0.0177 (rounded). A chemistry-shuffle control nearly matched the canonical representation's fit CV error, so chemistry-specific contribution was not convincingly isolated. Clinical confounder audit was not run in this evaluation. A precision issue split 94 near-equivalent dose-key pairs; sensitivity was not established by the sealed evaluation.

## Conclusion

High pooled drug ranking can mask poor specimen-specific prediction. The external baseline was weak; the subsequent research readouts recovered a small conditional signal, with mixed drug-level associations and important calibration/generalization limitations. No independent confirmation, architecture promotion or clinical personalization is claimed from this previously examined cohort. The independent FIMM experiment is reported separately.


---

# 06 — Independent external FIMM challenge: partial transfer and failed ranking criterion

**Study:** EXT007 FIMM v0.1.3, completed 2026-11-26. Frozen predictions and locked outcome evaluation; no FIMM fit for the primary zero-shot evidence. Research use only.

130 specimens × 84 drugs = 10,920 matched slots; primary measured DSS 9,316 observed, 1,604 missing; secondary sDSS 9,558 observed, 1,362 missing. No imputation. DSS and sDSS are different endpoints; evaluation uses the predeclared orientation (endpoint_sign = −1.0). Primary zero-shot comparison:

| Statistic | Value |
|---|---:|
| Interaction rectangle signed Spearman | 0.046199557805384886 |
| Sign accuracy (20,000 rectangles) | 0.5081 |
| Patient-block permutation p (5,000 draws) | 0.006798640271945611 |
| Patient-cluster bootstrap 95% CI (1,000 draws) | [0.003262172694655269, 0.08598833673662407] |
| Macro within-drug interaction Spearman | 0.026991810415844687 |
| Macro within-drug bootstrap 95% CI | [−0.0008156926058276021, 0.05305617199097459] |
| Macro within-specimen Spearman | 0.1955877266672939 |
| Macro within-specimen comparator | 0.3288369560171195 |

Ten prespecified overlapping drugs (descriptive association rho): Selumetinib 0.22211728771568254; Trametinib 0.1587969547664365; Venetoclax 0.10399347396233014; Panobinostat −0.028440250289172565; AGI-6780 0.02104233914435662; Midostaurin 0.060981275707326366; Sorafenib 0.07681298868761757; Quizartinib 0.22718516344277057; Linifanib 0.1131082078836858; Cabozantinib 0.11082796360208533. These are not multiplicity-adjusted mechanistic findings. Primary DSS had no observations for Cytarabine.

## Locked decision

Gate 1 NOT_EVALUABLE; Gate 2 NOT_EVALUABLE; Gate 3 FAIL (within-specimen ranking non-degradation); Gate 4 NOT_EVALUABLE. Calibrated arms were not evaluable because test coverage had fewer than 60 patient clusters. Do not convert unavailable scores to zero or claim calibration passed. A separate auxiliary target-cohort fitted regime gave heldout ΔR² = −0.0021614927751661558 versus its fit-dose/specimen baseline (3,665 heldout rows; 43 observed patients of 44 assigned). Source drug identity was alias-based; independent structure verification and RNA preprocessing scale parity were not established in this audit.

## Conclusion

The external result retains a small positive interaction contrast association but does not establish useful specimen-specific ranking, calibrated absolute efficacy or clinical benefit. It is valuable partial transfer evidence alongside a direct negative result. No model/architecture promotion was authorized. See evidence register for verified report lineage and limitations of receipt verification.


---

# 07 — Cross-assay and RNA-context exploratory pilots

**Evidence:** D193 cumulative review 2026-11-15. These small pilots have different sources, endpoints and denominators; they must not be pooled as one validation dataset.

| Experiment | Observation |
|---|---|
| RX-COMB-001 C–G | 5 assay contexts × 3 operators, 15 completed outputs. Observed Beat AML pair favored Trametinib; every evaluated model context favored Bortezomib. Changing assay context altered magnitude, not this ordering. |
| TL-FL-002/003 | 20 unseen chemicals evaluated for each of two RNA profiles from a foreign sarcoma model. Rank consistency Spearman 1.00, mean absolute AUC shift 0.001296. Only 6/20 had confidently matched independent measurements; Spearman +0.542857, Kendall +0.466667. No accuracy asserted for unmatched compounds. |
| TL-EXT-015 | 10 Beat AML and 5 sarcoma measured cases. Beat AML measured-only rho +0.854545, hypothetical-mode rho +0.830303; sarcoma rho 0. Assay comparability limitations apply. |
| TL-EXT-016 | 4 PRISM models × 2 compounds × 2 learned assay contexts, 16 predictions. ARV-825 cell ranking rho +1.00; Docusate rho −0.40. Within-compound pairs 8/12 concordant per context. Not an independent holdout. |
| TL-EXT-016 RNA reassignment | 16 original, 16 within-lineage reassigned, 16 cross-lineage reassigned predictions. Cross-lineage PRISM agreement falls to 4/12. Three of 24 planned assignment shards executed; no result asserted for remaining 21. |

For the original 4×2 predicted PRISM-related grid, the two-way additive cell/drug decomposition gave interaction residual RMS 0.003262 in CTRPv2 conditioning and 0.004162 in GDSCv2 conditioning. The drug gap varied across cell profiles, but ranking of cells persisted across two interventions.

## Meaning

RNA context can change predicted responses without necessarily changing compound preference; this is not enough to establish specimen-specific intervention selection. Stable rankings can be consistently wrong. Outcome matching, cross-protocol endpoint definitions, negative controls and independent larger cohorts remain central to interpretation.

These exploratory associations do not identify treatment plans, causal molecular mechanisms or clinically valid patient responses.


---

# 08 — Later external AML transfer and uncertainty

**Setting.** D194 v0.4.6, BeatAML2 → FIMM ex vivo DSS and sDSS; 104 patients, 8,930 matched DSS pairs, 46 calibration patients and 58 test patients. See [full study 01](../studies/01-fimm-aml-transfer/README.md).

**Pattern.** WES-only within-drug rho 0.11045; RNA-plus-WES damped 0.11535. Within-specimen rho 0.48580 versus 0.48407, and global-best 0.49404. Nominal 90% empirical DSS coverage 91.12% for the damped arm with MAE 4.6101; the WES-only comparator achieved 91.45% with MAE 4.6178. These are later findings, not a replacement of the earlier EXT007 failed/non-evaluable gates.

**Biological meaning.** Mutation-linked responses may transfer across AML screening cohorts; RNA may provide modest complementary signal for some comparisons. Neither broad rank superiority nor an individual treatment mechanism is established. The calibration map and residual quantile share a patient-disjoint calibration partition, so the observed coverage is not a formal patient-level conformal guarantee.

# 09 — PDX longitudinal tumor burden

**Setting.** D194 v0.3.2, 277 PDX models, 62 treatments, 4,704 curves, 60,426 transitions, grouped five-fold validation within the externally sourced dataset. See [full study 02](../studies/02-pdxe-volume-dynamics/README.md).

**Pattern.** Step MAE 0.15565 versus zero-change 0.16514. Step coverage 90.176%, equal-model coverage 88.548%. Top-ranked final RTV 2.19244 vs random-arm mean 3.20485 and global-best 1.89488 across 252 models. Cold-drug 99.998% coverage indicates overcoverage rather than near-perfect calibration.

**Biological meaning.** Unlike a static molecular signature, the PDX endpoint directly represents changes in measured tumor volume. It supports research on treatment-sensitive growth dynamics, while strong comparator results constrain claims of individualized intervention ranking.

# 10 — External CRISPRi perturbation transfer: Replogle 2022

**Setting.** D194 v0.3.0 blind Replogle local receipt v0.4.0, dated 2026-11-29, reporting three external screens and three candidate genetic-response configurations, with Replogle held external to training. K562 essential: 2,101 targets / 728 landmarks; K562 GWPS: 10,353 targets / 721 landmarks; RPE1: 2,460 targets / 813 landmarks. Source nonfinite measurements were recorded (518 infinities in K562 GWPS, 136 in RPE1); the receipt reports no dropped landmark columns.

| Screen | v0.2.0 all-target r | Stage A2 | Stage A3 |
|---|---:|---:|---:|
| K562 essential | 0.03430 | 0.03363 | 0.02609 |
| K562 GWPS | 0.00792 | 0.00713 | 0.00552 |
| RPE1 | 0.02875 | 0.02754 | 0.01666 |

All v0.2.0 target-permutation p_upper values are 0.001 as recorded. Stage A3 minus v0.2.0 paired all-target differences: −0.00821 (CI [−0.01128,−0.00522], p=0.002); −0.00239 (CI [−0.00353,−0.00131], p=0.002); −0.01208 (CI [−0.01608,−0.00783], p=0.002), respectively. Mean column-centered OE/KD cosine changes from +0.23355 (v0.2.0) to −0.26267 (A3). Recorded recommendation: retain sealed v0.2.0 S6 branch; no zero-significant-regression criterion met.

**Biological meaning.** Target-specific information exists on an external CRISPRi source, but the magnitude of agreement is weak. Perturbation operator semantics and direction cannot be assumed interchangeable. A more complicated candidate may harm actual external transfer even when an internal objective improves. These are model-response observations, not validated mechanistic gene effects.

# 11 — TP53-mutated AML response heterogeneity

**Setting.** D194 v0.4.0 retrospective audit of EXT006, 2026-11-28. 43,560 WES-matched pairs across 478 specimens, of which 45 TP53-mutated (3,924 pairs) and 433 TP53-wild-type (39,636 pairs). No model weight changes.

| Group | Mean observed AUC | Mean predicted AUC | MAE | Within-inhibitor rho |
|---|---:|---:|---:|---:|
| TP53-mutated | 0.72696 | 0.92366 | 0.21186 | −0.11040 |
| TP53-wild-type | 0.68468 | 0.92452 | 0.25342 | −0.02623 |

**Pattern and biological meaning.** The observed ex vivo response distributions differ descriptively by TP53 status; the original model's group means are almost identical. This suggests that genotype-associated vulnerability/resistance information warrants explicit evaluation, not that TP53 causes a specific treatment response. Unequal group sizes, co-mutations, disease stage, assay and sampling can confound the comparison. No patient-level cases are disclosed.

# 12 — Cross-study data qualification and chemistry

**Setting.** Original IMPROVE CSA v2 read-only audits (587,709 response records, 785 response-linked cell-line identifiers, 749 response-linked harmonized chemical identifiers). See [independent audit collection](../collections/improve-cross-study-audits/README.md).

**Pattern.** 86 of 749 harmonized drug IDs have multiple distinct nonblank metadata SMILES; five IDs have conflicting assigned stereochemical representations after manual/source review. Twenty-three multi-fragment reference SMILES share extreme Diameter/Radius values of 100,000,000; controlled synthetic molecules reproduce the behavior. Methylation has 625,792 missing linked entries (~4.07%), and all 785 linked cells contain missing values; continuous and discrete copy number share 192 missing positions.

**Biological meaning.** Biological response depends on actual compound identity, dose and experimental context; a common label is not sufficient to establish identical preparations. Missing or extreme molecular values should be interpreted through assay and representation semantics, not blindly imputed or called invalid. These are data-qualification findings, not claims that source benchmark annotations or published results are erroneous.

# Synthesis and research implications

Across pharmacological, genetic, temporal and cross-assay studies, three recurring relationships emerge: (1) strong pooled or reconstructed-state agreement can hide weak intervention-specific information; (2) molecular modalities and perturbation operators contribute differently depending on the endpoint and evaluation context; (3) uncertainty calibration and predictive discrimination must be measured separately. The most valuable next scientific work is prospective source-disjoint testing of the drug-level and genotype-associated hypotheses, model-cluster and patient-cluster calibration with independent map-fitting, and longitudinal trajectory evaluation against strong baselines. These are research priorities, not a change to the locked engineering plan.

# Additional evidence provenance

- D194 v0.4.6 Arm J damped verification receipt: 188eaaf1495caad496e00d8c9d18652e417682e7 (Git blob SHA-1), 2026-11-28T19:26:19.462178+00:00.
- D194 v0.3.2 PDXE robust 5-fold receipt: 261e6a2af4c9a428e57a18d99d7387360cb7103d (Git blob SHA-1), 2026-11-28T05:01:24.514695+00:00; v0.3.1 workbook-preparation receipt supplies source workbook identity.
- D194 v0.3.0 BlindReplogle2022LocalReceipt.v0.4.0, 2026-11-29; D194 v0.4.0 Tp53UnsolvedAmlAuditReceipt.v0.1.0, 2026-11-28. Results transcribed from the committed aggregate receipts. Source studies and experiment records are not a substitute for independent re-execution.


---

# Evidence register

Publication notes prepared 2026-12-01 from existing project records. The original research remains preserved in the private TumorLab repository and its sealed numerical archive. These public extracts identify the research lineage without publishing private paths, code, model parameters, patient records, or original restricted data. Source record identifiers below are for traceability; they do not imply public access.

| Note | Original evidence record |
|---|---|
| 01 | D193-v0.5.1 scientific report; TL-D193-POSTTRAIN-EVIDENCE/v0.1.0 dated 2026-11-15; academic monograph D182-v1.2.0 historical result |
| 02 | TL-ABL-001 and TL-ABL-002 v0.1.0; sealed Pass #2.1 research evidence dated 2026-11-22; prior 2×2 CCLE contrast diagnosis |
| 03 | TL-GEN-004/ConsensusPair/v0.1.0 matched_summary.json (2026-11-21); TL-GEN-007 retrospective numerical result review (2026-11-26) |
| 04, 07 | TL-D193-POSTTRAIN-EVIDENCE/v0.1.0 (2026-11-15) |
| 05 | EXT006_MEASURED_EVALUATION.html, 2026-11-25; EXT006_LATENT_RECOVERY v0.1.0 findings; EXT006-RESID v0.2.1 findings |
| 06 | EXT007 FIMM v0.1.3 independent post-unblinding audit, 2026-11-26 |

## Recorded artifact digests

These SHA-256 values are reported in the original reviews; they are not claims that the public note contains those artifact bytes. Where prior review did not independently rehash an artifact, that limitation is retained.

- GEN-007 uploaded original result JSON: `1c1769abad5d684864f4823b7aee575f8241f312e8f3f144672b793e13a1b3b7`.
- EXT006 original baseline receipt: `6b169691fed917f1c840af40145e445beaa7f2ab8f33fce28e107a67fb2294a7`.
- EXT006 latent recovery report: `df14bcecb8104953123724d3643c71171eec4e298585fe70e72d7df4ea5d3ebb`.
- EXT006 residual report: `41e0ff4eef4b772db6aeda675d091e3ec7f652f915fec456005381b20d7e9571`. Report and fit-lock matched receipt; five NPZ payloads not independently byte-verified in that review.
- EXT007 report: `3a015dc62f38db8cc63fbaa1ddb08eae56277c8a0882029027343776a69fd91d`; outcome intake audit: `ef50118bde7b72f7839f5a8db8e7c85627ec5d3989ad7c32db2c202a1b426e01`; completion receipt: `014567dbacee3d36c12d3c5cf3cbabfbdcca159d2eab24ff7162a1edd577f3ed`. Prior independent review matched these three JSON files; measured-outcome-lock TSV bytes were not independently rehashed.

## Dataset attribution

IMPROVE CSA v2: https://doi.org/10.5281/zenodo.15258883. LINCS GSE92742 and ZMIZ1 perturbation study GSE133381: original NCBI GEO records. Additional experiment sources include GLASS, BeatAML2, FIMM AML ex vivo drug screening and PRISM. Full release-specific references and terms must accompany any later manuscript or redistributable numerical package. The original data are not redistributed here.

These are research notes with selective aggregate evidence. They do not constitute an independent reproduction package for the trained models. New model runs, unrestricted data redistribution, final intellectual-property clearance, peer review, and a repository-wide license are not represented as completed.
