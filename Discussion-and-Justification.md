### I. Core Justification

#### Justification for Reinforcement Learning
The use of Reinforcement Learning (RL) is justified for this problem due to the lack of a clear, mathematically definable "perfect" solution. The optimal flight path and competitive strategy depend on dynamic factors like opponent locations and resource availability, making it an ideal candidate for a learning-based approach over hardcoded logic.

---

### II. The Central Thesis: Strategy Design

#### Interpretation: The "Tractor Beam" vs. the "Warm Zone"

The results clearly indicate the superiority of the Aggressive strategy in this environment. The key reasons for this outcome lie not in one strategy being inherently "smarter," but in how their respective reward functions shaped the probabilities of discovery during the learning process.

The foundational difference between the strategies was the nature of their proximity-based rewards. This design choice proved to be the single most important factor in their performance divergence.

-   The **`Aggressive`** agent's reward function acted as a **"Tractor Beam"**. By providing a strong, short-range reward for being within 2 meters of a flower, it created a powerful incentive to get extremely close. This behavior, while risky, drastically _increased the probability_ of an accidental collision between the agent's beak and the nectar collider. Once this high-value "jackpot" event occurred, the PPO algorithm rapidly reinforced the entire sequence of actions that led to it.

![Aggresive_Showcase](https://github.com/user-attachments/assets/896a7b19-9734-4d3f-958b-afea78a916e4)

-   The **`Conservative`** agent's reward function created a **"Warm Zone."** The weaker, long-range reward encouraged the agent to loiter safely in the general vicinity of flowers. While this is a valid energy-saving tactic, it lacked the strong final incentive to perform the risky, precise approach. Consequently, the agent had a significantly lower probability of making the accidental discovery that was so critical for the Aggressive agent's success.

![Conservative_Showcase](https://github.com/user-attachments/assets/2cd30ab1-6ce0-4acc-8d25-223f0f104553)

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

#### The Challenge of Local Optima

A key challenge in reinforcement learning is avoiding **local optima**—states where an agent receives a stable, positive reward for a behavior that is not the true overall goal. The "staring at the sky" behavior from early tests was a classic example.

However, even in the final design, both agents can fall into simpler local optima. For instance, a Conservative agent might learn that hovering slowly near the ground is the safest way to maximize its reward from the `TimePenalty` and proximity bonus, even if it never drinks. It finds a solution that is "good enough" to get a decent score, but fails to achieve the ultimate goal of winning.

---

### III. The Learning Journey

#### From Discovery to Mastery: Accelerating Learning Through Iteration

A key question in any experiment involving randomness is whether a result is a lucky fluke or a repeatable outcome. This project faced two primary learning challenges: avoiding local optima and overcoming sparse rewards. <br>
A local optimum is a state where an agent receives stable, positive reward for a behavior that is not the true goal. For instance, a Conservative agent might learn that hovering slowly near the ground is the safest way to maximize its reward, even if it never drinks, failing to achieve the ultimate goal of winning. <br>
To solve these challenges and validate the findings, multiple training runs were conducted, with each run building upon the lessons of the last. The results, shown below, provide a powerful narrative of iterative improvement. <br>

![Environment_CumulativeReward](https://github.com/user-attachments/assets/7b40cb30-d6ff-4200-989a-6033a343f11a)

*Cumulative reward for the **Aggressive agent only** across three separate training runs. This graph illustrates the evolution and refinement of the training curriculum.*

As the graph clearly shows, the `Aggressive` agent's potential was unlocked more rapidly with each iteration:

1.  **Run 1 (Baseline - Dark Purple):** Represents the initial training. The "Aha!" moment was significantly delayed, occurring after the **1 million step mark**.
2.  **Run 2 (Refined Curriculum - Pink):** Introduced lesson-based spawning. The discovery phase was accelerated, with the breakthrough now occurring around the **800k step mark**.
3.  **Run 3 (Final Curriculum - Red):** Included a more generous and robust lesson plan. The effect is dramatic. The agent now masters the core mechanics almost immediately, with its learning curve beginning its steep ascent at approximately **700k steps**.

This does more than prove the `Aggressive` strategy is superior; it demonstrates that **intelligent curriculum design is a critical factor in the efficiency and reliability of reinforcement learning.**

---

### IV. Implementation Deep Dive

#### Justification for Key Code Implementations

**1. Curriculum-Based Spawning:** A critical challenge in RL is sparse rewards. To solve this, the `SimulationManager` implements a curriculum that modifies the entire environment. In early lessons, flower density and starting energy are high, guaranteeing agents can learn the drinking mechanic before facing the final, competitive challenge.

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

<details>
<summary><b>Click to see the Curriculum Logic in `SimulationManager.ApplyCurriculum()`</b></summary>

```csharp
// This method is called at the start of every new episode.
private void ApplyCurriculum()
{
    float lesson = Academy.Instance.EnvironmentParameters.GetWithDefault("lesson", 0f);

    if (lesson == 0.0f) // Matches "Lesson0_Easy" in YAML
    {
        // LESSON 1: "Abundant Paradise" - Teach basic survival.
        flowerCount = 240; // High density, easy to find nectar.
        agentInitialEnergy = 50; // High energy, forgiving of mistakes.
    }
    else if (lesson == 0.5f) // Matches "Lesson1_Medium" in YAML
    {
        // LESSON 2: "The Search Begins" - Teach active searching.
        flowerCount = 120; // Medium density, requires purposeful flight.
        agentInitialEnergy = 35; // Less energy, mistakes are more costly.
    }
    else // Matches "Lesson2_Hard" in YAML
    {
        // LESSON 3: "Competitive Scarcity" - The final evaluation environment.
        flowerCount = 60; // Low density, resources are contested.
        agentInitialEnergy = 25; // Low energy, efficiency is critical.
    }
}
```
</details>

**2. Agent Perception Model:** The agent's ability to learn is entirely dependent on the information it receives. The observation vector was carefully designed to provide all necessary information for flight, navigation, and energy management, totaling 11 observations.

<details>
<summary><b>Click to see the Perception Logic in `HummingbirdAgent.CollectObservations()`</b></summary>

```csharp
public override void CollectObservations(VectorSensor sensor)
{
    // If nearest flower is null, observe an empty array and return early.
    if (nearestFlower == null)
    {
        sensor.AddObservation(new float[11]);
        return;
    }

    // Observe the agent's local rotation (4 observations: Quaternion x, y, z, w)
    // Provides spatial orientation.
    sensor.AddObservation(transform.localRotation.normalized);

    // Vector from beak tip to the nearest flower.
    Vector3 toFlower = nearestFlower.FlowerCenterPosition - beakTip.position;

    // Observe a normalized vector pointing to the nearest flower (3 observations: x, y, z)
    // Tells the agent WHERE the target is.
    sensor.AddObservation(toFlower.normalized);

    // Dot product: is beak in front of flower? (1 observation)
    // (+1 means directly in front, critical for alignment)
    sensor.AddObservation(Vector3.Dot(toFlower.normalized, -nearestFlower.FlowerUpVector.normalized));

    // Dot product: is beak pointing at flower? (1 observation)
    // (+1 means aimed correctly, critical for successful drinking)
    sensor.AddObservation(Vector3.Dot(beakTip.forward.normalized, -nearestFlower.FlowerUpVector.normalized));

    // Observe relative distance to flower (1 observation)
    // Provides a sense of scale and distance.
    sensor.AddObservation(toFlower.magnitude / FlowerArea.AreaDiameter);

    // Observe normalized energy level (1 observation)
    // Informs the agent's sense of urgency.
    sensor.AddObservation(currentEnergy / maxEnergy);
}
```
</details>

---

### V. Broader Context

#### Foundations and Academic Context

This project stands on the shoulders of existing work.
-   The initial prototype, agent setup, and core flight mechanics were based on the **official Unity ML-Agents: Hummingbirds tutorial**, which provided an excellent starting point for the project.
-   Advanced features such as curriculum learning, reward shaping, and model configuration were implemented by studying the **official ML-Agents documentation** and open-source examples.
-   The design of the competing reward functions is a form of reward shaping, a well-established technique in RL. As described by Ng, Harada, and Russell (1999), well-designed shaping rewards can significantly speed up learning. This project extends that concept to intentionally create and compare two different optimal policies.

> *Source: Ng, A. Y., Harada, D., & Russell, S. (1999). Policy invariance under reward transformations: Theory and application to reward shaping. In ICML (Vol. 99, pp. 278-287).*
> Source: Unity Technologies. (2023). ML-Agents Toolkit Documentation. Retrieved from [https://github.com/Unity-Technologies/ml-agents/tree/develop/docs](https://www.google.com/url?sa=E&q=https%3A%2F%2Fgithub.com%2FUnity-Technologies%2Fml-agents%2Ftree%2Fdevelop%2Fdocs)

#### Computational Complexity
The project's performance is governed by two key algorithms with different complexity profiles:

1.  **Initialization Complexity:** During startup, the `FlowerArea.FindChildFlowers()` method is called. This is a recursive tree-traversal algorithm that explores the scene hierarchy to locate all `Flower` components. Its time complexity is **O(T)**, where **T** is the total number of `Transform` objects that are children of the `FlowerArea`. As this runs only once at the beginning of the simulation, its impact on overall performance is negligible.

<details>
<summary><b>Click to see the Recursive-Tree Algorithm in `FlowerArea.FindChildFlowers()`</b></summary>

```csharp
    private void FindChildFlowers(Transform parent)
    {
        for (int i = 0; i < parent.childCount; i++)
        {
            Transform child = parent.GetChild(i);

            if (child.CompareTag("Flower_Plant"))
            {
                // Found a flower plant, add it to the list
                flowerPlants.Add(child.gameObject);

                // Look for flowers within this flower plant
                FindChildFlowers(child);
            }
            else
            {
                // Not a flower plant, look for a Flower component
                Flower flower = child.GetComponent<Flower>();

                if (flower != null)
                {
                    // Found a flower, add it to the list
                    Flowers.Add(flower);

                    // Note: there are no flowers that are children of other flowers
                }
                else
                {
                    // Flower component not found, check children recursively
                    FindChildFlowers(child);
                }
            }
        }
    }
```
</details>

2.  **Runtime Complexity:** The primary computational load during agent decision-making is the `HummingbirdAgent.UpdateNearestFlower()` method. In its current implementation, the agent iterates through every flower in its assigned `FlowerArea` to find the closest one with nectar. If **N** is the number of flowers in an area, the time complexity of this search is **O(N)**. While efficient for the current scale, in an environment with thousands of flowers, a more optimized spatial partitioning structure like a k-d tree could be implemented to reduce the search complexity to **O(log N)**.

<details>
<summary><b>Click to see the Decision-Making Algorithm in `HummingbirdAgent.UpdateNearestFlower()`</b></summary>

```csharp
    public void UpdateNearestFlower()
    {
        // Set nearest flower to null to ensure a fresh search
        nearestFlower = null;

        foreach (Flower flower in flowerArea.Flowers)
        {
            // If the flower's GameObject is not active in the scene, skip it.
            if (!flower.gameObject.activeInHierarchy)
            {
                continue;
            }

            // If this is the first flower or the current flower is closer than the previous nearest
            if (nearestFlower == null && flower.HasNectar)
            {
                // No current nearest flower, set this one as the nearest
                nearestFlower = flower;
            }
            else if (flower.HasNectar)
            {
                // Calculate distance to this flower and distance to the current nearest flower
                float distanceToFlower = Vector3.Distance(flower.transform.position, beakTip.position);
                float distanceToCurrentNearestFlower = Vector3.Distance(nearestFlower.transform.position, beakTip.position);

                // If current flower is empty OR this flower is closer, update the nearest flower
                if (!nearestFlower.HasNectar || distanceToFlower < distanceToCurrentNearestFlower)
                {
                    nearestFlower = flower;
                }
            }
        }
    }
```