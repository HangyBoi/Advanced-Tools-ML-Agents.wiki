The results clearly indicate the superiority of the Aggressive strategy in this environment. The key reasons for this outcome lie not in one strategy being inherently "smarter," but in how their respective reward functions shaped the probabilities of discovery during the learning process.

### Interpretation: The "Tractor Beam" vs. the "Warm Zone"

The foundational difference between the strategies was the nature of their proximity-based rewards. This design choice proved to be the single most important factor in their performance divergence.

-   The **`Aggressive`** agent's reward function acted as a **"Tractor Beam"**. By providing a strong, short-range reward for being within 2 meters of a flower, it created a powerful incentive to get extremely close. This behavior, while risky, drastically _increased the probability_ of an accidental collision between the agent's beak and the nectar collider. Once this high-value "jackpot" event occurred, the PPO algorithm rapidly reinforced the entire sequence of actions that led to it.

-   The **`Conservative`** agent's reward function created a **"Warm Zone."** The weaker, long-range reward encouraged the agent to loiter safely in the general vicinity of flowers. While this is a valid energy-saving tactic, it lacked the strong final incentive to perform the risky, precise approach. Consequently, the agent had a significantly lower probability of making the accidental discovery that was so critical for the Aggressive agent's success.

---

### The Challenge of Local Optima

A key challenge in reinforcement learning is avoiding **local optima**—states where an agent receives a stable, positive reward for a behavior that is not the true overall goal. The "staring at the sky" behavior from early tests was a classic example.

However, even in the final design, both agents can fall into simpler local optima. For instance, a Conservative agent might learn that hovering slowly near the ground is the safest way to maximize its reward from the `TimePenalty` and proximity bonus, even if it never drinks. It finds a solution that is "good enough" to get a decent score, but fails to achieve the ultimate goal of winning.

This highlights that the agent's behavior is a direct, logical response to its reward function. The final strategies are a result of balancing these competing reward signals:

<details>
<summary><b>Click to see the IRewardStrategy Implementations</b></summary>

```csharp
// AggressiveStrategy.cs
// A pure, powerful proximity reward. No other incentives.
public class AggressiveStrategy : IRewardStrategy
{
    public float GetFixedUpdateReward(HummingbirdAgent agent)
    {
        if (agent.NearestFlower != null)
        {
            float distanceToFlower = Vector3.Distance(agent.transform.position, agent.NearestFlower.FlowerCenterPosition);
            if (distanceToFlower < 2f)
            {
                // The "Tractor Beam"
                return (1.0f - (distanceToFlower / 2f)) * 0.005f;
            }
        }
        return 0f;
    }
}
```
```csharp
// ConservativeStrategy.cs
// A blend of competing incentives: stay near flowers, but don't waste time.
public class ConservativeStrategy : IRewardStrategy
{
    private const float TimePenalty = -0.0005f;

    public float GetFixedUpdateReward(HummingbirdAgent agent)
    {
        float reward = TimePenalty; // The constant pressure to be productive.
        if (agent.NearestFlower != null)
        {
            float distanceToFlower = Vector3.Distance(agent.transform.position, agent.NearestFlower.FlowerCenterPosition);
            if (distanceToFlower < 4f)
            {
                // The "Warm Zone"
                reward += (1.0f - (distanceToFlower / 4f)) * 0.002f;
            }
        }
        return reward;
    }
}
```
</details>

---

### From Discovery to Mastery: Accelerating Learning Through Iteration

A key question in any experiment involving randomness is whether a result is a lucky fluke or a repeatable outcome. To validate the findings and improve the learning efficiency, **multiple training runs were conducted**, with each run building upon the lessons of the last. The results, shown below, provide a powerful narrative of iterative improvement and definitive proof of the Aggressive strategy's inherent advantage.

![Combined Training Runs Graph](URL_WILL_BE_GENERATED_BY_GITHUB)
*Cumulative reward across three separate training runs. This graph illustrates the evolution of the training process itself, not just the agents.*

As the graph clearly shows, the `Aggressive` agent was successful in all three major iterations, but the **speed of discovery** varied dramatically:

1.  The initial run (**v2/Dark Purple**) represents the baseline. While it eventually discovered the optimal policy and achieved a high reward, its "Aha!" moment was significantly delayed, occurring only after the **1 million step mark**. The agent spent a vast amount of time in a state of inefficient exploration.

2.  The second run (**BETA/Pink**) introduced the first major curriculum refinement: **lesson-based spawning**. By providing the agents with "training wheels" in early lessons, the discovery phase was accelerated, with the breakthrough now occurring around the **800k step mark**.

3.  The final run (**v4/Red**) included all refinements, including a more generous and robust lesson plan with a much higher density of flowers in the initial stages. The effect is dramatic. The agent now masters the core mechanics almost immediately, with its learning curve beginning its steep ascent at approximately **700k steps**.

This does more than prove the `Aggressive` strategy is superior; it demonstrates that **intelligent curriculum design is a critical factor in the efficiency and reliability of reinforcement learning.** By identifying and solving the initial "sparse reward" problem through iterative refinement, we can reliably and rapidly guide an agent to discover complex, optimal behaviors. The Conservative agent, even with these advantages, consistently failed to make this leap, confirming its strategy was fundamentally less suited to this competitive environment.

---

### Core Technical Justifications

#### Justification for Reinforcement Learning
The use of Reinforcement Learning (RL) is justified for this problem due to the lack of a clear, mathematically definable "perfect" solution. The optimal flight path and competitive strategy depend on dynamic factors like opponent locations and resource availability, making it an ideal candidate for a learning-based approach over hardcoded logic.

#### Justification for Key Code Implementations

**1. Curriculum-Based Spawning:** A critical challenge in RL is sparse rewards. To solve this, I implemented a curriculum for agent spawning. In early lessons, agents have a high probability of spawning directly in front of an active flower. This provides _essential training wheels_, guaranteeing the agent can learn the difficult drinking mechanic before it has to master the separate skill of long-range searching.

<details>
<summary><b>Click to see the Spawning Logic in `HummingbirdAgent.OnEpisodeBegin()`</b></summary>

```csharp
// --- LESSON-BASED SPAWNING ---
float lesson = Academy.Instance.EnvironmentParameters.GetWithDefault("lesson", 0f);
float chanceToSpawnInFrontOfFlower = 0f;

if (lesson == 0.0f)
{
    // Lesson 1: Very high chance to get help.
    chanceToSpawnInFrontOfFlower = 0.9f; // 90%
}
else if (lesson == 0.5f)
{
    // Lesson 2: Reduced chance. Agent must learn to search.
    chanceToSpawnInFrontOfFlower = 0.5f; // 50%
}
// Lesson 3: No help. The agent is on its own.

bool inFrontOfFlower = UnityEngine.Random.value < chanceToSpawnInFrontOfFlower;
MoveToSafeRandomPosition(inFrontOfFlower);
```
</details>

**2. Agent Perception Model:** The agent's ability to learn is entirely dependent on the information it receives. Two observations are critical for successful nectar drinking. The first tells the agent if it is positioned correctly *relative* to the flower's opening, while the second tells it if its beak is *aimed* correctly. The negative sign is crucial, as it transforms the flower's `up` vector into an `into` vector for targeting.

<details>
<summary><b>Click to see the Perception Logic in `HummingbirdAgent.CollectObservations()`</b></summary>

```csharp
// Get a vector from the beak tip to the nearest flower
Vector3 toFlower = nearestFlower.FlowerCenterPosition - beakTip.position;

// Observe if the agent is positioned correctly to approach the flower opening
// This value is +1 when the agent is directly in front of the flower.
sensor.AddObservation(Vector3.Dot(toFlower.normalized, -nearestFlower.FlowerUpVector.normalized));

// Observe if the agent's beak is aimed correctly into the flower opening
// This value is +1 when the beak is pointing straight at the nectar.
// NOTE: The negative sign on FlowerUpVector is critical for correct targeting.
sensor.AddObservation(Vector3.Dot(beakTip.forward.normalized, -nearestFlower.FlowerUpVector.normalized));
```
</details>

---

### Foundations and Academic Context

This project stands on the shoulders of existing work.
-   The initial prototype, agent rigging, and core flight mechanics were based on the **official Unity ML-Agents: Hummingbirds tutorial**, which provided an excellent starting point for the project.
-   Advanced features such as curriculum learning, reward shaping, and model configuration were implemented by studying the **official ML-Agents documentation** and open-source examples.
-   The design of the competing reward functions is a form of **reward shaping**, a well-established technique in RL. As described by Ng, Harada, and Russell (1999), well-designed shaping rewards can significantly speed up learning. This project extends that concept to intentionally create and compare two different, competing optimal policies.

> *Source: Ng, A. Y., Harada, D., & Russell, S. (1999). Policy invariance under reward transformations: Theory and application to reward shaping. In ICML (Vol. 99, pp. 278-287).*

---

### Computational Complexity
The primary computational load during agent decision-making is the `UpdateNearestFlower()` method. In its current implementation, the agent iterates through every flower in its assigned `FlowerArea` to find the closest active one. If N is the number of flowers in an area, the time complexity of this search is **O(N)**. While efficient for the current scale, in an environment with thousands of flowers, a more optimized spatial partitioning structure like a k-d tree could reduce the search complexity to O(log N).