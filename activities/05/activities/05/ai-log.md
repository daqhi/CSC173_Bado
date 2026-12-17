# AI logs

## Elia (tool: Gemini)

| # | Station | Prompt | Answer in 1–2 lines | ✅ / ❌ / ❓ |
|---|---|---|---|---|
| 1 | A | Explain the Markov property and discount factor γ using a simple analogy. | The Markov property means that the next state depends only on the current state and action, not past history. A low γ prioritizes immediate rewards, while a high γ gives more importance to future rewards. | ✅ |
| 2 | A | Compute G₀ for R₁=0, R₂=+1, R₃=+5, R₄=0, R₅=+10 with γ=0.9. | Calculated each discounted term and summed them to get G₀ = 11.511. | ✅ |
| 3 | A | Why is the reward for action Aₜ written as Rₜ₊₁ and not Rₜ? | The reward is received after the action is taken, arriving alongside the next state Sₜ₊₁. | ✅ |
| 4 | C | Compute Q(s₈, a) for Right, Up, Left, and Down with 10% slip shared equally and initial V=0. | Calculated the expected action values: Right = 9.00, Up = 0.50, Left = 0.50, and Down = −0.57. | ✅ |
| 5 | C | Explain why the best action in s₃ changes from Down to Left when s₆ is a −10 cliff. | Moving Down has a 90% chance of entering the cliff and receiving a −10 reward, so moving Left toward s₂ provides a higher expected return. | ✅ |
| 6 | C | Why does Slide 18 say V(s₉) = 10 but use 0.0 for s₉'s future value? | Since s₉ is a terminal state, the agent receives +10 upon entering it, and the episode ends with no additional future reward. | ✅ |

## Kristelle (tool: ChatGPT)

| # | Station | Prompt | Answer in 1–2 lines | ✅ / ❌ / ❓ |
|---|---|---|---|---|
| 1 | B | Explain the difference between Vπ(s) and Qπ(s,a) using a small grid example, and why an agent with Q does not need transition probabilities while V does. | V evaluates a state, while Q evaluates a state–action pair. Q enables direct greedy action selection, whereas V alone requires one-step lookahead using transition probabilities and rewards. | ✅ |
| 2 | B | If π(Right\|s₅) = 0.7 and π(Up\|s₅) = 0.3, and the agent samples 100 actions, how many will be Right? | The expected count is 100 × 0.7 = 70 Right and 30 Up. Actual counts may differ because stochastic sampling varies randomly across runs. | ✅ |
| 3 | B | Is a trial-and-error robot model-based or model-free, and what does it need to become model-based? | A robot learning directly through trial and error without an environment model is model-free. To become model-based, it needs transition and reward models that it can use to predict outcomes and plan ahead. | ✅ |
| 4 | D | Explain in simple terms (under 80 words each): (1) why DQN is restricted to discrete actions, (2) experience replay and target networks in DQN, and (3) why REINFORCE has high variance. | Standard DQN outputs Q-values for a finite set of discrete actions. Experience replay reduces sample correlations and reuses experiences, while target networks stabilize learning targets. REINFORCE has high variance because it relies on sampled episodic returns. | ✅ |
| 5 | D | How many different 84×84 grayscale images exist with 256 levels? Express the answer as a power of 10 and show the calculation. | There are 84 × 84 = 7,056 pixels, giving 256^7,056 possible images. Using logarithms, this is approximately 10^16,992.54, illustrating why tabular Q-learning is impractical for pixel-based states. | ✅ |
| 6 | D | Which algorithm from Slide 27 would you choose to teach a robot arm to reach for a cup, and why? | SAC supports continuous joint movements, encourages exploration through entropy, and provides sample-efficient learning. DDPG is also suitable because it supports continuous robotic control. | ✅ |
| 7 | C | In a 3×3 Grid World where the goal s₉ gives a +10 reward and γ = 0.9, what is Q(s₈, Right) on the first Bellman backup when all initial state values are zero? | The AI answered +10 assuming deterministic movement. However, Slide 18 includes a 10% slip probability, resulting in an expected action value of 9.00. | ❓ |
