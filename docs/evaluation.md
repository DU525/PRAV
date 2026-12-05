# Evaluation

The starting point is [paired-counterfactual-eval](https://github.com/DU525/paired-counterfactual-eval), a separate evaluation package. Its original name and citation are retained.

The protocol restores a common decision state, evaluates a finite set of candidate first actions and uses a specified baseline policy for the subsequent trajectory. Let Y(a) denote the measured outcome of candidate a under that contract, b the reference action and w the action chosen by the model.

- Opportunity: A = max Y(a) - Y(b).
- Ranking regret: L = max Y(a) - Y(w).
- Value gain: G = Y(w) - Y(b).

These quantities satisfy G = A - L. This identity is algebraic; its purpose is to distinguish a lack of useful candidates from failure to select them.

The reference action must be included in the candidate set for opportunity to be nonnegative. A change in candidate support, outcome definition, intervention duration or continuation policy changes the evaluation contract. Results from such contracts should not be pooled without justification.

The protocol uses independent origins as the statistical unit, rather than treating branches from one state as independent observations. Oracle outcomes are for evaluation, not policy inputs.

See the original [metric definitions](https://github.com/DU525/paired-counterfactual-eval/blob/main/docs/metrics.md) and [initial implementation](https://github.com/DU525/paired-counterfactual-eval/commit/57d37ba11155fe61930b701b25e8c9916a86aa77) for the implementation and its history.
