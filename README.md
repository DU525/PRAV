# PRAV-Embodied

**Physical Response and Action Value**

Jinbo Du · Research on world models and embodied decision-making

## Research

Predicting a physically plausible trajectory and selecting a useful action are distinct problems. PRAV investigates how predictions of alternative physical outcomes can improve decisions in robot manipulation, particularly under limited observations, computation and time.

The work uses controlled interventions, paired evaluation and comparisons against reference actions.

| Series | Research question |
| --- | --- |
| PRAV-Headroom | How much improvement is available within a candidate set? |
| PRAV-Fork | Can counterfactual branches share computation without changing their outcomes? |
| PRAV-Response | Which physical responses distinguish alternative actions? |
| PRAV-Value | Can a model identify actions that improve on a reference decision? |
| PRAV-Transfer | Can counterfactual knowledge improve an independently acting policy? |
| PRAV-Info | When does additional information justify its physical and computational cost? |

[Research directions](docs/research.md) · [Evaluation protocol](docs/evaluation.md)

## Evaluation software

The [paired-counterfactual-eval](https://github.com/DU525/paired-counterfactual-eval) package provides the evaluation foundation. Its protocol distinguishes candidate opportunity, ranking regret and realized value gain through interventions from a common physical state.

$$
\text{Value gain}=\text{Opportunity}-\text{Ranking regret}.
$$

The software retains its original name and license. See its [initial implementation](https://github.com/DU525/paired-counterfactual-eval/tree/57d37ba11155fe61930b701b25e8c9916a86aa77).

## Publications and artifacts

The [research record index](docs/records.md) lists publicly available materials. Technical reports and experimental artifacts will be indexed individually when released.

## Citation

For attribution to the research project, see [CITATION.cff](CITATION.cff). Cite the original software or the relevant research report when using a specific method or result.

[Changelog](CHANGELOG.md)
