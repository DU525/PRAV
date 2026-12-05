# PRAV-Embodied

**Physical Response and Action Value**

Research by Jinbo Du on decision-centric world models and embodied intelligence.

## Research

A world model may predict a plausible physical trajectory without identifying an action that improves the task outcome. PRAV investigates this distinction through controlled interventions, paired physical evaluation and reference-relative action valuation.

The central question is when knowledge of alternative physical outcomes can improve an agent's decision, given limited observations, candidate actions, computation and time.

| Research series | Focus |
| --- | --- |
| PRAV-Headroom | Geometric and task-level action-selection opportunity |
| PRAV-Fork | Equivalent counterfactual branch evaluation and computational reuse |
| PRAV-Response | Action-conditioned physical responses |
| PRAV-Value | Reference-relative action valuation and selection |
| PRAV-Transfer | Transfer of counterfactual knowledge into independent policies |
| PRAV-Info | Information acquisition under physical and computational constraints |

[Research directions](docs/research.md) · [Evaluation protocol](docs/evaluation.md)

## Evaluation software

The earlier [paired-counterfactual-eval](https://github.com/DU525/paired-counterfactual-eval) project provides the evaluation foundation. It separates candidate opportunity, ranking regret and realized value gain through paired interventions from a common physical state.

The package is maintained under its original name and license. Its [initial implementation](https://github.com/DU525/paired-counterfactual-eval/commit/57d37ba11155fe61930b701b25e8c9916a86aa77) records the methodological starting point of this research.

## Research records

This repository currently documents the research program and its evaluation framework. Technical reports, experimental results and associated artifacts are intended to be released as separate versioned records.

See the [changelog](CHANGELOG.md) for repository history and [citation metadata](CITATION.cff) for attribution.
