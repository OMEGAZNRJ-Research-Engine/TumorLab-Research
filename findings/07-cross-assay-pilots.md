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
