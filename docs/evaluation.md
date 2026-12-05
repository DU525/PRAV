# Evaluation

The starting point is [paired-counterfactual-eval](https://github.com/DU525/paired-counterfactual-eval). Its original name and citation are retained.

## Paired evaluation

Let $s$ be a restored decision state and $\mathcal{A}(s)$ a fixed, ordered set of candidate actions containing the reference action $b$. The world model selects an action $w$ from this set.

In the original protocol, each branch executes its candidate as the first action, followed by the frozen baseline policy in closed loop for the remainder of the horizon $H$. The outcome $Y(a)$ is the sum of collected rewards divided by $H$. Steps after early termination contribute zero reward.

The three quantities are:

$$
A(s)=\max_{a\in\mathcal{A}(s)}Y(a)-Y(b)
$$

$$
L(s)=\max_{a\in\mathcal{A}(s)}Y(a)-Y(w)
$$

$$
G(s)=Y(w)-Y(b)=A(s)-L(s).
$$

Here $A$ is the opportunity, $L$ the ranking regret and $G$ the realized value gain. Inclusion of the reference guarantees $A\geq0$; selection from the candidate set guarantees $L\geq0$.

The identity is algebraic. Its diagnostic use is to separate candidate coverage from the ability to select a better action. An extension to multi-step interventions or a different task utility requires its own evaluation contract; geometric progress, terminal success and horizon-averaged reward are not interchangeable.

## Experimental comparisons

- Specify the candidate support, reference action, outcome, horizon and continuation policy.
- Establish equivalent starting states and record the randomness and execution contract.
- Use independently sampled origins for statistical inference, not individual branches from an origin.
- Keep oracle outcomes separate from deployment inputs.
- Report physical integration counts and elapsed time separately when comparing computational reuse.

These are evaluation requirements, not a claim that every study has already satisfied them.

The original definitions are available in the [metric specification at the initial commit](https://github.com/DU525/paired-counterfactual-eval/blob/57d37ba11155fe61930b701b25e8c9916a86aa77/docs/metrics.md).
