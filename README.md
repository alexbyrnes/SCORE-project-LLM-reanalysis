# SCORE project LLM reanalysis

A prompt to pull direction of errors (towards or away from publishability) found in the DARPA SCORE project. Tested in ChatGPT, Claude, Grok, and Gemini in December 2026.


```
Analyze the data from Miske et al. (2026), “Investigating the reproducibility of the social and behavioural sciences,” the DARPA SCORE study.

Research question: When published results cannot be reproduced, are the original p-values more often smaller or larger than the reproduced p-values?

Data sources:

- Paper: https://doi.org/10.1038/s41586-026-10203-5
- Archived data: https://osf.io/kmvst/
- Living repository: https://osf.io/ed8pj/
- Alternative extracted data: https://raw.githubusercontent.com/Ciencia-a-Mordiscos/lab/main/papers/2026-04-04-reproducibilidad-ciencias-sociales/datos/diferencias_p_values.csv

Prefer the official archived data. Verify the provenance of any alternative dataset.

Focus on claims classified as not reproduced, but also report results for all paired p-values.

Define:

- Favorable discrepancy: original p < reproduced p.
- Unfavorable discrepancy: original p > reproduced p.
- Equal values: ties.

Conduct three analyses:

1. Exact p-values only. Exclude inequality-reported p-values and count favorable and unfavorable discrepancies.
2. Include inequalities where direction is certain. For example, an original p < .05 and reproduced p = .08 is favorable, but reproduced p = .02 is indeterminate.
3. Midpoint imputation. Replace inequality-reported p-values with half their upper bound and repeat the analysis.

If reporting operators are unavailable, flag conventional thresholds (.05, .01, .001, .0001) as potentially inexact and clearly label these analyses as approximations. Examine whether alternative treatments of recorded zeros and rounding change the conclusions.

For each analysis, report counts, exclusions, ties, and the percentage of directional discrepancies favoring the original publication. For analyses 1 and 3, perform a one-sided exact binomial test against a 50:50 split and report confidence intervals. Analysis 2 should remain descriptive because inequalities create asymmetric ascertainment.

Separately, count how often results lose versus gain statistical significance at the .05 threshold, excluding ambiguous crossings.

Provide:

- A concise table of actual calculated results.
- A short, executable base R script reproducing the calculations.
- An assessment of whether the evidence supports a directional asymmetry and whether that conclusion survives reasonable sensitivity analyses.

Distinguish reproducibility discrepancies from demonstrated researcher errors. Discuss publication selection and dependence between claims from the same paper.

Actually retrieve the data and execute the calculations. Do not invent results or conceal data-access limitations. Prioritize simplicity, transparency, and independent verifiability.

```
