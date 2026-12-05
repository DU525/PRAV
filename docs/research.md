# Research directions

PRAV studies the use of physical predictions in action selection. The research is organised around six related questions.

## Headroom

How much improvement is available in a fixed candidate set? We distinguish geometric progress from the utility of the completed task. The outcome depends on the reference action, candidate support and continuation policy.

## Fork

Can alternative actions be evaluated from the same decision state without repeating their shared execution prefix? The relevant comparisons are outcome equivalence, physical integration count and elapsed time. These quantities need not improve together.

## Response

Which physical quantities carry useful information about the consequences of an intervention? We study action-conditioned changes in position, orientation and contact state, with explicit evaluation horizons.

## Value

Can a model identify actions that improve on a reference decision? Prediction accuracy and ranking quality are evaluated separately from net task gain. The comparison retains the reference action and measures both improvements and regressions.

## Transfer

Can knowledge obtained through counterfactual evaluation be transferred into a policy that acts independently? The test is closed-loop performance on new initial conditions, rather than agreement with a teacher on its own data.

## Info

When is additional sensing or computation worth its cost? In contact-rich tasks, observation and computation consume time, and a sensing action may itself change the physical state.

## Shared infrastructure

**PRAV-Eval** refers to the evaluation methodology, including the existing [paired-counterfactual-eval](https://github.com/DU525/paired-counterfactual-eval) package.

**PRAV-Guard** refers to experimental qualification, baseline integrity and reproducibility checks.

The series names identify research questions rather than released models. Results and implementation details will be documented in individual, versioned research records.
