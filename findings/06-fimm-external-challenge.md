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
