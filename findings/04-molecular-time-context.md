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
