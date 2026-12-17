# Ask, Verify, Teach: Deep RL
Pair number:  
Partner 1: Elia Fel P. Bado, 2022-0427, Gemini   
Partner 2: Kristelle Marie M. Ybanez, 2022-1242, ChatGPT

## Warm-up (each partner, before comparing)
**Elia:** <br>

W1. In supervised learning someone gives you the right answer. What does a reinforcement learning agent get instead?
Answer: Instead of being told the right answer, a reinforcement learning agent gets a reward (a score or penalty) from the environment after each action, which it uses to learn through trial and error.

W2. An agent can get +2 now or +10 nine steps later. Guess the discount factor γ at which it stops waiting for the +10: γ ≈ ____
Answer: The agent stops waiting for the +10 when the discount factor $ γ is about 0.836.  

W3. In a 3×3 grid where every move has a 10% chance to slip, would you rather walk next to a cliff or take a longer path through the middle? Why?
Answer: I would rather take the longer path through the middle because a single unlucky slip next to the cliff could cause a huge penalty and end the episode.


**Kristelle:**

**W1.** In supervised learning someone gives you the right answer. What does a reinforcement learning agent get instead?
> Instead of getting the right answer, the agent just gets a reward (points or a penalty) after trying an action, so it has to figure out what works by trial and error.

**W2.** An agent can get +2 now or +10 nine steps later. Guess the discount factor γ at which it stops waiting for the +10: γ ≈ ____
> $\gamma \approx \mathbf{0.836}$ (around $0.84$). Since $+10$ is 9 steps away, we can set $10 \times \gamma^9 = 2$, which gives $\gamma = 0.2^{1/9} \approx 0.836$.

**W3.** In a 3×3 grid where every move has a 10% chance to slip, would you rather walk next to a cliff or take a longer path through the middle? Why?
> I’d take the longer path through the middle. Walking next to the cliff is shorter, but with a 10% chance to slip on each move, one unlucky slip off the edge loses way too many points. Taking a few extra safe steps is worth it.




## Station A (Elia)
**Explore:** <br>
A1. Slide 5: press Keep learning (speed fast). At which episode did the robot first reach the trophy? After how many episodes did it reach the trophy in 10 of the last 10? How many steps does its final route take?
Answer: It reached the trophy only 1 time at episode 10 in 42 steps.

A2. Slide 6: step through the whole loop until the episode ends. Copy the trajectory (S₀, A₀, R₁, S₁, …) and the total reward.
Answer: S₀, A₀, R₁, S₁, A₁, R₂, S₂, A₂, R₃, S₃, A₃, R₄, S₄, A₄, R₅, S₅. Total reward is 16.

A3. Slide 8: find the γ where the agent switches from Feast later to Snack now. Record G(snack) and G(feast) at γ = 0.8 and γ = 0.9.
Answer: Switch point γ = 0.836 (where 2 = 10 * γ^9). At γ = 0.8, G(snack) = 2, G(feast) = 1.34 (prefers snack now). At γ = 0.9, G(snack) = 2.00, G(feast) = 3.87 (prefers Feast later).

**Verify:**
- Prompt 1 (Markov property & γ analogy): ✅ — Matches Slide 7's definition of the Markov property, and the money-now-vs-later analogy matches Slide 8 (low γ = short-sighted "Snack now", high γ = far-sighted "Feast later").
- Prompt 2 (G₀ calculation): ✅ — Term-by-term math checks out: 0 + 0.9 + 4.05 + 0 + 6.561 = 11.511, matching the return formula on Slide 7.
- Prompt 3 (Why Rₜ₊₁ instead of Rₜ): ✅ — Matches the trajectory order on Slide 6 (S₀, A₀, R₁, S₁...), showing the reward arrives after the action at the next time step.
- Slide 5 check: ✅ — The robot's trial-and-error learning on Slide 5 matches what RL describes: it fails early on, then gradually finds the 16-step optimal path through rewards.

**Summary (3 bullets):**
- Reinforcement Learning is a loop where an agent takes actions in an environment and learns by trial and error using only rewards as feedback.
- An MDP assumes the Markov property, meaning the next state depends only on the current state and action, not on past history.
- The agent tries to maximize total future reward (Return Gₜ), where the discount factor γ controls whether it is short-sighted (prefers immediate rewards) or far-sighted (waits for bigger future rewards).

**Quiz question for Kristelle (answer at the bottom of this file):**
1. According to the Markov Property (Slide 7), what are the only two things that determine the future state of a system?
2. If an agent's discount factor γ is close to 0 (Slide 7), is the agent "short-sighted" or "far-sighted," and what kind of reward does it focus on?
3. On Slide 8, if γ  = 0.8, does the agent choose Snack now (+2) or Feast later (+10 in 9 steps)? At roughly what γ value does it switch its preference?




## Station B (Kristelle)
Explore:

B1. Slide 11: with the deterministic policy, sample 100 actions. Then switch to stochastic with π(Right∣s₅) = 0.7 and sample 100 twice. Record the counts each time.
> Deterministic
>
> 100 samples · last action: Right · Right 100%, Up 0%

> Stochastic:
> 
> 100 samples · last action: Right · Right 71%, Up 29%
>
> 200 samples · last action: Right · Right 68%, Up 32%

B2. Slide 11: set π(Right∣s₅) to 0.5, then to 1.0. What happens to the arrows on the grid?
> At π(Right∣s₅) = 0.5:
> Two arrows appear from s₅ (Right 0.50 and Up 0.50) with equal thickness and brightness.

> At π(Right∣s₅) = 1.0:
> The Up arrow disappears (π(Up∣s₅) = 0.00), leaving only a single thick, bright Right (1.00) arrow.

B3. Slide 12: in the maze picture, every step costs −1. What is the value of the cell right next to the trophy? Of the cell where the agent starts? What does a value of −8 mean in steps?
> Cell right next to the trophy: −1
>
> Cell where the agent starts: −7
> 
> Meaning of −8: The agent is 8 steps away from the trophy (specifically, in the dead-end cell at the bottom of the left branch, which takes 8 steps to reach the goal).

**Verify**

- **Difference between $V^\pi(s)$ and $Q^\pi(s,a)$ & action selection without transition probabilities:** 
✅ Accurate — clearly distinguishes state-value functions (evaluating a state) from action-value functions (evaluating a specific state–action pair) using grid examples, and correctly shows that $Q$ allows direct $\arg\max_a Q^\pi(s,a)$ action selection without transition probabilities while $V$ alone requires one-step lookahead using transition and reward probabilities (matching Slide 12).

- **"How many will be Right?" (AI said ~70 vs. B1 counts of 71 and 65):** 
✅ Accurate — saying "approximately 70" gives the expected value ($100 \times 0.7 = 70$) while accounting for random sampling variance across runs, which aligns with our B1 counts of 71 on the first 100 samples and 65 on the second 100 samples (136/200 = 68% overall).

- **Trial-and-error robot (model-free vs. model-based):** 
✅ Accurate — correctly classifies a direct trial-and-error robot without an internal environment model as model-free, identifies transition and reward models plus planning as what it needs to become model-based, and notes that model-based agents can still use trial-and-error to learn their model.

**Summary (3 bullets):**

- Policies map states to actions—deterministically selecting a single action or stochastically sampling across action probabilities (where $\pi(\text{Right}\mid s_5) = 0.7$ fluctuates around the expected 70 across 100-trial runs).

- State-value functions ($V^\pi(s)$) evaluate states, whereas action-value functions ($Q^\pi(s,a)$) evaluate state–action pairs, allowing direct greedy selection via $\arg\max_a Q^\pi(s,a)$ without transition probabilities.

- Model-free agents learn optimal behavior directly from trial-and-error experience, while model-based agents learn or use internal transition $P(s'\mid s,a)$ and reward $R(s,a)$ models to plan ahead.

**Quiz question for Elia:**

Why does knowing $Q^\pi(s,a)$ allow an agent to choose the best action without knowing environment transition probabilities $P(s'\mid s,a)$, whereas $V^\pi(s)$ alone cannot?



## Station C (Elia)
**Explore:** <br>
C1. Slide 16: put the agent on s₈ and try Right 100 times. How many went as intended? Then put it on s₃ and try Right 100 times. What is the average reward, and why is it negative?
Answer: From s_8 (Right, 100 times), 91 went as intended (and 9 slipped). From s_3 (Right, 100 times), the average reward is -0.90. It's negative because s_3 is on the right edge of the grid, so moving Right bumps into the wall and gives a -1 penalty (which happened 90 times), while slipping into s_2 or s_6 only gives 0 reward.

C2. Slide 18: step to the end. Record the four action values for s₈ (Right, Up, Left, Down).
Answer: Right: 9.00, Up: 0.50, Left: 0.50, and Down: -0.57.

C3. Slide 19: Run to convergence with γ = 0.9, slip 10%. Record V(s₁), V(s₅), V(s₈). Then tick s₆ is a cliff, run again, and record V(s₃) and the arrow in s₃.
Answer: Without cliff, (γ = 0.9, 10% slip): V(s_1) = 6.96, V(s_5) = 8.68, V(s_8) = 9.78. With s_6 as a cliff, V(s_3) = 4.67, and the arrow in s_3 points Left (<--)

**Verify:**
- Prompt 1 (Q-values for s₈): ✅ — All four values match Slide 18 (C2): Right = 9.00, Up = 0.50, Left = 0.50, Down = -0.57.
- Prompt 2 (Cliff at s₆): ✅ — Matches Slide 19 (C3): ticking the cliff flips the optimal arrow in s₃ from Down to Left (with V(s₃) = 4.67) to avoid the 90% chance of hitting the -10 penalty.
- Prompt 3 (Why s₉ future value is 0.0): ✅ — Matches Slide 18's calculation (0.9 × (10 + 0.9 × 0.0) = 9.0), since s₉ is a terminal goal state with no steps after it.

**Summary (3 bullets):**
- In a stochastic environment like Grid World, actions don't always succeed (90% intended, 10% slip), so the agent must plan using expected values rather than assuming every move works.
- The Bellman equation calculates a state's value by weighing every possible outcome's probability against its immediate reward plus discounted future value.
- Value iteration repeats Bellman updates across the grid until the values converge, revealing the optimal policy (π*) that balances shorter paths against big risks like cliffs.

**Quiz question for Kristelle (answer at the bottom of this file):**
1. In Slide 16's Grid World, why does moving Right from s₃ give a negative average reward (-0.90)?
2. On Slide 18, if all V values start at 0, why do Up and Left from s₈ still have a positive Q-value of 0.50?
3. On Slide 19, when s₆ becomes a cliff (-10), which direction does the optimal arrow in s₃ point, and why?



## Station D (Kristelle)
Explore:

D1. Slide 22: press Show the greedy action per state. Write the greedy policy. Which state is a tie?
> Greedy policy: s₁ → Left · s₂ → Right · s₃ → tie (either) · s₄ → Left

> State with a tie: s₃ (both Left and Right have a Q-value of 0.0)


D2. Slide 23: set the grid side to 100 and record the number of Q-values. Set the screen pixels to 84 × 84 and record the number of possible states.
> Grid world 100×100: 10,000 states × 4 actions = 40,000 Q-values (156.3 KB as 32-bit floats). Big, but it fits.

> Screen of 84×84 grey pixels (256 levels): $256^{7,056} \approx 10^{16,992}$ possible states. This is one 84×84 Atari frame, the input size DQN used. More than the ~$10^{80}$ atoms in the observable universe.

D3. Slide 24: step through the actor and critic. Which network outputs a single number, and which outputs a probability for each action?

> Network that outputs a single number: **B. Value Network ("critic")** — outputs one number: $V(s) \approx 7.3$ (the expected return from the current state).

> Network that outputs a probability for each action: **A. Policy Network ("actor")** — outputs $\pi(a \mid s)$ for every action (Left `0.1`, Right `0.7`, Jump `0.2`).


D4. Slide 27: highlight Actor-Critic. Which algorithms light up?
> PPO, DDPG, and SAC.

**Verify**

- **84×84 grayscale image count vs. Slide 23:** ✅ Accurate — $84 \times 84 = 7,056$ pixels gives $256^{7,056} = 10^{7,056 \log_{10}(256)} \approx 10^{16,992.54}$ (or $\approx 10^{16,993}$), matching Slide 23's $\approx 10^{16,992}$ scale.

- **DQN, experience replay/target networks, and REINFORCE vs. Slide 26:** ✅ Accurate — matches Slide 26's Key Advantage and Key Disadvantage columns: DQN is limited to discrete actions because taking $\arg\max_a Q(s,a)$ over continuous actions isn't direct; replay breaks correlation/reuses data and target networks stabilize targets; REINFORCE has high variance due to full noisy episodic returns ($G_t$).

- **Robot-arm algorithm choice vs. Slide 27:** ✅ Accurate — recommending SAC matches Slide 27's *"State-of-the-art for continuous robotics and locomotion tasks"* for smooth continuous joint movement, and noting DDPG aligns with Slide 27's explicit *"operating a robotic arm"* example.

**Summary (3 bullets):**

- Greedy policies choose the highest-value action per state (breaking ties when action values match), while high-dimensional inputs like 84×84 grayscale images ($\approx 10^{16,992.54}$ states) make tabular Q-tables impossible without neural function approximation.

- Value-based methods like DQN work best for discrete actions and rely on experience replay and target networks for stability, whereas policy-based REINFORCE handles continuous spaces but suffers from high variance due to full episodic returns ($G_t$).

- Actor-Critic architectures combine an Actor (policy network) and Critic (value network) so algorithms like SAC and DDPG can learn smooth, stable continuous control for tasks like robotic arm reaching.


**Question question for Elia:** Why does a robot arm reaching for a cup usually favor an Actor-Critic algorithm like SAC or DDPG over DQN, and what do experience replay and target networks help with?


## Teach-backs

| Station | Claim checked by the listener | Slide | Check | Listener's initials | Quiz answer | Result |
|---|---|---|---|---|---|---|
| A | Under the Markov property, the next state depends only on the current state and current action, not on past history. | 7 | ✅ | K.Y. | Only the current state and current action are needed, not past history. | Right (✅) |
| B | The state-value function evaluates the expected return from a state, while the action-value function evaluates the expected return from taking a specific action in a state and then following the policy. | 12 | ✅ | E. | The Q-function evaluates state–action pairs, allowing direct selection of the action with the highest Q-value. The V-function evaluates states only and requires additional information about transitions and rewards to compare actions. | Right (✅) |
| C | With a 10% slip probability and initial state values of zero, moving Right from $s_8$ has an expected action value of 9.00. | 19 | ✅ | K.Y. | Left, toward $s_2$, because moving Down has a 90% chance of entering the cliff at $s_6$ and receiving a −10 reward when the cliff option is enabled. | Right (✅) |
| D | SAC and DDPG are Actor-Critic algorithms suitable for continuous control tasks, such as robotic arm control. | 27 | ✅ | E. | SAC or DDPG is more suitable than standard DQN because robotic arms require continuous joint movements. Experience replay reduces sample correlations and reuses past experiences, while target networks stabilize learning targets. | Right (✅) |



## Catch the AI

| Your prompt | What the AI said | Why it differs from the slide (slide + numbers) |
|---|---|---|
| In a 3×3 Grid World where the goal $s_9$ gives a +10 reward and $\gamma = 0.9$, what is $Q(s_8,\text{Right})$ on the first Bellman backup when all initial state values are zero? | The AI answered +10, assuming deterministic movement. | Slide 18 uses a 10% slip probability. Therefore, the expected action value is $0.9(10+0.9(0))+0.1(0+0.9(0))=9.00$. Slide 19 also confirms this value. |

## Exit ticket (each partner alone, no AI)

**Elia:** <br>

E1. Name the four things in the agent–environment loop, and say which one is the agent’s only learning signal.
The four components are the state, action, reward, and next state. The reward serves as the agent's learning signal.

E2. With γ = 0.9, is +10 three steps from now worth more or less than +8 right now? Show the multiplication.
It is worth less because $10 \times 0.9^3 = 7.29$, which is lower than the immediate reward of $8$.

E3. In one sentence: why did the agent on slide 19 avoid walking past the cliff even though the path is shorter?
The agent avoided the cliff because taking the shorter path could result in a large penalty if it accidentally slipped.

E4. Why can’t we store a Q-table for an Atari game played from pixels, and what replaces it?
A Q-table would require too much memory because there are too many possible pixel combinations. A deep neural network is used instead to estimate Q-values.

### Kristelle

**E1.** The four components are state, action, reward, and next state. The reward is the agent's only learning signal.

**E2.** It is worth less than +8 right now because $10 \times 0.9^3 = 7.29$. Since $7.29 < 8$, the immediate reward is preferred.

**E3.** The agent chose the longer, safer path because the risk of slipping into the cliff and receiving a large negative reward outweighed the benefit of taking the shorter path.

**E4.** An Atari game has an enormous number of possible pixel-based states, making a Q-table impractical to store. A deep neural network replaces the Q-table by approximating Q-values, as in DQN.





## Quiz answers

**Station A Quiz Answers:**

1. Only the **current state** and the **current action**, not the history of previous states and actions.

2. **Short-sighted** — the agent prioritizes immediate rewards over future rewards.

3. The agent chooses **Snack now** because $G(\text{snack}) = 2.00$ is greater than $G(\text{feast}) = 1.34$. The preference switches at $\gamma \approx 0.836$.

**Station B Quiz Answer:**

Because $Q^\pi(s,a)$ evaluates each state–action pair based on its expected return, the agent can directly select the action with the highest Q-value using $\arg\max_a Q^\pi(s,a)$. In contrast, $V^\pi(s)$ evaluates states only and requires additional information about transition probabilities and rewards to compare possible actions.

**Station C Quiz Answers:**

1. Since $s_3$ is on the right edge, moving Right results in a wall collision with a reward of $-1$ 90% of the time, while slipping into $s_2$ or $s_6$ gives a reward of $0$. This results in an average reward of $-0.90$.

2. There is a 5% chance of slipping Right into the terminal goal $s_9$, which gives a reward of $+10$. Therefore, the expected reward is $0.05 \times 10 = 0.50$.

3. **Left (toward $s_2$)** — moving Down has a 90% chance of falling into the cliff at $s_6$, receiving a reward of $-10$, and ending the episode.

**Station D Quiz Answer:**

Reaching for a cup requires smooth, continuous joint movements, making SAC or DDPG more suitable than standard DQN. Experience replay reduces correlations between training samples and allows past experiences to be reused, while target networks stabilize learning targets.
