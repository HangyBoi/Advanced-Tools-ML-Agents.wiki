The agents were trained for 2 million steps using the Proximal Policy Optimization (PPO) algorithm. The following charts evaluate the performance of the Aggressive vs. Conservative strategies based on the final, successful training run.

### Chart 1: Cumulative Reward (Performance)

![Cumulative Reward Chart](URL_WILL_BE_GENERATED_BY_GITHUB)

**Analysis:** This graph plots the smoothed cumulative reward over the training session. The Aggressive agent (red) consistently achieves a significantly higher reward, indicating a much greater success rate in winning episodes. After an initial exploration phase, its performance rapidly increases around the 1M step mark, corresponding to the discovery of the nectar-drinking policy. The Conservative agent (green) shows minor positive learning but plateaus at a low level, indicating its strategy was viable for survival but not optimal for winning.

### Chart 2: Nectar Obtained per Episode (Strategy Goal)

![Nectar Obtained Chart](URL_WILL_BE_GENERATED_BY_GITHUB)

**Analysis:** This box plot shows the distribution of total nectar collected per agent at the end of each episode. This metric directly measures how successful each agent was at its primary task. The Aggressive agents collected vastly more nectar on average, with a much higher ceiling. This provides clear evidence that its reward function was more effective at driving the agent towards the main resource.

### Chart 3: Energy Efficiency (Strategy Nuance)

![Energy Efficiency Chart](URL_WILL_BE_GENERATED_BY_GITHUB)

**Analysis:** Energy efficiency is calculated as `Nectar Obtained / Steps Survived`. This chart reveals a more nuanced aspect of the strategies. While the Aggressive agents were more successful overall, the median efficiency of the Conservative agents is competitive. This suggests that *when* a Conservative agent managed to find nectar, it did so with less wasted energy. However, its inability to reliably find nectar in the first place was its critical failure.

### Chart 4: Value Loss (The "Aha!" Moment)

![Value Loss Chart](URL_WILL_BE_GENERATED_BY_GITHUB)

**Analysis:** The value loss indicates how "surprised" the agent is by the reward it receives. The dramatic spike in the Aggressive agent's value loss around the 1M step mark is the mathematical signature of its "Aha!" moment. The agent, previously predicting low rewards, suddenly began receiving huge jackpot rewards from drinking and winning, causing its predictions to be massively incorrect. The network quickly adapted, and the loss stabilized at a new, higher level of understanding.