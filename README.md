https://doi.org/10.5281/zenodo.24707985

# TumorLab Research

Scientific research companion to TumorLab, BioAlchemist and TumorDex, maintained by OMEGAZNRJ LLC.

## Research purpose

TumorLab investigates computational oncology, including molecular-state representation, perturbation and drug-response prediction, generalization to unfamiliar biological contexts, and the eventual use of learned biological dynamics in intervention-design research. The public collection is intentionally separate from the private development repository.

## Research collections

| Collection | Scope | Evidence |
|---|---|---|
| [IMPROVE cross-study audits](collections/improve-cross-study-audits/README.md) | Read-only data qualification, chemical identity, study overlap, numeric feature quality, and controlled graph-distance diagnostics | Previously public, independently downloadable source and synthetic regression tests |
| [Scientific findings](findings/README.md) | Seven research notes on generalization, multi-omic interactions, genetic specificity, molecular time context, BeatAML, FIMM, and cross-assay pilots | Aggregate experimental evidence, including null and negative findings |
| [External-source studies](studies/README.md) | FIMM AML cross-cohort transfer and PDX tumor-volume dynamics | Two detailed reports with compressed machine-readable aggregate evidence and metadata |
| [Consolidated scientific report](reports/TumorLab_Scientific_Findings_v1_0.md) | Twelve research findings and biological interpretations | Cumulative research synthesis with evidence lineage |

The initial audit collection is an exact snapshot of the previously public audit repository at commit `74fef1176ff5b12a8c870997a49433cc80652894`. Its original authorship, source attribution, release manifest and MIT license are retained. See [collection provenance](docs/collection-provenance.md) and [reproduction instructions](docs/reproducibility.md).

## Scientific boundaries

The included audit collection does not train or evaluate a treatment-response predictor. Its observations concern static cell-line assays and dataset qualification, not clinical outcomes. No clinical treatment recommendation or validated patient-specific simulator is supplied. The scientific findings collection separately documents completed predictive-model evaluations, measured observations, hypotheses, negative results and limitations. Its aggregate extracts do not independently reproduce the proprietary model evaluations; see the findings evidence register.

## Citation and archiving

See [CITATION.cff](CITATION.cff) and [Zenodo release instructions](docs/zenodo-release.md). A DOI is not assigned until Zenodo archives a published release. The repository is a research companion, not a release of the proprietary TumorLab application.

## Rights

The original IMPROVE audit collection retains its accompanying MIT license. Its source datasets and dependencies retain their original terms. No additional license for the new repository-level documentation or future TumorLab software is asserted by this preparation commit; the rights holder must select the record-level license before the first Zenodo archival release.

No patient-level records, raw datasets, model weights, credentials, or private development history are included. Publication notes are not a full release of internal engineering documentation, and do not assert completed patent clearance or peer review.
