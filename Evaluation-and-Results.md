The agents were trained for 2 million steps using the Proximal Policy Optimization (PPO) algorithm.
The following charts evaluate the performance of the Aggressive vs. Conservative strategies from the final, successful `v4_BETA` training run, directly **comparing two versions of the same system under the same workload**.

### Chart 1: Cumulative Reward (Overall Performance)

![Final Cumulative Reward Graph](<your_uploaded_reward_graph.png>)

**Analysis:** This graph plots the smoothed cumulative reward, the primary indicator of success. The Aggressive agent (red) consistently achieves a significantly higher reward, demonstrating a superior ability to win episodes. After an initial exploration phase (~700k steps), its performance curve rises sharply, indicating the discovery and mastery of a winning policy. In contrast, the Conservative agent (green) shows negligible learning, plateauing at a reward near zero. This indicates its strategy, while perhaps safe, was ineffective for achieving the ultimate goal of outlasting competitors.

### Chart 2: Nectar Obtained per Episode (Strategy Efficacy)

![Box Plot of Nectar Obtained](<your_generated_nectar_boxplot.png>)

**Analysis:** This box plot compares the distribution of total nectar collected per agent at the end of each episode. This metric directly measures task success. The Aggressive agents (left) show a vastly superior median nectar collection and a much wider distribution, including high-value outliers, proving they consistently executed the core task of finding and drinking nectar. The Conservative agents (right) have a median near zero, confirming that their strategy rarely led to successful feeding.

### Chart 3: Energy Efficiency (Strategic Nuance)

![Box Plot of Energy Efficiency](<your_generated_efficiency_boxplot.png>)

**Analysis:** Energy efficiency is calculated as `Nectar Obtained / Steps Survived`. This chart reveals a more nuanced insight. While the Aggressive strategy was dominant, the few successful outliers for the Conservative agent show a very high efficiency. This suggests that the Conservative strategy, *when it worked*, was indeed energy-efficient. However, its fundamental failure was its inability to reliably find nectar in the first place, making it non-viable in a competitive setting. The Aggressive agent's efficiency is lower on average but far more consistent, as it successfully traded some energy for a much higher chance of securing resources.

### Chart 4: Policy Loss (The "Aha!" Moment)

![Policy Loss Graph](<your_uploaded_loss_graph.png>)

**Analysis:** Policy Loss indicates how much the agent's policy changes after an update; large spikes signify "surprise" and rapid learning. The graph shows that the Aggressive agent's loss (red) is volatile, with significant spikes corresponding to the period where its cumulative reward was rising. This is the mathematical evidence of its "Aha!" moment—it was discovering unexpectedly high rewards from drinking nectar and winning, forcing its policy to adapt quickly. The Conservative agent's loss (green) is much lower and more stable, indicating it never encountered these "jackpot" events and remained stuck in a sub-optimal local minimum.