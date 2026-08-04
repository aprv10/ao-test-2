# Reinforcement Learning Basics

Reinforcement learning (RL) trains an agent to choose actions that maximize long-term reward while interacting with an environment.

## Core concepts

- **State**: the information available to the agent at a given time.
- **Action**: a choice the agent can make.
- **Reward**: feedback received after an action.
- **Policy**: the strategy that maps states to actions.
- **Value**: the expected future return from a state or state-action pair.

The agent-environment loop is:

1. Observe a state.
2. Choose an action using the policy.
3. Receive a reward and the next state.
4. Update the policy or value estimate.

## Q-learning update

Tabular Q-learning updates an action-value estimate with:

```text
Q(s, a) ← Q(s, a) + α [r + γ max Q(s', a') − Q(s, a)]
```

Here, `α` is the learning rate and `γ` is the discount factor. An exploration strategy, such as ε-greedy action selection, balances trying new actions with using the best-known action.

## Practical checklist

- Define states, actions, rewards, and terminal conditions clearly.
- Scale or clip rewards when their magnitudes vary widely.
- Separate training episodes from evaluation episodes.
- Track return, episode length, and task success—not just loss.
- Set random seeds and keep a fixed evaluation environment for reproducible comparisons.
