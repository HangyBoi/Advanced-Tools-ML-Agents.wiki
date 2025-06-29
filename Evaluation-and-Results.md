The agents were trained for 2 million steps using the Proximal Policy Optimization (PPO) algorithm.
The following charts evaluate the performance of the Aggressive vs. Conservative strategies from the final, successful `v4_BETA` training run, directly **comparing two versions of the same system under the same workload**.

### Chart 1: Cumulative Reward (Action-Level Success)

![reward_graph](https://github.com/user-attachments/assets/eb78abcf-db46-4336-b1ed-b54ee4cffb81)

**Analysis:** This graph plots the smoothed cumulative reward, the primary indicator of success. The Aggressive agent (e.g., red) consistently achieves a significantly higher reward, demonstrating a superior ability to win episodes. After an initial exploration phase, its performance curve rises sharply, indicating the discovery and mastery of a winning policy. In contrast, the Conservative agent (e.g., green) shows negligible learning, plateauing at a reward near zero. This indicates its strategy was ineffective for achieving the ultimate goal of outlasting competitors.

### Chart 2: Extrinsic Reward (Action-Level Success)

![extrinsic_reward](https://github.com/user-attachments/assets/fe2f5427-d953-4a58-8216-15a7e6248d20)

**Analysis:** This chart shows the raw, non-cumulative reward the agents received at each step. It answers the question: "Who was actually scoring points?" The Aggressive agent's reward signal becomes consistently positive and spiky after its learning breakthrough, proving it was repeatedly performing successful actions (drinking nectar, winning the episode). The Conservative agent's reward remains flat at zero, confirming that its strategy failed to generate positive outcomes.

### Chart 3: Policy Entropy (Strategy Confidence)

![policy_entropy](https://github.com/user-attachments/assets/4ef4e0bb-19b6-4a97-ad47-0394331f8fd1)

**Analysis:** Entropy measures the randomness or "uncertainty" of an agent's decisions. High entropy means the agent is exploring randomly; low entropy means it has a confident, deterministic strategy. The Aggressive agent's entropy steadily decreases over time, showing that as it masters the game, its actions become more purposeful and less random. The Conservative agent's entropy remains high and erratic, proving it never converged on a coherent strategy and continued to explore without success.

### Chart 4: Policy Loss (The "Aha!" Moment)

![policy_loss](https://github.com/user-attachments/assets/527b7912-7102-4e2e-aeb3-44b46a6af1ee)

**Analysis:** Policy Loss indicates how much the agent's strategy changes after an update; large spikes signify "surprise" and rapid learning. The graph shows that the Aggressive agent's loss is highly volatile during the period where its cumulative reward was rising. This is the mathematical evidence of its "Aha!" moment—it was discovering unexpectedly high rewards, forcing its policy to adapt quickly. The Conservative agent's loss is much lower and more stable, indicating it never encountered these "jackpot" events and remained stuck in a sub-optimal policy.