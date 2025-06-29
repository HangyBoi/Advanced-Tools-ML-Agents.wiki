The agents were trained for 1.5 million steps using the Proximal Policy Optimization (PPO) algorithm.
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

---

### **Quantitative Analysis of Learned Strategies**

The following charts analyze the practical outcomes of the final, learned policies by measuring performance on key tasks specific to the simulation. These custom metrics were generated using the corrected `StatsRecorder` implementation.

#### Chart 5: Nectar Obtained per Episode (Strategy Efficacy)

![Box Plot of Nectar Obtained](URL_for_your_nectar_boxplot.png)

**Analysis:** This box plot compares the distribution of total nectar collected per agent at the end of each episode. This metric directly measures task success. The Aggressive agents show a vastly superior median nectar collection and a much wider distribution, proving they consistently executed the core task of finding and drinking nectar. The Conservative agents have a median near zero, providing clear quantitative evidence that their strategy rarely led to successful feeding.

#### Chart 6: Energy Efficiency (Strategic Nuance)

![Box Plot of Energy Efficiency](URL_for_your_efficiency_boxplot.png)

**Analysis:** Energy efficiency is calculated as `Nectar Obtained / Steps Survived`. This chart reveals a more nuanced insight into the strategies. While the Aggressive strategy was dominant, the few successful outliers for the Conservative agent show a very high efficiency. This suggests that the Conservative strategy, *when it worked*, was indeed energy-efficient. However, its fundamental failure was its inability to reliably find nectar in the first place, making it non-viable in a competitive setting. The Aggressive agent's efficiency is lower on average but far more consistent, as it successfully traded some energy for a much higher chance of securing resources.