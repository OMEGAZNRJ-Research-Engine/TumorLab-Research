# TumorLab scientific findings — research notes, December 2026

These notes document measured relationships, model behavior and falsification results from the TumorLab research program. Authorship: Ziad Fawaz, OMEGAZNRJ LLC. They are preliminary scientific disclosures, not peer-reviewed articles or clinical advice. Model identifiers distinguish experiment lineages; they do not disclose private implementation.

| Note | Research question | Main result |
|---|---|---|
| [01 — Internal benchmarks](01-internal-benchmarks.md) | Does predictive performance transfer across biological entities? | Errors increase on unfamiliar drugs; longitudinal normalized-state forecasts improve over persistence. |
| [02 — Multi-omics and interactions](02-multiomics-interactions.md) | Do all molecular inputs improve interaction prediction? | Removing two modalities improved measured interaction correlation; main-effect and interaction performance can diverge. |
| [03 — shRNA consensus and specificity](03-genetic-specificity.md) | Does measured consensus response agree more closely with predicted signatures? Does the model discriminate target identities? | Consensus agreement is stronger in matched contexts; target-specific signal is detectable but weak and amplitude compressed. |
| [04 — Time-dependent molecular contrasts](04-molecular-time-context.md) | Can reconstructed RNA retain differences across cell backgrounds and exposure times? | Two cell lines show matching directions of temporal change, but intervention contrast reconstruction remains weak. |
| [05 — BeatAML state dependence](05-beataml-state-dependence.md) | Does specimen-specific modeling add information beyond compound effects? | Original external predictions underperform a drug-only comparator; a subsequent supervised readout recovers a small increment on a previously examined cohort. |
| [06 — FIMM external challenge](06-fimm-external-challenge.md) | Does the recovered interaction signal transfer without fitting on the new cohort? | Small positive rectangle association, but within-specimen ranking worsens and required calibration gates are not evaluable. |
| [07 — Cross-assay exploratory pilots](07-cross-assay-pilots.md) | How sensitive are predictions to cell identity, molecular profile and assay? | Both encouraging and contradictory pilot findings; inference execution is not validation. |

See [evidence register](evidence-register.md) for source identifiers and documentary lineage. The public notes are curated aggregate extracts, not complete internal research decisions or source reports. The private implementation, per-patient rows, source matrices, checkpoint weights and unreviewed methods are not redistributed. Exact reproduction of private model evaluations requires additional authorized materials; the independent IMPROVE audit code is separately included. No new numerical experiment was performed to prepare these notes.
