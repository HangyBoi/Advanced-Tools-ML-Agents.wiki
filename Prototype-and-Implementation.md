### Core Agent Components

The Hummingbird prefab is composed of several key components that work together to define its behavior, perception, and logic.

*   **Behavior Parameters:** This component is the primary link between the Unity environment and the Python training process. It defines the agent's observation and action spaces (in this case, an 11-dimensional vector observation space and 5 continuous actions for movement/rotation) and links the agent to its trained neural network model for inference.

*   **`HummingbirdAgent.cs` Script:** This is the custom C# script that governs the agent's unique mechanics, including:
    *   **Physics-Based Flight:** Movement is controlled by applying forces to a Rigidbody, requiring the agent to learn complex flight dynamics.
    *   **Energy System:** Manages a finite energy reserve that depletes over time and is replenished by drinking nectar. An episode ends after 5000 steps.

*   **Hybrid Perception Model:** The agent uses a combination of two sensor types for a comprehensive understanding of its environment:
    *   **Vector Sensor (`CollectObservations`)**: Provides abstract, numerical data such as the agent's current energy level, its rotation, and a normalized vector pointing towards the nearest flower. This is essential for strategic, long-range decision-making.
    *   **Ray Perception Sensor 3D**: Provides immediate, local awareness of the environment to avoid obstacles. As shown in the Inspector, the agent is equipped with a multi-sensor array: a fan of forward-facing rays for navigation, a single upward ray to detect ceilings, and a single downward ray to detect the ground. This allows the agent to learn reactive behaviors like flying over or around obstacles.

![Hummingbird_Inspector](https://github.com/user-attachments/assets/8503c178-c6f5-4a2e-b698-bbfab53b17ec)
*The Hummingbird agent's Inspector view, showing the stack of key components (`Behavior Parameters`, `HummingbirdAgent` script, `Decision Requester`) and the debug visualization of its forward-facing 3D Ray Perception Sensor.*


### Modular Strategy Design with `IRewardStrategy`

To enable a direct comparison between competing behaviors, a **Strategy Pattern** was implemented for reward shaping. The `IRewardStrategy` interface defines a simple contract that any reward logic must follow. This decoupled the agent's core mechanics from its "motivation," allowing for different strategies to be swapped without changing any other code.

<details>
<summary><b>Click to see the IRewardStrategy Interface Definition</b></summary>

```csharp
// This interface defines the contract for any reward strategy.
// It allows for different reward logic to be implemented and assigned
// to an agent without modifying the agent's core code.
public interface IRewardStrategy
{
    float GetFixedUpdateReward(HummingbirdAgent agent);
}
```
</details>

Two concrete implementations of this interface were created:

1.  **`AggressiveStrategy.cs`:** Provides a strong, short-range ("Tractor Beam") reward, encouraging risky, direct approaches.
2.  **`ConservativeStrategy.cs`:** Provides a weaker, long-range ("Warm Zone") reward blended with a time penalty, encouraging a more cautious, energy-efficient search pattern.

### Environment & Curriculum Management

The environment consists of several floating islands populated with flower locations. A central `SimulationManager.cs` script acts as the **single source of truth** for the environment, orchestrating episode resets and applying curriculum settings for all agents to ensure a consistent and controlled experiment.

This project's success relied heavily on a **curriculum learning** approach, defined in the `hummingbird_config.yaml` file. This allowed the training to start with an easy, resource-abundant environment and progressively increase the difficulty. This "training wheels" approach was critical for guiding the agents to discover the complex nectar-drinking behavior before facing the final, competitive challenge.

<details>
<summary><b>Click to see the Curriculum Definition in `hummingbird_config.yaml`</b></summary>

```yaml
environment_parameters:
  lesson:
    curriculum:
      - name: Lesson0_Easy
        completion_criteria:
          measure: reward
          behavior: Hummingbird_Aggressive
          signal_smoothing: true
          min_lesson_length: 500
          threshold: 2.0  # Must be winning and getting nectar
        value: 0.0

      - name: Lesson1_Medium
        completion_criteria:
          measure: reward
          behavior: Hummingbird_Aggressive
          signal_smoothing: true
          min_lesson_length: 500
          threshold: 4.0  # Must be an expert searcher
        value: 0.5

      - name: Lesson2_Hard
        value: 1.0
```
</details>

---

![scene_hierarchy](https://github.com/user-attachments/assets/460f3a56-37f2-459c-a556-e67da7a1bfad)
*A view of the scene hierarchy, showing the modular structure of the `FlowerArea` parent objects which contain all trainable flower prefabs.*