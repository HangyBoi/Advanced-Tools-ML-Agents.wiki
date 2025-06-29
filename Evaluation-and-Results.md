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

The initial four charts analyzing the learning process are from the v4_BETA run. The subsequent quantitative box plots were generated from a dedicated v4_GAMMA run with corrected statistics tracking.

The following charts analyze the practical outcomes of the final, learned policies by measuring performance on key tasks specific to the simulation. These custom metrics were generated from the `v4_GAMMA` run using the corrected `StatsRecorder` implementation, providing a statistical summary of each strategy's effectiveness.

#### Chart 5: Nectar Obtained per Episode (Strategy Efficacy)

![Chart_5_Nectar_Obtained](https://github.com/user-attachments/assets/6b92294c-e94f-4992-b475-0d234ce570e3)

**Analysis:** This box plot provides a definitive measure of task success. The results are unequivocal. The Aggressive agent's plot shows a median nectar collection of approximately 1.0, with a wide distribution and numerous high-value outliers, indicating it consistently and successfully executed the core task of finding and drinking nectar. In stark contrast, the Conservative agent's data is collapsed into a single line at zero. This quantitatively confirms that its strategy was a near-total failure, as it almost never managed to collect any resources.

#### Chart 6: Energy Efficiency (Strategic Nuance)

![Chart_6_Energy_Efficiency](https://github.com/user-attachments/assets/eb671713-6393-49eb-96d1-99accb04d50d)

**Analysis:** Energy efficiency, calculated as `Nectar Obtained / Steps Survived`, further highlights the Aggressive agent's dominance. Because the Conservative agent rarely obtained any nectar, its efficiency was effectively zero in almost all episodes. The Aggressive agent, being the only one to consistently complete the primary task, was therefore also the only one to achieve any meaningful efficiency. This chart refutes any hypothesis that the Conservative agent's "safer" strategy would yield a more efficient outcome; without resources, there is no efficiency to measure.

#### Chart 7: Survival Time per Episode (Competitive Viability)

![Chart_7_Survival_Time](https://github.com/user-attachments/assets/6c79d0a2-0067-4eb0-a0d4-65dcf200a446)

**Analysis:** This chart is perhaps the most revealing. It directly contrasts the agents' ability to survive, the ultimate goal of the simulation. The Aggressive agent demonstrates a significantly higher median survival time (approx. 2300 steps) compared to the Conservative agent (approx. 1700 steps). This proves that the proactive, resource-gathering strategy was far more successful for long-term survival than the passive, energy-hoarding one. Furthermore, the Aggressive agent's plot shows numerous high-value outliers, representing episodes where it completely dominated. The Conservative agent's lack of high outliers confirms it never achieved a dominant win. The "safer" strategy was, in fact, the losing one.