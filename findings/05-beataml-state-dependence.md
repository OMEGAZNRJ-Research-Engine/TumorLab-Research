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
