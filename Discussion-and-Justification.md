The results clearly indicate the superiority of the Aggressive strategy in this environment. The key reasons for this outcome lie in the design of the reward functions and the probabilistic nature of reinforcement learning.

### Interpretation: "Tractor Beam" vs. "Warm Zone"

The core difference between the strategies was the nature of their proximity rewards.
- The **Aggressive** agent's strong, short-range reward acted as a "tractor beam," forcing it into the immediate vicinity of the flower. This greatly increased the probability of an accidental, random action resulting in nectar being consumed. Once this high-value event occurred, the PPO algorithm rapidly reinforced this winning behavior.
- The **Conservative** agent's weaker, long-range reward created a "warm zone." It learned to loiter safely near flowers but lacked the strong incentive to perform the final, risky approach, significantly lowering its probability of discovering the drinking mechanic.

### Challenge: Overcoming Reward Hacking

An earlier iteration of the project suffered from a critical "reward hacking" problem. A flawed observation vector was rewarding agents for pointing their beaks *away* from the flower. This led to agents learning to fly to a flower and stare at the sky, a stable but incorrect policy. Diagnosing and correcting this observation vector was a critical step in achieving meaningful learning and demonstrates the importance of a carefully designed perception model.

### Justification of Technique (Reinforcement Learning)

The use of Reinforcement Learning (RL) is justified for this problem due to the lack of a clear, mathematically definable "perfect" solution. The optimal flight path and competitive strategy depend on dynamic factors like opponent locations and resource availability.

The design of the competing reward functions is a form of **reward shaping**, a technique used to guide the learning process. As described by Ng, Harada, and Russell (1999), well-designed shaping rewards can significantly speed up learning without changing the optimal policy. In this project, different shaping rewards were used to intentionally create and compare two different optimal policies.

> *Source: Ng, A. Y., Harada, D., & Russell, S. (1999). Policy invariance under reward transformations: Theory and application to reward shaping. In ICML (Vol. 99, pp. 278-287).*

### Computational Complexity

The primary computational load during agent decision-making is the `UpdateNearestFlower()` method. In its current implementation, the agent iterates through every flower in its assigned `FlowerArea` to find the closest active one. If N is the number of flowers in an area, the time complexity of this search is **O(N)**. While efficient for the current scale, in an environment with thousands of flowers, a more optimized spatial partitioning structure like a k-d tree could reduce the search complexity to O(log N).

### Conclusion & Future Work

This project successfully demonstrates how subtle differences in reward shaping can lead to vastly different emergent behaviors and strategic outcomes. The Aggressive strategy proved superior not because it was inherently "smarter," but because its reward function created more opportunities for discovery.

Future work could explore:
- **Hybrid Strategies:** An agent that begins with a Conservative strategy and switches to an Aggressive one when its energy is high.
- **More Advanced Curriculum:** Introducing "bully" agents in later lessons that are rewarded for chasing other agents away from flowers, adding another layer of competitive complexity.