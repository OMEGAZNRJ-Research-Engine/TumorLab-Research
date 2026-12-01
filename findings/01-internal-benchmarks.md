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
