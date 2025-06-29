The simulation was built using Unity 2021.3 and the Unity ML-Agents toolkit. The implementation is modular and structured to allow for flexible experimentation.

### Core Agent Mechanics
The `HummingbirdAgent.cs` script governs the agent's behavior, including:
- **Physics-Based Flight:** Movement is controlled by applying forces to a Rigidbody component, requiring the agent to learn complex flight dynamics.
- **Energy System:** Agents have a finite energy reserve that depletes over time, with an increased drain rate proportional to their velocity. Energy is replenished by "drinking" nectar. An episode ends when only one agent remains.
- **Perception:** The agent perceives its environment through a vector of 11 normalized observations, including its rotation, energy level, and the direction and distance to the nearest active flower.

```csharp
// Key observation for aiming correctly
// (+1 means the beak is pointing directly into the flower)
sensor.AddObservation(Vector3.Dot(beakTip.forward.normalized, -nearestFlower.FlowerUpVector.normalized));
```

### Modular Strategy Design (`IRewardStrategy`)
To compare different behaviors, a strategy pattern was implemented. The `IRewardStrategy` interface defines a contract for providing reward-shaping signals. Two concrete implementations were created:

1.  **`AggressiveStrategy.cs`:** Provides a strong, short-range ("Tractor Beam") reward for being within 2 meters of a flower, encouraging risky, direct approaches.
2.  **`ConservativeStrategy.cs`:** Provides a weaker, long-range ("Warm Zone") reward for being within 4 meters of a flower, encouraging a more cautious search pattern.

### Environment & Curriculum
The environment consists of four large floating islands, each populated with flower locations. <br>
The `SimulationManager.cs` script acts as the central coordinator, orchestrating episode resets and applying the curriculum settings for all agents, ensuring a consistent and controlled experimental environment.

The training curriculum consists of:
- **Lesson-based difficulty:** Adjusts flower density and agent energy.
- **Lesson-based spawning:** In early lessons, agents are frequently spawned directly in front of active flowers to accelerate the discovery of the nectar-drinking mechanic. In the final lesson, all spawns are random, providing a comprehensive test of the learned policy.

**Image/GIF Placement:**
*When editing a Wiki page, you can drag-and-drop an image directly from your computer into the text area. GitHub will upload it and insert the correct Markdown link for you.*

![Unity Scene Hierarchy](URL_WILL_BE_GENERATED_BY_GITHUB)
*A view of the complex scene hierarchy, showing the modular structure of the islands and flower plants.*