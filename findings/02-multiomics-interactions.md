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
