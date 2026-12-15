# Locomotion Notes

Reproduction notes for model-based control in simulation. The focus is how to tell whether a learned model is accurate enough for a policy to use.

## What the experiment contains

| Component | Role | Check |
| --- | --- | --- |
| Transition recorder | Collect state, action, next state and reset flags | Split by episode before sampling windows |
| Learned dynamics | Predict the next state from a state and action | Compare with a persistence baseline that repeats the current state |
| Policy optimization | Train through a differentiable rollout or use PPO in the simulator | Evaluate both policies in the same simulator |

## Separate model error from policy error

1. Reserve whole episodes. Retain timestamps and exclude any pair that crosses a reset.
2. Start from a recorded state and replay the recorded actions. At horizons 1, 5 and 20, compare predicted states with recorded states. Compute errors in physical units for each state group.
3. Repeat from the same initial states with each policy in control. Report episode return, early termination rate and the number of simulator transitions used for training.
4. Record the simulator version, integration step, action scaling and random seeds. Keep evaluation seeds separate from training.

A low one-step error can coexist with poor long rollouts. If errors grow under recorded actions, investigate model drift before changing the policy optimizer. If the discrepancy appears only in closed loop, compare the states visited by the policy with the training distribution.

## Scope

This is a proposed evaluation protocol for an Isaac Lab experiment. It contains no training assets or claims of improved performance. The underlying algorithms and simulation framework are prior work.

## Reading the results

| Observation | Next check |
| --- | --- |
| Both the model and the persistence baseline score well at one step | Compare longer horizons to see whether the model predicts more than small inter-frame changes. |
| Recorded rollouts drift at resets | Check episode boundaries and whether the final observation was replaced by the next initial state. |
| Open-loop predictions stay accurate but closed-loop return falls | Compare action scaling, observation normalization and the state distribution across policies. |

Record the horizon, physical unit and number of valid windows with each error estimate. A longer horizon can silently exclude short episodes and change the evaluation population.
