# KORRKAU Analysis Space — extension v0.1
Date: 2026-12-19

## Purpose
Place observations, claims and relations in an explicit epistemic and mathematical space rather than classify entire texts as fake/non-fake. Randomness is always relative to a specified stochastic/null model. Non-randomness does not imply causation, intentionality, truth or manipulation.

## Dimensions
Represent an analysis as a typed vector (R,C,K,L,E,T,S):
- R: evidence against a specified randomness/null model.
- C: statistical dependence, effect size and uncertainty.
- K: causal evidence, identification assumptions and alternative mechanisms.
- L: formal validity conditional on premises and consistency.
- E: empirical support for propositions.
- T: event order, temporal scope and temporal dependence.
- S: source quality, provenance and independence.
Dimensions need not be numeric or independent statistically. Unknown is null, never zero. No composite score without justified measurement and validation. Two-dimensional plots are projections, not hard taxonomies.

## Randomness module
Input: observation unit, population, sample, sampling process, hypothesis, null model, test statistic, assumptions, alpha (predeclared where confirmatory), number of comparisons, missingness and data provenance.
Methods: exact tests, permutation tests (respect exchangeability), Monte Carlo, effect sizes and confidence intervals, Bayesian model comparison with explicit priors, entropy, mutual information, autocorrelation, multiple testing correction (Holm or FDR as appropriate). For text similarity use corpus-specific baselines controlling topic, language, length, syndicated sources and temporal clustering.
Output: test/model identifier, statistic, sample size, effect size, uncertainty, p-value or posterior where applicable, correction, assumptions, limitations, seed and version, interpretation.
Statuses: not_tested | insufficient_data | assumptions_failed | compatible_with_null | evidence_against_null.
Failure to reject does not prove randomness. A p-value is not P(null|data). Statistical significance is not practical importance. No posterior without explicit model and prior. A single text is not necessarily a statistical sample.

## FSM integration
After RELATIONS_MAPPED, optional subworkflow: DATA_VALIDATED -> NULL_MODEL_DEFINED -> TEST_SELECTED -> TEST_EXECUTED -> ASSUMPTIONS_REVIEWED -> RANDOMNESS_REPORTED. Insufficient data and invalid assumptions are explicit terminal outcomes for the module, not fabricated numeric results. Causal analysis is a separate branch. Merge results into EVIDENCE_ATTACHED and REVIEWED.

## Evaluation
Synthetic independent and dependent data, common-cause models, reverse causation, low-power tests, repeated testing, duplicated news, coincidental lexical overlap. Verify false-positive rate, power, reproducibility and appropriate abstention. Keep exploratory and confirmatory analyses separate.

## Research question
Can observations be placed in a multidimensional evidence space with explicit uncertainty and provenance, without collapsing statistical, causal, logical and factual judgments?
